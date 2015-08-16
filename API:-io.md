# IO API
**Table name:** io<br>
**Related to:**<br>

HID
---

```table:controls = io.hid.read()```: return a table containing HID states.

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

```boolean:result [, number:errcode] = io.ir.init(number:bitrate)```: start the IR communication at ```bitrate``` bauds. If ```result``` is ```true```, the communication began, and ```errcode``` is ```nil```. If ```result``` is ```false```, the communication failed to begin, and ```errcode``` contains the error code.

```io.ir.send(string:data [,boolean:wait])```: send ```data``` over the IR communication. If ```wait``` is true, wait until the data is sent.

```string:data = io.ir.receive([boolean:wait])```: return the content of the IR buffer. If ```wait``` is 
true, wait until some data is received.

```io.ir.setBitRate(number:bitrate)```: set the bitrate of the IR communication.

```number:bitrate = io.ir.getBitRate()```: return the actual bitrate of the IR communication.

```io.ir.shutdown()```: turn off the IR module.

Microphone
----------

```boolean:result [, number:errcode] = io.mic.init(boolean:recording [, number:memsize])```: Initialize the microphone. ```recording``` defines the mode of the microphone: if ```true```, you will be able to record sound data; if ```false```, you will be able to check direct data. ```memsize``` defines the size of the buffer (in bytes). If ```result``` is ```false```, the microphone failed to initialize, and ```errcode``` contains the error code.

```string:data = io.mic.read([number:size])```: read data from the microphone buffer. ```size``` is ```1``` by default.

```boolean:recording = io.mic.isRecording()```: return ```true``` if the microphone is recording, ```false``` otherwise.

```io.mic.setRecording(boolean:recording)```: enable or disable the microphone recording.

```io.mic.shutdown()```: disable the microphone.

HTTPC
-----

```io.httpc.init()```: Initialize the HTTPC module.

```context:context = io.httpc.context()```: Create a HTTP context object.

```number:errcode = context:open(string:url [, number:defaultproxy])```: Open an URL in ```context```.

```number:errcode = context:beginRequest()```: Begin a request to download the content at the URL.

```number:status = context:getStatusCode()```: Return the status code of the response.

```number:size = context:getDownloadSize()```: Return the size of data to download (in bytes).

```string:data = context:downloadData()```: Download and return some data.

```context:close()```: Close the context.

```io.httpc.shutdown()```: Disable the HTTPC module.