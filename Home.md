# Gallery

Here's a gallery of snippets that illustrate the awesome power of this fully operational snippet plugin.

## Lua function support in snippets

The following snippet can be used to insert the current date:
```lua
 ["ymd"]   = "${=os.date('%Y-%m-%d')},
```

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

## Lua `for` loop with matching indentation

This uses the `match_indentation()` utility function which indents your snippet correctly.
It also uses default values for variables (`i` for `$1`, `v` for `$2`, `t` for `$3`).

```lua
["for"] = require'snippets.utils'.match_indentation [[
for ${1:i}, ${2:v} in ipairs(${3:t}) do
    $0
end]]
```
