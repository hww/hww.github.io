**Pattern A: Synchronous Request-Response (Immediate Answer)**

| # | From | To | Message | When | Note |
| --- | --- | --- | --- | --- | --- |
| 1 | Host (Peer A) | Host (Peer A) | Alloc slot ID = 0x05 | — | — |
| 2 | Host (Peer A) | MCU (Peer B) | [0x05] "gpi" + CRC ([`roslink_frame`](roslink_frame.md)) | — | — |
| 3 | MCU (Peer B) | MCU (Peer B) | Execute & cache reply | — | — |
| 4 | MCU (Peer B) | Host (Peer A) | [0x05] "sw 0001 0000" + CRC ([`roslink_frame`](roslink_frame.md)) | — | — |
| 5 | Host (Peer A) | Host (Peer A) | Close & release slot 0x05 | — | — |
