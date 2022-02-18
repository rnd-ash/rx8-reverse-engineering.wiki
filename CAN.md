# CANBUS

The RX-8 has 1 High speed CAN Network (500kbps), which connects the following ECU's together. This CAN Network uses standard 11 bit addressing



## CAN IDs

|CAN ID|CAN DLC|Sender ECU|Description|
|:-:|:-:|:-:|:-:|
|0x430|7|ICM|Unknown|
|0x215|8|PCM|Unknown|
|0x201|8|PCM|Unknown|
|0x231|5|PCM|Unknown|
|0x240|8|PCM|Unknown|
|0x250|8|PCM|Unknown|
|0x420|7|PCM|Unknown|
|0x620|7|PCM|Unknown|
|0x630|8|PCM|Unknown|
|0x203|7|PCM|Unknown|
|0x650|1|PCM|Unknown|

## Diagnostic CAN IDs
These CAN IDs are only used for diagnostics, and are not normally
used during the normal operation of the vehicle. All ECUs on this car
utilize a version of the KWP2000 diagnostic protocol for diagnostics.

These IDs are used for ISO-TP communication in order to send large diagnostic payloads to and from a tester application. It would appear all the ECUs use an ISO-TP seperation time of 20ms and a block size of 8 frames. Flow control and data frames are ALWAYS padded to 8 bytes.

* **Recv CAN ID** - CAN ID the tester uses to send data to the ECU
* **Send CAN ID** - CAN ID the ECU uses to send data back to the tester

|ECU|Recv CAN ID|Send CAN ID|
|:-:|:-:|:-:|
|ICM|0x720|0x728|
|PCM|0x7E0|0x7E8|


## DBC for CAN Network
