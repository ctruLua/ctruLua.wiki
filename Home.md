Naming conventions for libraries:
* Every name is in lowerCamelCase.
* Functions are in tables, there should **not** be any free function. Preferably declare a single table. You **must** use a local table that will be returned at the end of the library for consistency.
* `system` table **must not** exist. Use `os` instead.

**DONE:**
* Building something containing the Lua library.

**DOCUMENTED:**
* io.hid
* io.ir
* io.mic
* io.httpc
* os.news
* thread

**WIP:**
* nothing

**TODO:**
* everything