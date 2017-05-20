``` lua
local ctr = require("ctr")

local keys = ctr.hid.keys()
while ctr.run() and not keys.held.start do
  ctr.hid.read()
  keys = ctr.hid.keys()
  -- Add some code here.
  ctr.gfx.render()
end
os.exit()
```
This small program does visually nothing. It keeps on looping, refreshing controls status, checking for the start button to be pressed, it then exits.

It's a sane base when working with ctruLua.