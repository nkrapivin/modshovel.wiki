# Welcome to the ModShovel wiki!

This page is a documentation for the ModShovel API.

***This wiki implies you have at least SOME knowledge of the GameMaker Language, if you're a complete newbie then PLEASE watch a few GM tutorials, I recommend Shaun Spalding they're cool.***

(also intermediate knowledge of Lua, especially of tables and why they're awful, e.g. ambiguity between key types)

- As of right now, the scripting implementation is based on Lua 5.4.3, there are no plans to change the language itself, but if a new minor update of Lua gets released, I will upgrade to it.

- Unlike in NetMission Engine, no parts of the Lua API are 'disabled' or 'nil'd out, the entire standard Lua library is available to you, both with `os` and `debug`. So PLEASE make sure that the mod is not malicious, it can easily drop an executable to your computer and run it, even with admin privs. (because the `uacme` joke exists...)

## (the obligatory..?) TODO List

This is a list of what's currently broken or not implemented:

- Ability to pass Lua functions as methods to GML. (getting GML methods from Lua will work, a one-way wrapper will be generated)
- Ability to construct GML structs from Lua. (except for GML functions or scripts that *return* structs)
- Ability to hook GML scripts/methods, runtime functions, or built-in variables. (not sure about scripts, but everything else is too dangerous)
- Implicit conversion between native Lua tables and Arrays/Structs. (since both structs and arrays are 'tables', I have no idea how to handle that)

As for now, you can write a helper that will call `array_create` and then copy all stuff from a Lua table to the GML array wrapper.

## Introduction

When the game boots, ModShovel will hook certain engine functions and wait until the game is right about to load the first room.

Once the engine has executed all global scripts, and tries to load the first room, LibModShovel will load a file called `main.lua`.

In this file you can place event hooks on objects, or make your own object, make an event in it, and place it into the first room before it's loaded.

As such, please don't do any room related stuff except for `room_instance_add` and getting `room_first`, only. those. two.

So uh... how do you actually do any of this? Well, all ModShovel stuff is implemented inside the `LMS` global table.

## LMS.Runtime

This is a Lua table that contains C closures (aka functions) that point to GML runtime functions (the ones explained on the docs).

The key is the runtime function name, value is the C closure itself.

Global GML scripts are accessed via `LMS.Scripts` (see below).

You call them exactly as you would in GML:

GML:
```js
var res = camera_create(); // don't forget to free the cameras that you create!
```

Lua:
```lua
local res = LMS.Runtime.camera_create() -- don't forget to free the cameras that you create!
```

Not much to say here, except that you can read the docs for all those functions on this page:

https://manual-en.yoyogames.com/

## LMS.Constants

This is a Lua table that contains every possible constant number imaginable.

The key is the name of the constant, the value is the number.

It has GM constants like `fa_right`, but also asset indexes like `oTitle`, and script **indexes** like `scribble_cache` (hi juju).

What it doesn't have is macros declared with `#macro macro_name macro_value` and enums, since those are preprocessed at compile-time and are unknown to me.

GM constants are *also* preprocessed at compile-time, but at least I know the values for them, you can dump them by decompiling `GMAssetCompiler`.

If you're interested, all values for GM constants as of runtime 2.3.3 are in `LibModShovel_GMConstants.cpp`.

The usage is again pretty simple:

GML:
```js
var obj = oTitle;
var name = object_get_name(obj); // "oTitle"
draw_set_halign(fa_left);
shader_set(shd_scribble);
```

Lua:
```lua
local obj = LMS.Constants.oTitle
local name = LMS.Runtime.object_get_name(obj) -- "oTitle"
LMS.Runtime.draw_set_halign(LMS.Constants.fa_left)
LMS.Runtime.shader_set(LMS.Constants.shd_scribble)
```

## LMS.Builtin

Contains a special userdata (NOT A TABLE) that allows you to get and set global built-in variables.

Those are **not** `global` variables as in the `global` object, those are variables such as `fps`, `working_directory`, `delta_time`, `webgl_enabled` and so on...

If you'll try to set a read-only built-in variable (for example `fps` or `delta_time`), then the game will hard-crash with an error message telling you the variable's name.

Refer to the GM docs for more information.

Usage:

GML:
```js
var mydir = working_directory;
show_debug_message("My working directory is: " + mydir);
```

Lua:
```lua
local mydir = LMS.Builtin.working_directory
print("My working directory is: " .. mydir) -- you can also use LMS.Runtime.show_debug_message if you're weird.
```

## LMS.Version

This is a Lua table that contains version information of ModShovel, as for now there's only one key `Date` which just returns the build date of ModShovel as a string.

Usage:

Lua:
```lua
local lmsdt = LMS.Version.Date -- will be something like "Sun Jan 16 07:36:03 2022"
LMS.Runtime.draw_text(16, 16, lmsdt)
```

## LMS.Garbage

This is a Lua table that's used internally by ModShovel, it has references to Lua hook functions etc and you should never touch it yourself.

It's there just to keep the Lua's garbage collector happy and not purge any stuff accidentally.

For your own good, just ignore that it exists.

Oh and if you set it to `nil` the game will most likely just crash with no error messages.

## LMS.Scripts

This is a Lua table that contains C closures (aka functions) that point to global GML scripts.

The key is the script name, the value is the C closure.

You just call them like you'd call runtime functions.

Usage:

GML:
```js
/// @function SomeGlobalScript(arg)
/// @description Defined in global scope, not a method. Also isn't GMDoc nice? Imagine if everybody documented what their scripts do.
/// @param {any} arg an argument that will be appended to a constant string
/// @returns {string} message 'a string, ' and your argument appended to it.
function SomeGlobalScript(arg) {
    return "a string, " + string(arg);
}

var v = SomeGlobalScript("hi");
show_debug_message(v);
```

Lua:
```lua
-- SomeGlobalScript is a YYC C++ function, and we're not the game's original author, so not provided here....

local v = LMS.Scripts.SomeGlobalScript("hi")
print(v)
```

## LMS.Global

This is a special reference to the `global` object.

It is NOT a regular room instance so passing it to room functions will cause a crash.

You can access it's variables as you would in GML though.

Usage:

GML:
```gml
global.some_var = 1337;
show_debug_message(string(global.some_var));
```

Lua:
```lua
LMS.Global.some_var = 1337
print(tostring(LMS.Global.some_var))
```

## LMS.Api

And now, the most horrible part, the ModShovel API.

This API allows you do to many many horrible things, including creating event hooks, doing a `with` statement, and even a small debug console.

Since this API has no GML equivalent (except for the `with` statement), no GML usage will be provided.

### LMS.Api.debugEnterReplLoop

Blocks the entire game and enters a small REPL (Read, Evaluate, Print) loop.

This is *very* similar to the `lua.exe` program by LuaBinaries, except it's way simpler and has no fancy features.

In this loop you can type very small Lua expressions in the debug console and inspect any return values or errors.

Since this particular REPL implementation is dumb simple, you have to do `return ` every time you actually want to return anything.

So typing `2` will throw a syntax error, but `return 2` will show you a number `2` in `Returns:`.

To break out of the REPL loop you have to type `quit` and press Enter. This will continue normal execution if possible.

Usage:

Lua:
```lua
-- somewhere when you want to break into the debug console
LMS.Api.debugEnterReplLoop()
-- after you type `quit` and press enter, code will continue execution.
-- keep in mind that variables may have changed (if you set them in REPL)
```

Debug Console:
```
Entering REPL loop, type 'quit' to continue...
> return "valid " .. "code"
Code: 0
Returns:
[1:string] = valid code
> return invalid code test
Code: 1
Returns:
[1:string] = [string "return invalid code test"]:1: <eof> expected near 'code'
> return type(LMS)
Code: 0
Returns:
[1:string] = table
> quit

Leaving REPL loop...
```

### LMS.Api.toInstance

Converts an instance id or an object index to a Lua struct reference that you can interact with.

Passing `LMS.Constants.noone` will return `nil` and passing a struct reference will just return it back.

If you pass an object index, the first instance of that object will be returned.

Usage:

Lua:
```lua
-- let's just call a random function that returns a random instance id...
local inst = LMS.Runtime.instance_create_depth(32, 32, -1000, LMS.Constants.oTitle)
-- inst.myvar = 123 -- will crash since it's just a number
inst = LMS.Api.toInstance(inst)
inst.myvar = 123 -- will work since it's a fancy struct reference now!
```

### LMS.Api.with

This function works like a with statement, but not quite.

The first argument can be either a struct reference, an object index, an instance id, `nil`, `noone`, `all`, basically the thing in brackets in a regular with() statement in GML.

The second argument is a function that will be called on every iteration of the with() loop, it gets three arguments:
rSelf - reference to the instance/struct you're with()ing with
rOther - reference to the instance/struct that called `LMS.Api.with` (just like in GML basically)
i - an index that starts at `1` and increments on every loop iteration

Usage:

GML:
```gml
myinstvar = 234;
with (obj_some) {
    x = 123; // touches self
    y = other.myinstvar; // touches self and gets value from other.
}
```

Lua:
```lua
-- TODO!
```

