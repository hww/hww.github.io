**ROS-Link Message Identifier (ID · 8 bits)**

| Field | Bits | Width | Access | Description |
| --- | --- | --- | --- | --- |
| <a id="INIT"></a>**INIT** | [7] | 1 | rw | Transaction initiator: 0 = Host-initiated (0x00..0x7F: commands, queries), 1 = MCU-initiated (0x80..0xFF: async events, deferred results). Replies preserve the initiator's ID. |
| <a id="SEQ"></a>**SEQ** | [6:0] | 7 | rw | Channel slot (0..127 for Host) or sequence number (1..127 for MCU; 0 reserved for !reset) |
