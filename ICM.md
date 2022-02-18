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

### Start diagnostic session SID

To initiate a diagnostic session with the ECU, the data `10 87` would need to be sent to the ECU to initiate diagnostic session mode `87` with the ECU. OpenVehicleDiag will tell you if the ECU accepted or rejected (With the error code) the request. Getting `SubFunctionNotSupportedInvalidFormat` error message means that the ECU does not support the requested diagnostic session mode. 

```
0x720 | 10 81 // Ask ICM to enter diagnostic session mode '0x81'
0x728 | 50 81 // ICM accepted request
```

From testing, it would appear the ICM ECU only supports 2 session types.

* Session 0x81 - Default session mode
* Session 0x87 - Extended diagnostic session mode (Requires sending tester present every 2 seconds to keep ECU in this mode!)

### Reading DTCs from the ECU
