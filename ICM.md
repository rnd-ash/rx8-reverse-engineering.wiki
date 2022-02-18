# Instrument cluster (ICM)

## Wiring for bench setup


## Diagnostic features

To diagnose the ICM on a bench, start a KWP2000 diagnostic session with the ECU in OpenVehicleDiag, using a sender address of 0x720 and a receive address of 0x728. Use default ISO-TP settings (Block size 8, seperation time 20ms):

![](images/icm_ovd_settings.png)

### Supported Diagnostic service ID's

* KWP StartDiagnosticSession (0x10)
* KWP ClearDiagnosticInformation (0x14)
* KWP ReadDiagnosticTroubleCodesByStatus (0x18)
* KWP ReadDataByLocalIdentifier (0x21)
* KWP ReadDataByIdentifier (0x22)
* KWP SecurityAccess (0x27)
* KWP DisableNormalMessageTransmission (0x28)
* KWP WriteDataByLocalIdentifier (0x3B)
* KWP TesterPresent (0x3E)
* KWP ControlDTCSettings (0x85)

OpenVehicleDiag can tell this to us by using the `Scrape services` button:

![](images/icm_ovd_scrape.png)

## Playing with diagnostic routines and services

This part is done by entering custom payloads into OpenVehicleDiag. Each example will have the sent payload to the ECU, as well as its response and what it means.

![](images/icm_ovd_custom.png)

### Start diagnostic session (SID 0x10)

To initiate a diagnostic session with the ECU, the data `10 87` would need to be sent to the ECU to initiate diagnostic session mode `87` with the ECU. OpenVehicleDiag will tell you if the ECU accepted or rejected (With the error code) the request. Getting `SubFunctionNotSupportedInvalidFormat` error message means that the ECU does not support the requested diagnostic session mode. 

```
0x720 | 10 81 // Ask ICM to enter diagnostic session mode '0x81'
0x728 | 50 81 // ICM accepted request
```

From testing, it would appear the ICM ECU only supports 2 session types.

* Session 0x81 - Default session mode
* Session 0x87 - Extended diagnostic session mode (Requires sending tester present every 2 seconds to keep ECU in this mode!)

### Read diagnostic trouble codes by status (SID 0x18)
**This service can be executed in any diagnostic mode**

According to the KWP2000 specification, the ICM ONLY supports reading all DTCs in the SAE J2012 format.

Trace with bench hardware:
```
0x720 | 18 00 FF 00 // Request All (FF00) DTCs in SAEJ2012 format (00)
0x728 | 58 02 D9 00 FF E5 16 FF // Found 2 DTCs
```
**Decoding identified DTCs**

 Looking at the response from the ECU (Excluding the SID), we get `02 D9 00 FF E5 16 FF`.

This means the ICM has 2 idenfied DTCs (Each is 2 bytes long + 1 status byte - as per the SAE J2012 specification):

`D9 00 FF // DTC is 0xD900 and status is 0xFF`

`E5 16 FF // DTC is 0xE516 and status is 0xFF`

To figure out the real DTC code (Human readable), we have to consult the SAE J2012 spec:

|Byte|Bit range|Description|
|:-:|:-:|:-:|
|1|7..6|Display character (P=`00`/C=`01`/B=`10`/U=`11`)
|1|5..4|Manufacturer/ISO code (`01` = manufacturer, `00 10 11` is ISO)|
|1|3..0|Area of vehicle system (Hex)|
|2|7..4|3rd character of DTC (Hex)|
|2|3..0|4th character of DTC (Hex)|

Taking the first DTC, we can write the first 1 byte in binary as `0b11011001` for `0xD9`.

Therefore, we can break the entire first DTC into this readable DTC code:
```
|     BYTE 1     |      BYTE 2    |
|1 1 0 1 1 0 0 1 | 0 0 0 0 0 0 0 0|
|\ / \ / \     /   \     / \     /|
  U   1     9         0       0   
```

Therefore, the human readable code is `U1900`. As the type of DTC is Manufactuer and not ISO, it means this DTC is custom to the Mazda ICM and not part of the standard ISO/SAE error OBD codes, but has something to do with the network of the car. Since the ICM is on a bench, it is fair to say this DTC probably means that the ICM cannot communicate with a ECU that is not currently part of the bench setup.

According to [This website](https://www.dtcdecode.com/Mazda), U1900 means `CAN communication bus fault - Receive error`

The status byte of `FF` means this DTC has been detected more than 1 time during multiple power cycles of the ICM, and it has resulted in the MIL lamp illuminating.

Following these steps, the second DTC (`E5 16`) can be decoded as `U2516` (CAN system communication failure according to SAE)


