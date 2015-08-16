# Compiling the Lua library for 3ds

# This is bullshit. Do not even try.

Warning
-------

What I did worked, but it's not the cleanest way to do. Or maybe it is, but it should not be.
I used Lua 5.3.1, and compiled with devkitARM r44. Maybe some things can change.

Steps
-----

1. Get the Lua sources from [http://www.lua.org/ftp/](http://www.lua.org/ftp/) and extract it somewhere.
2. Open the Makefile, and set `PLAT` to `generic`
 * Set also `INSTALL_TOP` to `$(DEVKITPRO)`
 * Comment the lines defining `INSTALL_BIN`, `INSTALL_MAN`, `INSTALL_LMOD` and `INSTALL_CMOD` with a `#`.
 * Comment also any line using them, and also any line using/defining `TO_BIN` or `TO_MAN`.
3. In `luaconf.h`, uncomment the line `#define LUA_32BITS`.
4. You can now run `make install` to install the Lualib in devkit.