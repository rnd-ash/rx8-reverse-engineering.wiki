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