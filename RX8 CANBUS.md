The RX-8 has 1 High speed CAN Network (500kbps), which connects the following ECU's together. This CAN Network uses standard 11 bit addressing:

* PCM (Powertrain control module)
* ICM (Instrument cluster)
* ABS subsystem (This includes DSC and ESP systems)
* Immobilizer / unlock system

# CAN IDs

|CAN ID|CAN DLC|Sender ECU|
|:-:|:-:|:-:|
|0x430|7|ICM|
|0x215|8|PCM|
|0x201|8|PCM|
|0x231|5|PCM|
|0x240|8|PCM|
|0x250|8|PCM|
|0x420|7|PCM|
|0x620|7|PCM|
|0x630|8|PCM|
|0x203|7|PCM|
|0x650|1|PCM|

# Diagnostic CAN IDs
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


# Creating a DBC for the RX8s CAN Network

**What is a DBC?**

A DBC file is a standard file format used in the automotive industry to describe a CAN network, it shows the sending ECUs of each CAN frame, as well as each data field within the CAN frame, and the conversion from raw to real values. 

The DBC file specification can be viewed [here](https://docs.fileformat.com/database/dbc/)


The DBC for the RX-8 as reverse engineered by me can be viewed [here](https://github.com/rnd-ash/rx8-reverse-engineering/blob/main/rx8.dbc), it includes comments for each signal

---

For this, I first have to figure out how to tear apart CAN Frames and see what bits in each frame have what affect on the vehicle. To do this, I use OpenVehicleDiag's CAN Tracer feature:

![](images/can.png)

In this image, there 2 things of main interest:

* Yellow - This is the CAN Tx entry form, it allows for entering a manual CAN payload to send on the bus, in this image, I am telling OpenVehicleDiag to send this CAN frame every 50ms on the bus.

* Green - This shows the inputted data in binary, allowing for easier visualizaing of where each data field in the CAN Frame lies.

The main CAN reverse engineering process works like this:

1. Unplug the source ECU of the CAN data to be tested
2. Enter a known CAN frame from the source ECU into OpenVehicleDiag
3. Begin playing with each byte of the CAN frame, observing in the vehicle or bench if anything in the car changes, for example, seeing the engine RPM needle jump when changing a byte shows that the byte somehow effects engine RPM
