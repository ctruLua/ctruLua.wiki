```
local hid = require("hid")
local gfx = require("gfx")

local keys = io.hid.read()
while os.run() and not keys.held.start do
  keys = io.hid.read()
  gfx.render()
end
os.exit()
```

This program does nothing, it just loops on rendering and reading keys. If `start` is pressed, the program terminates itself.