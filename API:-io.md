# IO API
**Table name:** io<br>
**Related ro:**<br>

HID
---

```table:controls, = io.hid.read()```: return a table containing HID states.

The table is organized as following:
* ```down```: down keys table.
* ```held```: held keys table.
* ```up```: up keys table

And the keys are: (all booleans)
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

_Exemple_:
```
local keys = io.hid.read()
if keys.down.a then
  printf("You pressed A")
end
```

```number:x, number:y = io.hid.circle()```: return the position of the C-Pad.

```number:x, number:y = io.hid.touch()```: return the position of the stylus on the touchscreen.

```number:x, number:y, number:z = io.hid.accel()```: return the vector of the accelerometer.

```number:x, number:y, number:z = io.hid.gyro()```: return the rate of the gyroscope.

```number:volume = io.hid.volume()```: return the sound volume.

IR (Infrared communication)
---------------------------

```io.ir.begin(number:bitrate)```: start the IR communication at ```bitrate``` bauds.

```io.ir.send(string:data [,boolean:wait])```: send ```data``` over the IR communication. If ```wait``` is true, wait until the data is sent.

```string:data = io.ir.receive([boolean:wait])```: return the content of the IR buffer. If ```wait``` is true, wait until some data is received.

```io.ir.setBitRate(number:bitrate)```: set the bitrate of the IR communication.

```number:bitrate = io.ir.getBitRate()```: return the actual bitrate of the IR communication.

```io.ir.shutdown()```: turn off the IR module.