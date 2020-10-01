## Introduction

This binding for openHAB 3 has ability to connect Simatic PLC over Ethernet with isoTCP. So it is possible to connect to the Simatic PLC S7-200, S7-300, S7-400, S7-1200 and S7-1500 series. H-system is not supported.

Binding uses libnodave library to provide connection (https://sourceforge.net/projects/libnodave/). 

## Installation
Copy binding [release](https://github.com/docbender/openHAB-Simatic/releases) in ${OPENHAB_HOME}/addons folder.

## Bridge
A Simatic Bridge is needed to connect to PLC. It provides exactly one communication channel to single PLC. Basic configuration is determined by the IP address, rack and slot.
### Bridge Configuration
Basic bridge configuration requires to know PLC address, rack and slot. Additional parameters can be defined.

<table>
  <tr><td><b>Parameter</b></td><td><b>Notes</b></td></tr>
  <tr><td>address</td><td>Network IP/Host address of PLC.</td></tr>
  <tr><td>rack</td><td>The rack number in which CPU is presented.</td></tr>
  <tr><td>slot</td><td>The slot number where CPU is inserted.</td></tr>
  <tr><td>pollRate</td><td>Read period [ms]. Default is 1000ms.</td></tr>
  <tr><td>charset</td><td>Define code page for communicated strings (e.g. ISO-8859-1, cp1250). If blank or wrong code page is defined, system code page is used. Used code page is printed into log file as INFO.</td></tr>
  <tr><td>communicationType</td><td>Which type of communication should be established. Possibilities are PG, OP, S7 (default).</td></tr>
  <tr><td>isS7200</td><td>Communication partner is CP243 (Simatic S7-200)</td></tr>
</table>

Bridge definition together with things can be defined in text files. See [generic things configuration](https://www.openhab.org/docs/configuration/things.html#defining-bridges-using-files) for details. In short text files .things are located in ${OPENHAB_CONF}/things folder. Basic bridge configuration with required parameters looks like this:

`Bridge simatic:bridge:<plc_id> "Label" @ "Location" [ address="<host/ip address>", rack="<rack number>", slot="<slot number>" ]`

Example:

`Bridge simatic:bridge:S7-416 "My PLC"  [ address="192.168.1.36", rack="0", slot="2", charset="ISO-8859-1" ]`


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