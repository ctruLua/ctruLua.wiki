# Sprite API (Lua)

**Library name:** sprite.lua<br>
**Related to:** Sprites

Note
----

To destroy a sprite, just `nil` it.

Main functions
--------------

`sprite.new(texture:texture, number:framesizeX, number:framesizeY)`: Create a new sprite with the texture `texture`, each frame with the size `framesizeX,framesizeY`.

Sprite object
-------------

`number:animId = sprite:addAnimation(table:animation, number:delay)`: Add an animation to the sprite. `animation` is a list (indexed from 1 to n) which contains the frame index in the texture. Each frame is spaced of `delay` ms. Return the index of the frame.

`boolean:exists = sprite:setAnimation(number:animId)`: Set the animation of the sprite to `animId`. If `animId` is `0`, the sprite won't be drawn.

`number:frame = sprite:draw(number:x, number:y [, number:angle])`: Draw the sprite at `x,y`, with an angle if `angle` is specified.

`sprite:resetTimer()`: Reset the frame timer.