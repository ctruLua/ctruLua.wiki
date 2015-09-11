CTR API
-------

Main functions
--------------

`number:version = ctr.getFirmVersion()`: Return the version of the firmware.

`number:version = ctr.getKernelVersion()`: Return the version of the kernel.

`boolean:run = ctr.run()`: Return whether or not the program should continue (`false` if it should exit).

`number:time = ctr.time()`: Return the number of milliseconds since 1st Jan 1900 00:00.

GFX
---
See [here](./API:-ctr.gfx).

PTM services
------------

`ctr.ptm.init()`: Initialize the PTM services.

`ctr.ptm.shutdown()`: Disable the PTM services.

`number:? = ctr.ptm.getShellState()`: I don't know. Really.

`number:level = ctr.ptm.getBatteryLevel()`: Return the battery level.

`number:level = ctr.ptm.getBatteryChargeState()`: Return the charging status of the battery.

`number:steps = ctr.ptm.getPedometerState()`: Return the step count of the day.

`number:steps = ctr.ptm.getTotalStepCount()`: Return the total step count.

News
----

`ctr.news.init()`: Initialize the news system.

`ctr.news.notification(string:title, string:message, string:imagedata [, boolean:jpeg])`: Send a notification to the user via the notification system. It `jpeg` is `true`, `imagedata`  should be the content of a jpeg file; otherwise, it should be raw GPU image data. Please, don't spam it. That's bad. Really. **don't use it, WIP**

`ctr.news.shutdown()`: Disable the news system.

User (NYI by ctrulib)
---------------------

`string:username = ctr.user.getUsername()`: Return the user name.

HID
---

`ctr.hid.read()`: Read HID input. You need to call this each frame if you want to have the latest HID data.

`table:controls = ctr.hid.keys()`: return a table containing HID states.

The table is organized as following:
* `down`: down keys table.
* `held`: held keys table.
* `up`: up keys table

And the keys are: (all booleans)
* `a`
* `b`
* `x`
* `y`
* `select`
* `start`
* `l`
* `r`
* `zl`
* `zr`
* `left`
* `right`
* `up`
* `down`
* `touch`
* `cstickLeft`
* `cstickRight`
* `cstickUp`
* `cstickDown`
* `cpadLeft`
* `cpadRight`
* `cpadUp`
* `cpadDown`
* `dLeft`
* `dRight`
* `dUp`
* `dDown`

_Exemple_:
``` lua
local keys = ctr.hid.keys()
if keys.down.a then
  printf("You pressed A")
end
```

`number:x, number:y = ctr.hid.circle()`: return the position of the C-Pad.

`number:x, number:y = ctr.hid.touch()`: return the position of the stylus on the touchscreen.

`number:x, number:y, number:z = ctr.hid.accel()`: return the vector of the accelerometer.

`number:x, number:y, number:z = ctr.hid.gyro()`: return the rate of the gyroscope.

`number:volume = ctr.hid.volume()`: return the sound volume. (range: from `0` to `63`)

`number:3d = ctr.hid.pos3d()`: return the position of the 3D slider. (range: `0` to `1`, it's a float)

IR (Infrared communication)
---------------------------

`boolean:result [, number:errcode] = ctr.ir.init(number:bitrate)`: start the IR communication at `bitrate` bauds. If `result` is `true`, the communication began, and `errcode` is `nil`. If `result` is `false`, the communication failed to begin, and `errcode` contains the error code.

`ctr.ir.send(string:data [,boolean:wait])`: send `data` over the IR communication. If `wait` is true, wait until the data is sent.

`string:data = ctr.ir.receive([number:size [, boolean:wait])`: return the content of the IR buffer. The default `size` is the buffer size. If `wait` is true, wait until some data is received.

`ctr.ir.setBitRate(number:bitrate)`: set the bitrate of the IR communication.

`number:bitrate = ctr.ir.getBitRate()`: return the actual bitrate of the IR communication.

`ctr.ir.shutdown()`: turn off the IR module.

Microphone
----------

`boolean:result [, number:errcode] = ctr.mic.init(boolean:recording [, number:memsize])`: Initialize the microphone. `recording` defines the mode of the microphone: if `true`, you will be able to record sound data; if `false`, you will be able to check direct data. `memsize` defines the size of the buffer (in bytes). If `result` is `false`, the microphone failed to initialize, and `errcode` contains the error code.

`string:data = ctr.mic.read([number:size])`: read data from the microphone buffer. `size` is `1` by default.

`boolean:recording = ctr.mic.isRecording()`: return `true` if the microphone is recording, `false` otherwise.

`ctr.mic.setRecording(boolean:recording)`: enable or disable the microphone recording.

`ctr.mic.shutdown()`: disable the microphone.

HTTPC (Warning: doesn't work)
-----

`ctr.httpc.init()`: Initialize the HTTPC module.

`context:context = ctr.httpc.context()`: Create a HTTP context object.

`number:errcode = context:open(string:url [, number:defaultproxy])`: Open an URL in `context`.

`number:errcode = context:beginRequest()`: Begin a request to download the content at the URL.

`number:status = context:getStatusCode()`: Return the status code of the response.

`number:size = context:getDownloadSize()`: Return the size of data to download (in bytes).

`string:data = context:downloadData()`: Download and return some data.

`context:close()`: Close the context.

`ctr.httpc.shutdown()`: Disable the HTTPC module.

QTM (Head tracking)
-------------------

`ctr.qtm.init()`: Initialize the QTM module. Will certainly be removed and executed on loading.

`ctr.qtm.checkInitialized()`: Check if the QTM module is initialized, always return false on old 3ds.

`qtminfos:info = ctr.qtm.getHeadtrackingInfo()`: Return an object containing the coordinates of the head. The object can be indexed with a number between 1 and 4 to get `x,y` coordinates (yes, return 2 values, not a table).

`boolean:detected = qtminfos:checkHeadFullyDetected()`: Return whether or not the head is fully detected.

`number:x, number:y = qtminfos:convertCoordToScreen(number:coordIndex, [number:width, number:height])`: return the position of the head relative to the screen. The screen size can be specified with `width` and `height` (default `400` and `320`, the top screen width with some extra height (2*40px)).

`ctr.qtm.shutdown()`: Disable the QTM module. Will certainly be removed and executed on unloading.