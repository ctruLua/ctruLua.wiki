# GFX API

**Table name:** gfx<br>
**Related to:** 2D and 3D graphics

Note
----

Drawing functions are not implemented by the ctrulib.<br>
Basic 2D drawing is done with framebuffers.<br>
3D drawing is done with the GPU.<br>
The constants are not prefixed with "gfx". They are constants.

Constant values
---------------

Framebuffer selectors;
* ```GFX_TOP```: ```0```, used to select the top screen framebuffer.
* ```GFX_BOTTOM```: ```1```, used to select the bottom screen framebuffer.
* ```GFX_LEFT```: ```2```, used to select the left eye framebuffer.
* ```GFX_RIGHT```: ```3```, used to select the right eye framebuffer.

Framebuffer formats:
* ```GSP_RGBA8```: ```0```, 4 bytes pixels (8bit Red, 8bit Green, 8bit Blue, 8bit Alpha)

GPU/LCD managing
----------------

```gfx.setScreenFormat(number:screen, number:format)```: set the format of the ```screen```'s framebuffer.

2D basic shapes
---------------

```gfx.drawPoint(number:screen, number:x, number:y [, number:color])```: Draw a point, a single pixel, on the screen ```screen```, at ```x,y```, with the color ```color```, or white.

```gfx.drawLine(number:screen, number:x1, number:y1, number:x2, number:y2 [, number:color])```: draw a line between ```x1,y1``` and ```x2,y2```, with the color ```color```, or white.

```gfx.drawRectangle(number:screen, number:x1, number:y1, number:x2, number:y1 [, number:color])```: draw a rectangle with ```x1,y1``` and ```x2,y2``` as opposed angles, with the color ```color```, or white.
