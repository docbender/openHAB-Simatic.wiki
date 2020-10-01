## Introduction

This is wiki for openHAB 1 binding. It has ability to connect Simatic PLC over Ethernet with isoTCP. So it is possible to connect to the Simatic PLC S7-200, S7-300, S7-400, S7-1200 and S7-1500 series. H-system is not supported.

Binding uses libnodave library to provide connection (https://sourceforge.net/projects/libnodave/). 

## Supported data types
Binding support openHAB data types listed in the table. Individual item type are converted to simple data types such as byte, word, double word, float, array, rgb. For same types may be converted type defined, others has it strictly defined. Supported data types
 
<table>
  <tr><td><b>Item type</b></td><td><b>Supported data type</b></td><td><b>Notes</b></td></tr>
  <tr><td>Number</td><td>byte, word, dword, float</td><td>Numbers are represent in signed form. Their maximum value depends on the used type.<br>Floating point number is represented by float type. Float is stored in 4 bytes formatted according to IEEE 754.</td></tr>
  <tr><td>Color</td><td>hsb, rgb, rgbw</td><td>All color parts are transferred in one double word. Each color component corresponds to one byte. Assignment of bytes depending on the chosen data type is following:<br><br>HSB - byte 0 - Hue, 1 - Saturation , 2 - Brightness, 3 - Not used<br>RGB - byte 0 - Red, 1 - Green, 2 - Blue, 3 - Not used<br>RGBW - byte 0 - Red, 1 - Green, 2 - Blue, 3 - White</td></tr>
  <tr><td>String</td><td>array</td><td>Array of bytes. Length of array is specified in square brackets behind type definition (e.g. array[32] defines byte array with length 32 bytes)</td></tr>
  <tr><td>Contact</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Switch</td><td>byte</td><td>0 - off, 1 - on</td></tr>
  <tr><td>Dimmer</td><td>byte</td><td></td></tr>
  <tr><td>Rollershutter</td><td>word</td><td>Lower byte for position, upper byte for StopMove/UpDown command - 1-Move,2-Stop,4-Up,8-Down</td></tr>
</table>


## Binding configuration
In openhab.cfg is binding configured this way:

    ################################### Simatic Binding ######################################
    #
    # plc - define tagret PLC by IP address, cpu rack and slot. Definition look IP:rack.slot (ex.: 192.168.254.36:0.2). 
    # Above that communication type can be optionally specify at the end separate by semicolon.
    # Supported communication types : PG, OP, S7 and 200 (S7-200 connection).
    # It is possible defined more PLCs ex. plc, plc1, plc315,... 
    # 
    # refresh - check for new data interval - default 1000ms   
    #
    simatic:refresh=2000      
    simatic:plc=192.168.254.36:0.2
    simatic:plc1212=192.168.254.99:0.1:OP
    simatic:plc1515=192.168.254.127:0.1
    simatic:plc417=192.168.254.128:0.3
    simatic:plc200=192.168.254.128:0.3:200

When communication type is not specified, S7 is selected as default.

## Item configuration

Binding specify item configuration is located as usual in the brackets at the end of the configuration line. It consists of three compulsory and two optional parameters. 

Configuration format:

    simatic="plc name:simatic item address:[used data type]:[direction]"

<table>
  <tr><td><b>Configuration parameter</b></td><td><b>Description</b></td></tr>
  <tr><td>plc name</td><td>PLC name that is specified in binding configuration in openhab.cfg. For <i>simatic:plc=</i> plc name is <b>plc</b>. For <i>simatic:plc1=</i> plc name is <b>plc1</b>.</td></tr>
  <tr><td>simatic item address</td><td>It is the address under which the data is stored in the Simatic device (ex. DB1.DBX0.0, MW400, I5.4, QW80). Only Inputs(I), Outputs(Q), Flags(M) and Datablocks (DB) are supported.</td></tr>
  <tr><td>used data type</td><td>Optional. Allow define data type. See table <i>Supported data types</i></td></tr>
  <tr><td>direction</td><td>Optional. Can be <b>I</b> - input, <b>O</b> - output or <b>IO</b> - both (default). It is used only for request data from connected devices. So if all device items are outputs only, there would be no requesting for data from device.</td></tr>
</table>

Example of binding configuration:

    Dimmer    Item01    "Value[%d]"    { simatic="plc:MB0" }
    Number    Item02    "Value[%d]"    { simatic="plc:MD10:dword:IO" }
    Number    Item03    "Value[%f]"    { simatic="plc:MD24:float:O" }
    Number    Item04    "Value[%f]"    { simatic="plc:DB10.DBD4:float:I" }
    String    Item05    "Value[%s]"    { simatic="plc:DB10.DBB10:array[32]:O" }
    Color     TestColor01              { simatic="plc:MD100:rgb:O" }

### Items optimisation
For large project it is necessary to optimise transferred address space.
For fastest response is ideal put all data into one data area (datablock, bit memory, inputs, outputs) one by one without any gaps. That's because data from PLC are read in blocks. If there is gap between 2 defined data greater than 32 bytes, new read transaction is established. Same if there are lot of variables or gaps smaller than 32 bytes and block size is over limit. Maximum block size is PDU size depended. Its size is by PLC:
<table>
  <tr><td><b>PLC type</b></td><td><b>Supported<br>PDU size [B]</b></td><td><b>Maximum data size<br>in read transaction [B]</b></td></tr> 
  <tr><td>S7-300<br>S7-1200</td><td>240</td><td>222</td></tr> 
  <tr><td>S7-400<br>S7-1500 over CP1543</td><td>480</td><td>462</td></tr> 
  <tr><td>S7-1500</td><td>960</td><td>942</td></tr> 
</table>
Optimised address space = fewer blocks = fewer transactions = faster response

### Diagnostic item configuration
Binding itself offers some diagnostic states. There are available statuses for connected devices. These statuses can be provided into openHAB if they are properly configured (by use configuration parameter _info_ behind PLC name). 

PLC diagnostic info configuration format:

    simatic="plc_name:info:state"

Port statuses:
<table>
  <tr><td><b>Status</b></td><td><b>Description</b></td><td><b>Returned values</b></td></tr>
  <tr><td>state</td><td>Return current port status.</td><td>0 - Unknown<br>1 - Listening (opened and ready)<br>2 - Closed<br>3 - Not exist<br>4 - Not available (probably used)<br>5 - Response error (connection lost)</td></tr>
  <tr><td>previous_state</td><td>Return previous port status</td><td>Same as state</td></tr>
  <tr><td>state_change_time</td><td>Return time when status was changed</td><td>DateTime value</td></tr>
</table>

Example of diagnostic item configuration:

    Number    PortState            "PLC state [%s]"                 { simatic="plc:info:state" }
    Number    PortPreviouState     "PLC previous state [%s]"        { simatic="plc:info:previous_state" }
    DateTime  PortStateChangeTime  "PLC changed [%1$tA, %1$td.%1$tm.%1$tY %1$tT]"    { simatic="plc:info:state_change_time" }


