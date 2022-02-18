# Rx8 reverse engineering notes


The ECUs used in this writeup / wiki are from a 2006 Series 1 RX-8 (231PS)


## A note about diagnostics

Diagnostic KWP2000 testing on all ECUs was conducted using the beta version of OpenVehicleDiag, avaliable [here](https://github.com/rnd-ash/openvehiclediag/tree/egui_ecu_diag). The backend for this application is the [ecu_diagnostics crate](https://github.com/rnd-ash/ecu_diagnostics).

## Understanding ISO-TP traces

ISO-TP traces in the wiki will be provided like the following example:
```
0x799 | 00 01
0x800 | 02 03 04 05 06 07 08 09 0A
```

The ISO-TP data in the examples is provided without any padding or extra data needed for the ISO-TP protocol. Any comments will be shown after `//` in the line:

```
<TX ADDR> | <DATA> // <COMMENT>
<RX ADDR> | <DATA> // <COMMENT>
```


## Mazda diagnostic specification findings

1. Mazda use the WRONG Negative response code on their ECU for invalid service in current session! According to the KWP2000 specification, if a Service is not supported in the current diagnostic session mode, then NRC `ServiceNotSupportedInActiveSession (0x80)` should be returned, instead they use `ConditionsNotCorrect (0x22)` negative response code.

2. They use diagnostic session `0x87` for extended diagnostics (`0x81` is default diagnostic mode)