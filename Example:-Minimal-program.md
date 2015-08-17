``` lua
local ctr = require("ctr")

local keys = ctr.hid.read()
while os.run() and not keys.held.start do
  keys = ctr.hid.read()
  -- Add some code here.
  ctr.gfx.render()
end
os.exit()
```
This small program does visually nothing. It keeps on looping, refreshing controls status, checking for the start button to be pressed, it then exits.

It's a sane base when working with ctruLua.