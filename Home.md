Naming conventions for libraries:
* Every name is in lowerCamelCase.
* Functions are in tables, there should **not** be any free function. Preferably declare a single table. You **must** use a local table that will be returned at the end of the library for consistency.
* `system` table **must not** exist. Use `os` instead.

Note: This wiki should not be updated, as we now have a generated documentation on each build.
Check the releases tags and the commits to see what's done and what's not.

**DONE:**
* ctr.hid
* ctr.ptm
* ctr.gfx.color
* ctr.gfx.texture
* ctr.gfx.map

**WIP:**
* ctr.news
* ctr.gfx
* ctr.qtm

**DOCUMENTED:**
* ctr.hid
* ctr.ir
* ctr.mic
* ctr.httpc
* ctr.news
* ctr.ptm
* thread

**TODO:**
* a lot of things