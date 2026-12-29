**Host Virtual Channel Lifecycle**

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
