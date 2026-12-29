**Pattern B: Two-Phase Asynchronous Execution**

| # | From | To | Message | When | Note |
| --- | --- | --- | --- | --- | --- |
| 1 | Host (Peer A) | MCU (Peer B) | [0x06] "dispense 1 5" + CRC ([`roslink_frame`](roslink_frame.md)) | — | — |
| 2 | MCU (Peer B) | Host (Peer A) | [0x06] "+" + CRC (Queued) ([`roslink_frame`](roslink_frame.md)) | — | — |
| 3 | Host (Peer A) | Host (Peer A) | Release slot 0x06 | — | — |
| 4 | MCU (Peer B) | Host (Peer A) | [0x81] "!dispense 1 1 4" + CRC ([`roslink_frame`](roslink_frame.md)) | — | — |
| 5 | Host (Peer A) | MCU (Peer B) | [0x81] "+" + CRC ([`roslink_frame`](roslink_frame.md)) | alt: ACK received | — |
| 6 | MCU (Peer B) | Host (Peer A) | [0x81] Retry (deduplicated) ([`roslink_frame`](roslink_frame.md)) | else: not (ACK received) | (lost) |
