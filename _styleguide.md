##### :warning: Please enter "Edit" mode with this document to see markup and comments.

---
<TEMPLATE STARTS HERE>

<Replace the LIB_NAME with your library name>
_**Load the LIB_NAME library:**_

**`local lib = require('lib')`**

_Special notes can go here if needed._ (optional)

<Start of method section. Optional args go in brackets>
## .methodName(args,[optional_args])

> A short description of what the method does.

``` lua
--Put some simple example code here
--to illustrate the return values.
--You can provide more detail and
--examples further down in the doc.
local result, err = mylib.methodName()
if not err then
  p( result )
end
```

### Properties/Events/Args

Prop | Description
----: | ----------
`propOne` | A property called one. 
`propTwo` | A property called two.
`propN` | A property called N.

_You can add notes and special instructions here.  This is an area that will hold any tips or special treatment._ (optional)

#### Extended Notes/Examples/Concepts

``` lua
--More code examples or concepts. (optional)
local t = {}
function t.something()
  p( 'I like tea' )
end
return t
```

--- 

<TEMPLATE ENDS HERE>
<Repeat the method section as needed.>




