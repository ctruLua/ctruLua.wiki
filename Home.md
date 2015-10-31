Naming conventions for libraries:
* Every name is in lowerCamelCase.
* Functions are in tables, there should **not** be any free function. Preferably declare a single table. You **must** use a local table that will be returned at the end of the library for consistency.
* `system` table **must not** exist. Use `os` instead.

Note: This wiki should not be updated, as we now have a generated documentation on each build.
Check the releases tags and the commits to see what's done and what's not.