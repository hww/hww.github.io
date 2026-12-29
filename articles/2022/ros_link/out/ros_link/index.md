# ROS-Link: Lightweight Bidirectional Channel Protocol Specification

**Version:** 1.1  
**Status:** Reference Architecture  
**Target Domain:** Host-to-MCU Interconnect, RTOS IPC, Embedded Backplanes  

---

## 1. Overview & Design Philosophy

**ROS-Link** is a lightweight, full-duplex, multiplexed transport protocol designed to bridge high-level host software (e.g., Go, C++, game engines, backend services) and resource-constrained microcontrollers (RTOS / bare-metal) over simple byte-stream interfaces (UART, USB CDC, TCP/Unix sockets).

### Core Architectural Principles

* **Channel-Oriented Abstraction:** Modeled after Communicating Sequential Processes (CSP), Transputer links, and Go channels. Multiple independent drivers, threads, or goroutines share a single physical link concurrently without blocking one another.
* **Symmetric Dual-Initiator Topology:** Either peer (Host or MCU) can initiate a transaction at any time without master-slave polling overhead.
* **Two-Phase Execution Model:** Supports both low-latency synchronous RPC (`immediate answer`) and non-blocking asynchronous operations (`two-phase deferred response`).
* **Minimal Footprint:** Requires no heavy broker infrastructure, dynamic heap allocation on the MCU, or complex wire-level state negotiation.

---

## 2. Addressing & Channel Multiplexing

ROS-Link uses an **8-bit Message Identifier (`ID`, `0x00–0xFF`)** to route packets to virtual channels and prevent identifier collisions between the two peers without hardware bus arbitration.

### 2.1 Direction Bit Partitioning

The 8-bit `ID` space is split into two equal 7-bit ranges (`128` slots per peer) using the Most Significant Bit (`MSB`, bit 7):

![ROS-Link Message Identifier (ID · 8 bits)](gen/roslink_id.svg)

*Figure 1 — ROS-Link Message Identifier (ID · 8 bits)*

**Table 1 — ROS-Link Message Identifier (ID · 8 bits)**

| Field | Bits | Width | Access | Description |
| --- | --- | --- | --- | --- |
| <a id="INIT"></a>**INIT** | [7] | 1 | rw | Transaction initiator: 0 = Host-initiated (0x00..0x7F: commands, queries), 1 = MCU-initiated (0x80..0xFF: async events, deferred results). Replies preserve the initiator's ID. |
| <a id="SEQ"></a>**SEQ** | [6:0] | 7 | rw | Channel slot (0..127 for Host) or sequence number (1..127 for MCU; 0 reserved for !reset) |


**Table 2 — ROS-Link Protocol Parameters**

| Name | Value | Description |
| --- | --- | --- |
| <a id="SLOTS_PER_PEER"></a>**SLOTS_PER_PEER** | 128 | Virtual channels per initiator (7-bit space) |
| <a id="RESET_ID"></a>**RESET_ID** | 128 | Reserved ID for unprompted !reset banner |
| <a id="WINDOW_SIZE"></a>**WINDOW_SIZE** | 16 | Default deduplication sliding window (W < 64) |
| <a id="MAX_RETRIES"></a>**MAX_RETRIES** | 5 | Default bounded retransmission attempts (N) |
| <a id="T_PROC_MS"></a>**T_PROC_MS** | 100 | Default round-trip processing allowance, ms |


### 2.2 Sequence & Allocation Rules

* **Host-Initiated (`0x00–0x7F`):** The Host allocates a free slot `ID` from a local pool of 128 virtual channels, binds a response channel/callback to it, and releases the slot upon receiving a matching `ID` reply, timeout, or link reset.
* **MCU-Initiated (`0x80–0xFF`):**
  * `ID = 0x80` (`seq = 0`) is strictly reserved for the unprompted `!reset` control banner and **must not** be used for regular unprompted events.
  * For regular events, the MCU maintains a 7-bit sequence counter `seq` in the range `1..127` (wrapping `127 -> 1`, skipping `0`) and sets bit 7 (`ID = 0x80 | seq`, yielding `0x81–0xFF`).
* **Local Concurrency:** Simultaneous access to the physical transmit stream by multiple local threads/tasks is serialized via a standard local mutex.

---

## 3. Frame Structure & Wire Format

ROS-Link operates on line-delimited ASCII/hexadecimal frames (`\n`-terminated) for human-readable diagnostics, zero-cost framing on UART, and immunity to binary delimiter collisions.

### 3.1 Frame Layout

![ROS-Link Wire Frame Layout](gen/roslink_frame.svg)

*Figure 2 — ROS-Link Wire Frame Layout*

**Table 3 — ROS-Link Wire Frame Layout**

| Offset | Field | Size | Value | Description |
| --- | --- | --- | --- | --- |
| `0` | <a id="ID"></a>**ID** | 8 bit | — | 8-bit ID encoded as 2 lowercase hex chars (%02x) [`roslink_id`](gen/roslink_id.md) |
| `1` | <a id="PAYLOAD"></a>**PAYLOAD** | rest | — | Variable-length 7-bit ASCII / hex payload |
| `1+PAYLOAD` | <a id="CRC32"></a>**CRC32** | 32 bit | — | IEEE 802.3 CRC-32 over ASCII ID+PAYLOAD (8 hex chars) covers ID, PAYLOAD |
| `5+PAYLOAD` | <a id="TERM"></a>**TERM** | 8 bit | 0x0A | Frame delimiter ('\n') |


1. **`ID` (2 hex characters):** 8-bit message identifier (`00` to `ff`), formatted in **lowercase hexadecimal** (`%02x`).
2. **`PAYLOAD` (variable length):** Command, arguments, or response string in 7-bit ASCII. Binary data (e.g., pass-through UART frames) is hex-encoded. An empty payload (`0` chars) is permitted only for control frames; standard acknowledgments carry at least 1 character (e.g., `"+"`).
3. **`CRC32` (8 hex characters):** Standard IEEE 802.3 CRC-32 checksum computed over the **exact ASCII byte sequence** of the concatenated `ID` (lowercase hex) and `PAYLOAD` strings—not over decoded binary values. Formatted in **lowercase hexadecimal** (`%08x`).
4. **`TERM` (`0x0A` / `\n`):** Frame delimiter. Any `\r` (`0x0D`) characters preceding `\n` are stripped by the receiver.

### 3.2 Frame Validation & Error Handling

Upon receiving a `\n`-terminated line:
1. Check minimum length (`>= 10` characters: `2` ID + `0` payload + `8` CRC; `>= 11` characters for frames with a non-empty payload such as `"+"`).
2. Parse `ID` and `CRC32` hex fields; compute `CRC32` over the raw ASCII slice `frame[0 : len-8]`.
3. **Silent Drop on Corruption:** If length, hex parsing, or CRC validation fails, the frame is silently discarded. The transport layer does not emit NAK frames; recovery is handled by the initiator's retransmission timer.

---

## 4. Interaction Patterns & Payload Conventions

ROS-Link supports two primary communication patterns over the same physical link.

### 4.1 Application-Level Payload Conventions

The transport layer treats `PAYLOAD` as an opaque string, but standardizes two minimal conventions for interoperability:
* **`"+"` (Minimal Acknowledgment):** Reserved as the standard positive acknowledgment when a command succeeds with no return data, or as a transport-level receipt for unprompted messages.
* **`"-<CODE>"` (Application Error):** Prefix `"-"` indicates an application-level execution or argument error (e.g., `"-ERR_ARGS"`). Transport layers do not interpret or retry application errors; they deliver them directly to the waiting caller.

### 4.2 Pattern A: Synchronous Request-Response (`Immediate Answer`)

Used for fast operations (reading GPIO states, setting parameters, querying status).

![Pattern A: Synchronous Request-Response (Immediate Answer)](gen/roslink_sync.svg)

*Figure 3 — Pattern A: Synchronous Request-Response (Immediate Answer)*

**Table 4 — Pattern A: Synchronous Request-Response (Immediate Answer)**

| # | From | To | Message | When | Note |
| --- | --- | --- | --- | --- | --- |
| 1 | Host (Peer A) | Host (Peer A) | Alloc slot ID = 0x05 | — | — |
| 2 | Host (Peer A) | MCU (Peer B) | [0x05] "gpi" + CRC ([`roslink_frame`](gen/roslink_frame.md)) | — | — |
| 3 | MCU (Peer B) | MCU (Peer B) | Execute & cache reply | — | — |
| 4 | MCU (Peer B) | Host (Peer A) | [0x05] "sw 0001 0000" + CRC ([`roslink_frame`](gen/roslink_frame.md)) | — | — |
| 5 | Host (Peer A) | Host (Peer A) | Close & release slot 0x05 | — | — |


### 4.3 Pattern B: Two-Phase Asynchronous Execution (`Deferred Response`)

Used for slow mechanical actions (dispensing items, printing, cryptographic challenges) or spontaneous hardware events (button press, sensor trigger) so the shared link is never blocked.

![Pattern B: Two-Phase Asynchronous Execution](gen/roslink_async.svg)

*Figure 4 — Pattern B: Two-Phase Asynchronous Execution*

**Table 5 — Pattern B: Two-Phase Asynchronous Execution**

| # | From | To | Message | When | Note |
| --- | --- | --- | --- | --- | --- |
| 1 | Host (Peer A) | MCU (Peer B) | [0x06] "dispense 1 5" + CRC ([`roslink_frame`](gen/roslink_frame.md)) | — | — |
| 2 | MCU (Peer B) | Host (Peer A) | [0x06] "+" + CRC (Queued) ([`roslink_frame`](gen/roslink_frame.md)) | — | — |
| 3 | Host (Peer A) | Host (Peer A) | Release slot 0x06 | — | — |
| 4 | MCU (Peer B) | Host (Peer A) | [0x81] "!dispense 1 1 4" + CRC ([`roslink_frame`](gen/roslink_frame.md)) | — | — |
| 5 | Host (Peer A) | MCU (Peer B) | [0x81] "+" + CRC ([`roslink_frame`](gen/roslink_frame.md)) | alt: ACK received | — |
| 6 | MCU (Peer B) | Host (Peer A) | [0x81] Retry (deduplicated) ([`roslink_frame`](gen/roslink_frame.md)) | else: not (ACK received) | (lost) |


1. **Phase 1 (Task Submission):** Host sends a command (`ID < 0x80`) and immediately receives `"+"` confirming the task is queued. Host releases channel `0x06`.
2. **Phase 2 (Completion / Event):** When the operation finishes, MCU initiates a new transaction (`ID >= 0x81`, e.g., `0x81`) carrying the result payload. Host immediately replies with `[ID: 0x81] "+"` to confirm delivery.

---

## 5. Reliability, Retransmissions & Deduplication

Because ROS-Link is designed for reliable short-haul links (board-to-board UART/USB), reliability is achieved through bounded retries and sliding-window deduplication.

![Host Virtual Channel Lifecycle](gen/roslink_channel_fsm.svg)

*Figure 5 — Host Virtual Channel Lifecycle*

**Table 6 — Host Virtual Channel Lifecycle**

| State | Output | Description |
| --- | --- | --- |
| <a id="FREE"></a>**FREE** (initial) | — | Slot available in pool (0x00..0x7F) |
| <a id="ACTIVE"></a>**ACTIVE** | — | Frame sent, waiting for matching ID |
| <a id="DONE"></a>**DONE** | — | Reply received (ok = true) |
| <a id="ERR"></a>**ERR** | — | ErrTimeout or ErrChannelClosed |

| From | To | Condition | Action |
| --- | --- | --- | --- |
| FREE | ACTIVE | Alloc() & Tx() | start T_wait, retries=0 |
| ACTIVE | ACTIVE | T_wait && retries < N | retransmit, retries++ |
| ACTIVE | DONE | Rx(matching ID) | deliver payload |
| ACTIVE | ERR | T_wait && retries == N | ErrTimeout |
| ACTIVE | ERR | Rx(!reset) | ErrChannelClosed |
| DONE | FREE | Release() | close(ch), slot = nil |
| ERR | FREE | Release() | close(ch), slot = nil |


### 5.1 Initiator Retransmission Policy & Channel States

* **Dynamic Timeout Calculation:** When sending a request, the timeout $T_{wait}$ accounts for UART serialization latency (assuming 10 bits per character for standard `8N1` framing) plus processing overhead on both peers:

$$
T_{wait} = \frac{(L_{tx} + L_{rx}) \times 10}{\text{BaudRate}} + T_{proc}
$$

where $L_{tx}$ and $L_{rx}$ are the total wire lengths in characters (including `ID`, `PAYLOAD`, `CRC32`, and `\n`), and $T_{proc}$ is the combined round-trip processing allowance (typically `100 ms`).

* **Bounded Retries:** If no matching `ID` response arrives within $T_{wait}$, the initiator retransmits the exact same frame (preserving `ID` and `CRC32`) up to $N$ times (typically $N = 5$).

* **Distinct Termination Outcomes:** A waiting virtual channel terminates in one of three distinct states:
  1. **Success (`ok = true`):** Matching `ID` reply received; channel is closed and slot is released.
  2. **Timeout Error (`ok = false, err = ErrTimeout`):** All $N$ attempts expired without reply; channel is closed, slot is released, and link watchdog/recovery may be triggered.
  3. **Channel Closed / Reset (`ok = false, err = ErrChannelClosed`):** An external reset (`!reset`) or shutdown event broadcast-closes all active channels (analogous to `close(ch)` in Go), unblocking all callers immediately with a distinct closed-channel signal rather than a timeout.

### 5.2 Responder Deduplication (Sliding Window)

If an acknowledgment (`"+"` or response) is lost in transit, the initiator will retransmit the request with the same `ID`. To guarantee **idempotency** (preventing double execution of commands):

* **Window Size Invariant:** To prevent sequence wrap-around ambiguity within the 7-bit (`128`-value) space, the deduplication window size $W$ must strictly satisfy:

$$
W < \frac{128}{2} \quad (W < 64)
$$

A default window size of **$W = 16$** leaves a safe margin of `112` sequence steps before any `ID` can be reused.

* **Responder Reply Cache (MCU side):** Maintains a circular buffer of the last $W$ processed requests (`0x00–0x7F`). If an incoming `ID` matches an active entry in the window, the responder **does not re-execute** the command; it simply retransmits the cached response payload.

* **Sequence Window Filter (Host side):** Tracks `nextExpectedSeq` (`1..127`) for incoming MCU-initiated frames (`0x81–0xFF`) using signed modulo-128 arithmetic (`seq = id - 0x80`):
  $$\Delta = (\text{seq} - \text{nextExpectedSeq} + 64) \bmod 128 - 64$$
  * $\Delta = 0$: New valid packet. Send `"+"` ACK, advance `nextExpectedSeq` (wrapping `127 -> 1`), and dispatch payload.
  * $-W \le \Delta < 0$: Recent duplicate (previous ACK was lost). Re-send `"+"` ACK, do **not** dispatch payload again.
  * $\Delta > 0$ or $\Delta < -W$: Out-of-window / stale packet. Ignore.

---

## 6. Session Reset, Resynchronization & Versioning

### 6.1 Reset Barrier (`!reset`)

To handle MCU reboots or hot-plug events cleanly:

1. Upon boot, the MCU emits an unprompted reset banner using the reserved identifier `0x80`: `[ID: 0x80] "!reset" + CRC`.

2. Receiving `"!reset"` acts as a global synchronization barrier:
   * **MCU side:** Clears its `W`-slot reply cache (`0x00–0x7F`) and resets its outgoing unprompted sequence counter to `seq = 1` (next event will use `ID = 0x81`).
   * **Host side:** Resets `nextExpectedSeq = 1` (for `0x81–0xFF`), resets its outgoing slot allocator index (`0x00–0x7F`), and broadcast-closes all pending virtual channels with `ErrChannelClosed` so waiting threads unblock immediately without leaking slots.
   * The Host then executes its out-of-band hardware configuration sequence (`ConfigCLI`).

### 6.2 Protocol Versioning

ROS-Link frames do not carry a wire-level version header in order to keep frame overhead constant at 11 bytes (`ID` + `CRC32` + `\n`). Protocol compatibility and capability negotiation are performed **out-of-band during the post-reset configuration phase (`ConfigCLI`)** via an explicit handshake command (e.g., querying firmware/protocol version before enabling operational drivers).

---

## 7. Implementation Best Practices

When implementing ROS-Link in production systems, adhere to the following invariants:
1. **Strict Slot Ownership & Cleanup:** Always release allocated `ID` slots (`0x00–0x7F`) in a `defer` / `finally` block upon completion, timeout, or reset. Never leave an unclosed channel in the routing table, or slot exhaustion will occur after 128 failed requests.
2. **Thread-Safe Channel Table:** Protect `Alloc()`, `Receive()`, and `Release()` operations on the routing table with the same mutex to prevent race conditions when a late reply arrives concurrently with a timeout or reset.
3. **Bounded MCU Retries:** Even for `unprompted` (`0x81–0xFF`) events on the MCU, enforce a maximum retry counter $N_{max}$ so a disconnected host does not permanently saturate the TX buffer.
