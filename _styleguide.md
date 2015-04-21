##### :warning: Please enter "Edit" mode with this document to see markup and comments.

---
<TEMPLATE STARTS HERE>
<Replace the LIB_NAME with your library name>

_**Load the LIB_NAME library:**_ <italic-bold>

**`local lib = require('lib')`** <bold-inline-code>

_Special notes can go here if needed._ (optional) <italic>

## .methodName(args,[optional_args]) <h2>

> A short description of what the method does. <blockquote>

``` lua <gate-lua>
--Put some simple example code here
--to illustrate the return values.
--You can provide more detail and
--examples further down in the doc.
local result, err = mylib.methodName()
if not err then
  p( result )
end
```

### Properties/Events/Args <h3>

Prop | Description <table header>
----: | ---------- <align Prop right>
`propOne` | A property called one. <add a row>
`propTwo` | A property called two. <add a row>
`propN` | A property called N. <add a row>

_You can add notes and special instructions here.  This is an area that will hold any tips or special treatment._ (optional) <italic>

#### Extended Notes/Examples/Concepts <h4>

``` lua <gate-lua>
--More code examples or concepts. (optional)
local t = {}
function t.something()
  p( 'I like tea' )
end
return t
```

--- <hr>

<TEMPLATE ENDS HERE>

<Repeat the method section as needed.>




