# Gallery

Here's a gallery of snippets that illustrate the awesome power of this fully operational snippet plugin.

## Vim plugin boilerplate

The following snippet inserts boilerplate for a Vim plugin.
Note that `$1` is specified twice—the value you enter for the first occurence of `$1` is reused for all other `$1`.
`$0` is the last position.

```lua
pluginboilerplate = [[
" Author: Foo Bar <foo.bar@example.org>
" Description: $2

if exists('g:loaded_$1')
	return
endif
let g:loaded_$1 = 1

let s:save_cpo = &cpoptions
set cpoptions&vim

$0

let &cpoptions = s:save_cpo
unlet s:save_cpo]],
```

## Lua function support in snippets

The following snippet can be used to insert the current date:
```lua
 ["ymd"]   = "${=os.date('%Y-%m-%d')},
```

## Matching indentation

To have a multi-line snippet automatically match the surrounding indentation, you can use, e.g.,
```lua
["for"] = require'snippets'.u.match_indentation "for ${1:i} = 0, $2 do\n  $0\nend",
```
If you want to apply the indentation at expansion time (e.g., since you want to overload expansion to apply indentation to all snippets by default), you have to do
```lua
require'snippets'.expand_at_cursor((require'snippets'.u.match_indentation(S)))
```
(where `S` is the snippet string), since `match_indentation` actually returns multiple values.


## Random color

This gives a random color in hex format:

```lua
randcolor = function()
  return format("#%06X", math.floor(math.random() * 0xFFFFFF))
end;
```

## Copyright comment line

This uses the `force_comment()` utility function to turn this line into a filetype-specific comment:

```lua
copyright = require'snippets.utils'.force_comment [[Copyright (C) Foo Bar ${=os.date("%Y")}]];
```

## Applying transformations to placeholders

This takes the text entered for `$1`, strips everything before the final `.` (if there is one), and uses the result as the default text for `$2`:

```lua
req = [[local ${2:${1|S.v:match"([^.()]+)[()]*$"}} = require '$1']];
```
Note the use of `S.v` for the text entered for `$1`.