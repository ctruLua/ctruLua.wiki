# GFX API

**Library name:** gfx<br>
**Related to:** 2D and 3D graphics

Note
----

Drawing functions are not implemented by the ctrulib.<br>
Basic 2D drawing uses [SF2Dlib](https://github.com/xerpi/sf2dlib).<br>
3D drawing is done with the GPU.<br>

Constant values
---------------

Framebuffer selectors;
* `gfx.GFX_TOP`: `0`, used to select the top screen framebuffer.
* `gfx.GFX_BOTTOM`: `1`, used to select the bottom screen framebuffer.
* `gfx.GFX_LEFT`: `0`, used to select the left framebuffer.
* `gfx.GFX_RIGHT`: `1`, used to select the right framebuffer.

Framebuffer formats:
* `gfx.GSP_RGBA8`: `0`, 4 bytes/pixel (8bit Red, 8bit Green, 8bit Blue, 8bit Alpha), _this is the default format_.
* `gfx.GSP_BGR8`: `1`, 3 bytes/pixel (8bit Blue, 8Bit Green, 8Bit Red).
* `gfx.GSP_RGB565`: `2`, 2 bytes/pixel (5bit Red, 6bit Green, 5Bit Blue).
* `gfx.GSP_RGB5_A1`: `3`, 2 bytes/pixel (5bit Red, 5bit Green, 5bit Blue, 1bit Alpha).
* `gfx.GSP_RGBA4`: `4`, 2 bytes/pixel (4bit Red, 4bit Green, 4bit Blue, 4bit Alpha).

Values for relative positions:
* `gfx.TOP_HEIGHT`: `240`
* `gfx.TOP_WIDTH`: `400`
* `gfx.BOTTOM_HEIGHT`: `240`
* `gfx.BOTTOM_WIDTH`: `320`

GPU/LCD managing
----------------

`number:format = gfx.getScreenFormat(number:screen)`: Get the format of the `screen`'s framebuffer.

`gfx.setScreenFormat(number:screen, number:format)`: Set the format of the `screen`'s framebuffer.

`number:screen, number:eye = gfx.getScreen()`: Get the current screen and eye, where all the draw operations are currently performed.

`gfx.startFrame(number:screen [, number:eye])`: Start drawing to a screen. `eye` is the left one by default. Must be called before any draw operation.

`gfx.endFrame()`: End drawing to a screen. Must be called after your draw operations.

`gfx.set3D(boolean:enable)`: Enable or disable the stereoscopic 3D on the top screen.

`gfx.flushBuffers()`: Flush the graphics buffers.

`gfx.swapBuffers()`: Swap the graphics buffers.

`gfx.render()`: Display any drawn pixel.

`number:fps = gfx.getFPS()`: Get the current number of frame per second.

Fonts managing
--------------

`userdata:font = gfx.font.getDefault()`: Return the default font used for drawing text.

`gfx.font.setDefault(userdata:font)`: Set the default font.

`userdata:font = gfx.font.load(string:path)`: Load the font at `path` and return it.

`font:unload()`: Unload a specified font.

Colors managing
---------------

`number:color = gfx.color.getDefault()`: Return the default color used for drawing.

`gfx.color.setDefault(number:color)`: Set the default color.

`number:color = gfx.color.getBackground()`: Return the background color.

`gfx.color.setBackground(number:color)`: Set the background color.

`number:color = gfx.color.RGBA8(number:r, number:g, number:b, number:a)`: return a color in RGBA8

//TODO: all colors formats//

2D basic shapes
---------------

`gfx.point(number:x, number:y [, number:color])`: Draw a point, a single pixel, on the current screen, at `x,y`, with the color `color`, or the default color if not specified.

`gfx.line(number:x1, number:y1, number:x2, number:y2 [, number:color])`: Draw a line between `x1,y1` and `x2,y2`, with the color `color`, or the default color if not specified.

`gfx.rectangle(number:x1, number:y1, number:width, number:height [, angle [, number:color]])`: Draw a rectangle starting at `x1,y1` of size `width,height`, rotated by `angle` radians (or 0 if not specified), with the color `color`, or the default color if not specified.

`gfx.circle(number:x, number:y, number:radius [, number:color])`: Draw a circle centered at `x,y` of radius `radius`, with the color `color`, or the default color if not specified.

`gfx.text(number:x, number:y, string:text [, number:size [, number:color]] [, userdata:font])`: Draw the text `text` at `x,y`. Size is the text size, or 9 by default. If `color` or `font` are not precised, they are default values.

Textures
--------

Constants:
* `gfx.texture.PLACE_RAM`: `0`, used to load a texture in the RAM.
* `gfx.texture.PLACE_VRAM`: `1`, used to load a texture in the VRAM.
* `gfx.texture.PLACE_TEMP`: `2`, used to load a texture in a temporary memory pool. Never use that, the memory will be emptied after a `gfx.render()` call.
* `gfx.texture.TYPE_PNG`: `0`, used to load a PNG texture.
* `gfx.texture.TYPE_JPEG`: `1`, used to load a JPEG texture.
* `gfx.texture.TYPE_BMP`: `2`, used to load a BMP texture.

`userdata:texture = gfx.texture.load(string:path, number:place [, number:type])`: Load a texture from the file at `path` to `place` and return it. If `type` is specified, it will force the function to load a texture of this type (type detection is normally based on the file name).

`texture:draw(number:x, number:y [, number:angle])`: Draw the texture `texture` at `x,y`, with angle `angle` (if specified).

`texture:scale(number:scaleX, number:scaleY)`: Re-scale the texture. Default is 1.0.

`texture:drawPart(number:x, number:y, number:partX, number:partY, number:partWidth, number:partHeight [, number:angle])`: Draw the part starting at `(partX,partY)` with the size `(partWidth,partHeight)` of the texture `texture` at `x,y`, with angle `angle` (if specified).

`texture:unload()`: Unload the texture `texture`.