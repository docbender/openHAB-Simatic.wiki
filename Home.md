## Introduction

This binding for openHAB 3 has ability to connect Simatic PLC over Ethernet with isoTCP. So it is possible to connect to the Simatic PLC S7-200, S7-300, S7-400, S7-1200 and S7-1500 series. H-system is not supported.

Binding uses libnodave library to provide connection (https://sourceforge.net/projects/libnodave/). 

## Installation
Copy binding [release](https://github.com/docbender/openHAB-Simatic/releases) in ${OPENHAB_HOME}/addons folder.

## Bridge
A Simatic Bridge is needed to connect to PLC. It provides exactly one communication channel to single PLC. Basic configuration is determined by the IP address, rack and slot.

## Things
To any individual bridge things could be added. Things are user defined.

## Channels
Binding support openHAB channels types listed in the table. Individual channel type are converted to simple data types such as byte, word, double word, float, array, rgb.
 
<table>
  <tr><td><b>Channel type</b></td><td><b>Simatic data type</b></td><td><b>Address example</b></td><td><b>Notes</b></td></tr>
  <tr><td>Number</td><td>bit, byte, word, dword, float</td><td>IB0, E0.0, MW5, MD10, DB1.DBD4F</td><td>Numbers are represent in signed form. Their maximum value depends on the used type.<br>Floating point number is stored in 4 bytes formatted according to IEEE 754. PLC address for float must be specified as DWORD with 'F' sign at the end of address.</td></tr>
  <tr><td>Color</td><td>dword</td><td>MD100, DB1.DBD20</td><td>All color parts are transferred in one double word. Each color component corresponds to one byte. Bytes assignment:<br>RGB - byte 0 - Red, 1 - Green, 2 - Blue, 3 - Not used</td></tr>
  <tr><td>String</td><td>byte array</td><td>MB100[32], DB1.DBB0[20]</td><td>Array of bytes represent null terminated string. Length of array is specified in square brackets behind type definition (e.g. MB100[32] defines byte array at address MB100 with length 32 bytes)</td></tr>
  <tr><td>Contact</td><td>bit, byte</td><td>IB0, MB10.0, DB1.DBX0.0</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Switch</td><td>bit, byte</td><td>IB0, MB10.0, DB1.DBX0.0</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Dimmer</td><td>byte</td><td>MB100, DB1.DBB10</td><td></td></tr>
  <tr><td>Rollershutter</td><td>byte, word</td><td>MB5, MW5</td><td>If word for state is specified lower byte is for position, upper byte for StopMove/UpDown (1-Move,2-Stop,4-Up,8-Down). Otherwise only position is expected.</td></tr>
</table>