# IO API
**Table name:** io<br>
**Related ro:**<br>

HID
---

```table:controls, = io.hid.read()```: return a table containing HID states. The table is organized as following:
* ```down```: down keys table.
* ```held```: held keys table.
* ```up```: up keys table
And the keys are:
* ```a```
* ```b```
* ```x```
* ```y```
* ```select```
* ```start```
* ```l```
* ```r```
* ```zl```
* ```zr```
* ```left```
* ```right```
* ```up```
* ```down```
* ```touch```
* ```stickLeft```
* ```stickRight```
* ```stickUp```
* ```stickDown```
* ```padLeft```
* ```padRight```
* ```padUp```
* ```padDown```