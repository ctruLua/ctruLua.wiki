# GFX API

**Table name:** gfx<br>
**Related to:** 2D and 3D graphics

Note
----

Drawing functions are not implemented by the ctrulib.<br>
Basic 2D drawing is done with framebuffers.<br>
3D drawing is done with the GPU.<br>

Constant values
---------------

Framebuffer selectors;
* `gfx.GFX_TOP`: `0`, used to select the top screen framebuffer.
* `gfx.GFX_BOTTOM`: `1`, used to select the bottom screen framebuffer.
* `gfx.GFX_LEFT`: `0`, used to select the left eye framebuffer. (technically the same as the `gfx.GFX_TOP` framebuffer)
* `gfx.GFX_RIGHT`: `2`, used to select the right eye framebuffer.

Framebuffer formats:
* `gfx.GSP_RGBA8`: `0`, 4 bytes/pixel (8bit Red, 8bit Green, 8bit Blue, 8bit Alpha)
* `gfx.GSP_BGR8`: `1`, 3 bytes/pixel (8bit Blue, 8Bit Green, 8Bit Red), _this is the default format_.
* `gfx.GSP_RGB565`: `2`, 2 bytes/pixel (5bit Red, 6bit Green, 5Bit Blue)
* `gfx.GSP_RGB5_A1`: `3`, 2 bytes/pixel (5bit Red, 5bit Green, 5bit Blue, 1bit Alpha)
* `gfx.GSP_RGBA4`: `4`, 2 bytes/pixel (4bit Red, 4bit Green, 4bit Blue, 4bit Alpha)

Values for relative positions:
* `gfx.TOP_HEIGHT`: `240`
* `gfx.TOP_WIDTH`: `400`
* `gfx.BOTTOM_HEIGHT`: `240`
* `gfx.BOTTOM_WIDTH`: `320`

GPU/LCD managing
----------------

`number:format = gfx.getScreenFormat(number:screen)`: Get the format of the `screen`'s framebuffer.

`gfx.setScreenFormat(number:screen, number:format)`: Set the format of the `screen`'s framebuffer.

`gfx.set3d(boolean:enable)`: Enable or disable the stereoscopic 3D on the top screen.

`gfx.flushBuffers()`: Flush the graphics buffers.

`gfx.swapBuffers()`: Swap the graphics buffers.

`gfx.render()`: Display any drawn pixel.

2D basic shapes
---------------

`gfx.drawPoint(number:screen, number:x, number:y [, number:color])`: Draw a point, a single pixel, on the screen `screen`, at `x,y`, with the color `color`, or white.

`gfx.drawLine(number:screen, number:x1, number:y1, number:x2, number:y2 [, number:color])`: draw a line between `x1,y1` and `x2,y2`, with the color `color`, or white.

`gfx.drawRectangle(number:screen, number:x1, number:y1, number:x2, number:y1 [, number:color])`: draw a rectangle with `x1,y1` and `x2,y2` as opposed angles, with the color `color`, or white.
