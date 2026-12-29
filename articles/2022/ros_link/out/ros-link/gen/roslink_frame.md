**ROS-Link Wire Frame Layout**

| Offset | Field | Size | Value | Description |
| --- | --- | --- | --- | --- |
| `0` | <a id="ID"></a>**ID** | 8 bit | — | 8-bit ID encoded as 2 lowercase hex chars (%02x) [`roslink_id`](roslink_id.md) |
| `1` | <a id="PAYLOAD"></a>**PAYLOAD** | rest | — | Variable-length 7-bit ASCII / hex payload |
| `1+PAYLOAD` | <a id="CRC32"></a>**CRC32** | 32 bit | — | IEEE 802.3 CRC-32 over ASCII ID+PAYLOAD (8 hex chars) covers ID, PAYLOAD |
| `5+PAYLOAD` | <a id="TERM"></a>**TERM** | 8 bit | 0x0A | Frame delimiter ('\n') |
