CTR API
-------

Main functions
--------------

`number:version = ctr.getFirmVersion()`: Return the version of the firmware.

`number:version = ctr.getKernelVersion()`: Return the version of the kernel.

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