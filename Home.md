# DEPRECATED

As announced in February 2022 YCG Presents blogpost, Pocket Dungeon will get official modding support plus multiplayer plus DLCs, which makes this entire project deprecated. I cannot guarantee that ModShovel will function on any Pocket Dungeon builds newer than the Windows Steam Ver 1.0.3 32bit build.

If it doesn't run on versions newer than that, it's not my problem.

Overall that's a good thing. Thx YCG.

# Welcome to the ModShovel wiki!

This page is a documentation for the ModShovel API.

***This wiki implies you have at least SOME knowledge of the GameMaker Language, if you're a complete newbie then PLEASE watch a few GM tutorials, I recommend Shaun Spalding they're cool.***

(also intermediate knowledge of Lua, especially of tables and why they're awful, e.g. ambiguity between key types)

- As of right now, the scripting implementation is based on Lua 5.4.4, there are no plans to change the language itself, but if a new minor update of Lua gets released, I will upgrade to it.

- Unlike in NetMission Engine, no parts of the Lua API are 'disabled' or 'nil'd out, the entire standard Lua library is available to you, both with `os` and `debug`. So PLEASE make sure that the mod is not malicious, it can easily drop an executable to your computer and run it, even with admin privs. (because the `uacme` joke exists...)

## (the obligatory..?) TODO List

This is a list of what's currently broken or not implemented:

- Ability to hook GML runtime functions, or built-in variables. (possible, but too dangerous)

## Introduction

When the game boots, ModShovel will hook certain engine functions and wait until the game is right about to load the first room.

Once the engine has executed all global scripts, and tries to load the first room, LibModShovel will load a file called `main.lua`.

You usually `require()` other Lua files from that one, to not clutter the main file.

Then in modules you can place event hooks on objects, or make your own object, make an event in it, and place it into the first room before it's loaded.

As such, please don't do any room related stuff except for `room_instance_add` and getting `room_first`, only. those. two.

So uh... how do you actually do any of this? Well, all ModShovel stuff is implemented inside the `LMS` global table.

## Implicit table to array/struct conversion

When you pass a typical Lua table that was created in Lua to a GML function, the following conversion rules will be used:

- If your table only contains number keys, a GML array will be created.
- If your table has `nil` keys or keys that can't be `tostring()`ed, **an error will be thrown.**
- Otherwise, all keys will be stringified and an anonymous struct will be created with the values.

If you have nested tables inside the table, the same rules apply, recursively.

Keep in mind that in Lua arrays start at one, but in GML they start at zero, so when making an array the keys (aka indexes) will be decremented by one.

Also keep in mind that if you have 'holes' in your table (`nil` values), they _will be_ converted to GML `undefined`.

If you don't wish to have holes, make a little helper function that will make a new table with no `nil` values.

All arrays and structs are automatically garbage collected on the GameMaker side.

Usage:

Lua:

```lua
local t = { 1, 2, 3 }
LMS.Runtime.show_message_async(t) -- will show an array
```

```lua
local t = { a=123, b="a string!" }
LMS.Runtime.show_message_async(t) -- will show a struct
```

```lua
local t = { 0, 1, { a=456, c="789" } }
LMS.Runtime.show_message_async(t) -- will show an array where third element is a struct
```

```lua
local t = { 1, 2, nil, 10 }
LMS.Runtime.show_message_async(t) -- will show an array where third element is undefined, fourth element will be 10
```

```lua
local t = { 1, 2, 10, nil }
LMS.Runtime.show_message_async(t) -- will show an array with four elements, fourth element is undefined.
```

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

This is a Lua table that contains version information of ModShovel.

- `Version` contains the build datetime stamp as a string.
- `Debug` a boolean, `true` if ModShovel was built in a Debug configuration in Visual Studio.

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

If the argument is `nil` or `noone` the function will do nothing (and won't cause an error), just like the with() statement in GML.

The second argument is a function that will be called on every iteration of the with() loop, it gets three arguments (in left to right order):

- `rSelf` - reference to the instance/struct you're with()ing with.
- `rOther` - reference to the instance/struct that called `LMS.Api.with` (just like in GML).
- `i` - an index that starts at `1` and increments on every with loop iteration. may be useful.

Destroying `rSelf` or `rOther` while inside of a with() statement may cause glitches.

To do `continue;` in a `with()` statement, `return 0`, to stop the with() loop completely (skipping all next iterations), `return 1`.

Or you can also return constants `LMS.Api.fWithBreak` or `LMS.Api.fWithContinue`.

`fWithBreak` will also stop the loop entirely, `fWithContinue` will skip to the next object.

These constants only exist for code readability and there are no plans to introduce any special meaning for them other than what's already there.

Returning nothing will do an implicit `continue;` (i.e. go to the next object)

Usage:

GML:
```gml
myinstvar = 234;
global.lolwhat = "i need a hug";

with (oSome) {
    x = 123; // touches self
    y = other.myinstvar; // touches self and gets value from other.
    test = global.lolwhat; // touches self and gets from global
    other.myinstvar = "a string now!"; // touches other
}
```

Lua:
```lua
rSelf.myinstvar = 234
LMS.Global.lolwhat = "i need a hug"

LMS.Api.with(LMS.Constants.oSome, (function(rSelf, rOther, i) -- declare an anonymous function
    rSelf.x = 123 -- touches self
    rSelf.y = rOther.myinstvar -- touches self and gets value from other.
    rSelf.test = LMS.Global.lolwhat -- touches self and gets from global
    rOther.myinstvar = "a string now!" -- touches other
end))
```

### LMS.Api.createAsyncEvent

Takes two arguments:
- `map` DS Map index (usually from `LMS.Runtime.ds_map_create()`)
- `subtype` Async Event subtype constant (usually from `LMS.Constants.`)
- `bufferindex` **OPTIONAL, since 1.0.8.3** a buffer index that is present somewhere in the map as well.

For `subtype` values see this page:

https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FAsset_Management%2FObjects%2FObject_Events%2Fevent_perform.htm

This works exactly like the function provided by `RegisterCallbacks` if you've ever made native DLL GM extensions.

You give it a DS Map (must exist!) and an async event subtype, then on the next frame it'll make an async event where `async_load` will be your DS map.

After the event finishes for all objects, that DS Map will be automatically destroyed by GameMaker.

You must not destroy the DS map yourself before the event executes, or you'll crash the game.

Just ignore the DS map once you create an event.

Useful if you want to push fake Steam/SaveLoad events to the game.

You can also use this to exchange data between mods although... why???

**OPTIONAL, since 1.0.8.3**

There's a third optional argument which is a buffer index.

Once you pass a valid buffer, you must not destroy it yourself, it will be auto freed by GameMaker once the async event ends.

Basically the same DS Map rules apply, although you must add the buffer index as a key into the ds map yourself.

Usage:

Lua:
```lua
local m = LMS.Runtime.ds_map_create()
LMS.Runtime.ds_map_add(m, "event_type", "hello from modshovel!")
--[[ **OPTIONAL, since 1.0.8.3**
local b = LMS.Runtime.buffer_create(1, LMS.Constants.buffer_grow, 1)
LMS.Runtime.buffer_write(b, LMS.Constants.buffer_string, "Hello, this is data for some async event")
LMS.Runtime.ds_map_add(m, "buffer", b) -- do not forget.
LMS.Api.createAsyncEvent(m, LMS.Constants.ev_social, b) -- also pass the buffer index
]]--
LMS.Api.createAsyncEvent(m, LMS.Constants.ev_social) -- 'Async - Social' event
m = -1 -- b = -1
-- the DS map becomes owned by GameMaker
-- and will be freed automatically after the async event dispatches so we better unset our index.

-- somewhere in some async social event hook:
function myself.AsyncSocial(rSelf, rOther)
    local aload = LMS.Builtin.async_load
    print("-- async social --")
    print("event_type = " .. tostring(LMS.Runtime.ds_map_find_value(aload, "event_type")))
    print("-- async social end --")
end
```

### LMS.Api.createEventHook

This is the funniest function, allows to either create or place a hook on an object event.

It will not work correctly if there are existing instances of the object you're trying to hook, so either do any hooks before room start, or ensure that no instances of that object exist.

The arguments:

- `obj` the object index of the object you want to hook, either one from `LMS.Constants.` or `LMS.Runtime.object_add()`
- `evtype` the type of the event (`ev_` constant), e.g. Draw, Step or Create.
- `evsubtype` the subtype of the event (`ev_` constant), e.g. Draw Begin, Step End, or an object index for collision events.
- `hooktype` a string, must be either `"before"` or `"after"`, more hook types may be added later.
- `func` the function you wish to execute, it accepts two arguments, see below.

The arguments that `func` receives:

- `rSelf` reference to the self.
- `rOther` reference to other, in collision events this is the object that collided with you, otherwise it's identical to `rSelf` (interally `rSelf` is just duplicated)

The valid constants for `evtype` and `evsubtype` can be found here:

https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FAsset_Management%2FObjects%2FObject_Events%2Fevent_perform.htm

(keep in mind that in ModShovel they're all stored in the `LMS.Constants` table)

The function returns `nil` on a fatal error (object index is invalid?) and a unique hook identifier on success, the identifier can be used to overwrite the hook function that will be called.

If an event does not exist for that object, a dummy event class will be allocated. Just enough to make it work.

Keep in mind that `self` and `other` are also managed internally by ModShovel for GML function calls, so messing with those may break things.

For example if you do `rSelf = 123` then call a GameMaker function it'll still use the `rSelf` that got passed to you originally, since it's cached internally.

with() loops also have their `self` and `other` managed properly as you'd expect from GML.

Destroying an instance and accessing it's variables via `rSelf.something` afterwards may crash the game.

Usage:

Lua:

```lua
-- define events here:
LMS.Api.createEventHook(myself.obj, LMS.Constants.ev_create, 0, "before", myself.Create)
LMS.Api.createEventHook(myself.obj, LMS.Constants.ev_step, 0, "after", myself.Step)
LMS.Api.createEventHook(myself.obj, LMS.Constants.ev_draw, LMS.Constants.ev_draw_end, "after", myself.DrawEnd)
LMS.Api.createEventHook(myself.obj, LMS.Constants.ev_other, LMS.Constants.ev_social, "before", myself.AsyncSocial)
```

### LMS.Api.createScriptHook

Arguments:
- `scriptIndex` a script INDEX from `LMS.Constants`, NOT A SCRIPT REF FROM `LMS.Scripts`!
- `hooktype` a string, either `before` or `after`
- `func` function to be executed.

Arguments that `func` gets:
- `rSelf` reference to self inside the script
- `rOther` reference to other inside the script
- `tArgs` a Lua table with script arguments
- `Result` the current return value (in `Before` hooks it's either `0` or `nil` since the original wasn't called yet!)

Returns a unique hook id on success, throws an error on failure.

Usage:

Lua:

```lua
-- let's assume
-- myself is a table
-- {After;Before}_scribble_cache are functions inside the myself table.
my_script_hook = LMS.Api.createScriptHook(LMS.Constants.scribble_cache, "after", myself.After_scribble_cache)
my_script_hook_b = LMS.Api.createScriptHook(LMS.Constants.scribble_cache, "before", myself.Before_scribble_cache)
```

### LMS.Api.setHookFunction

Arguments:
- `hookid` a unique hook identifier returned by `createScriptHook` or `createEventHook`.
- `callable` a new function or callable that should be called, or `nil` to "pause" the hook.

This function will replace the Lua function that is to be called during the hook.

If you pass `nil` as the second argument, that particular hook instance will be "paused" until you set a valid callable again.

Returns a new unique hook id, as for now it's the same as `hookid` but this behavior may change in the future.

Usage:

Lua:

```lua
hook = LMS.Api.setHookFunction(hook, nil) -- pause the hook for now...
```

### LMS.Api.signalScriptAction

Takes a bitflag value, works exactly like `return (BitFlags)` inside an event hook, except it's for scripts only.

So to skip the next hook and after hooks inside a script hook you call

```lua
LMS.Api.signalScriptAction(LMS.Api.fSkipOriginal|LMS.Api.fSkipAfterHook)
```

### LMS.Api.fileWatch

*This function is only implemented since v1.0.4.0!*

Arguments:
- `fulldirpath` Full path to a directory that has to be observed.
- `callable` A callable or a function that will be called whenever a change happens and is thrown by the Windows API.

If no arguments are specified, or the first argument is `nil`, it will ask Windows to throw any events it currently has queued.

***As such, please call the function with no arguments every frame of the game so `callable` functions get called.***

Sets up a Windows directory watcher to watch for any file changes in a specified directory asynchronously.

This function will not watch recursively to save resources, and it will only watch for filename changes and write access operations.

Returns a unique file watch handle.

If an event ocurrs, `callable` will called with the following arguments:
- `handle` a unique file watch handle
- `data` a table:
  - `action`, can be `added`, `removed`, `modified`, `renamedOldName` or `renamedNewName`, any other string is an error.
  - `fileName` represents the filename behind the action, not a directory path, just the filename. Implying you preserve the directory path yourself.

If a Lua syntax/code error happens inside the `callable` function, the game won't crash, instead, a stacktrace will be printed to the console and the event will be cancelled. Allowing you to fix the error, resave the file and try again.

Sadly, if a GameMaker exception happens then you're out of luck, any GameMaker engine error will crash the game as usual, nothing I can do about that.

For a usage example, see `watcher.lua` from the Release zip.

### LMS.Api.setFileWatchFunction

Arguments:
- `handle` unique file watch handle
- `callable` function or callable to be called, or `nil`.

Allows to replace the function behind the `handle` file watch handle.

Returns a unique file watch handle, for now it's the same as `handle` but it may be different in the future if I were to update the API spec.

If `callable` is nil, all events will be silently ignored until you provide a valid callable/function again.

For a usage example, see `watcher.lua` from the Release zip.

Usage:

Lua:

```lua
watcher_handle = LMS.Api.setFileWatchFunction(watcher_handle, nil) -- pause the file watcher events.
watcher_handle = LMS.Api.setFileWatchFunction(watcher_handle, (function(myHandle, evData) print("hi ", myHandle, evData) end)) -- resume with a new function
```

### LMS.Api.setConsoleShow

Arguments:
- `doShow` true or false.

Sets the `show` state of the debug console window.

Passing true will show the window, false will hide it.

This will not clear any text inside the window.

Usage:

Lua:

```lua
LMS.Api.setConsoleShow(false) -- hide the console
LMS.Api.setConsoleShow(true) -- make it visible again
```

### LMS.Api.clearConsole

Arguments:
- none

Clears the console window.

If the window is hidden, causes undefined behavior.

It's not recommended that you call this function in a loop or every frame.

Usage:

Lua:

```lua
if not justthisonce then
    justthisonce = true
    LMS.Api.clearConsole() -- lol.
end
```

### LMS.Api.setConsoleTitle

Arguments:
- `newtitle` a string

Sets the new title for a console window.

If the window is hidden, causes undefined behavior.

Usage:

Lua:

```lua
LMS.Api.setConsoleTitle("Hello there!")
```

### LMS.Api.catchGMLExceptions

***This function is only present in versions 1.0.8.3 and above!***

Arguments:
- `doCatch` a truthy value

If the `doCatch` argument is 'truthy', GML exception handling will be enabled.

If it's nil, false, 0, or 'falsy', it will be disabled.

The function returns the previous state of the handler, true - was enabled previously, false - was disabled previously.

Usage:

Lua:

```lua
myself = { r=LMS.Runtime, s=LMS.Scripts, c=LMS.Constants, v=LMS.Version, b=LMS.Builtin, a=LMS.Api }

function myself.__msgh__(_err_)
    print("-- Exception: ", tostring(_err_))
    print(_err_.longMessage)
    return _err_
end

function myself.__init__(m)
    m.a.catchGMLExceptions(true)
    
    local ranOk, ret = xpcall(m.r.buffer_write, myself.__msgh__, -1234, -1235, -1236)
    if ranOk == false then
        print("Uh oh, see output above...")
    else
        print("Called ok! ret=" .. tostring(ret))
    end
    
    m.a.catchGMLExceptions(false)
end

myself:__init__()
return myself
```

### Event hook mechanics

All hooks are processed in a FIFO manner (or a queue, if you will).

Meaning the hook that's registered first, will be called first.

The hook routine works like this:

- obtain info about current event, set self/other/array owner context and backup previous values
  - loop (i=1, #beforeHookTable)
    - call beforeHookTable[i] hook if not nil, observe the return value, `continue;` if none, otherwise:
      - obtain first return value as a number, pop all other return values
      - if number has flag `fSkipNextHook`, increment `i` thus skipping the next hook
      - if number has flag `fSkipOriginal`, do not call the original method, **this decision lasts till the end of the event and cannot be cancelled**
      - if number has flag `fSkipAfterHook`, do not call after hooks, **this decision lasts till the end of the event and cannot be cancelled**
      - if number has flag `fSkipQueue`, stop executing before hooks (break out of the loop)
    - increment i
  - call original if exists and `fSkipOriginal` flag was not set.
  - loop(i=1, #afterHookTable) if flag `fSkipAfterHook` was not set
    - call afterHookTable[i] hook if not nil, observe the return value, `continue;` if none, otherwise:
      - obtain first return value as a number, pop all other return values
      - if number has flag `fSkipNextHook`, increment `i` thus skipping the next hook
      - if number has flag `fSkipOriginal`, no-op since we're already past the original
      - if number has flag `fSkipAfterHook`, no-op since we're already in an after hook loop
      - if number has flag `fSkipQueue`, stop executing after hooks (break out of the loop)
    - increment i
- restore the previous self/other/array owner context
- return

The `f` bitflags are in the `LMS.Api.` object.

Meaning you do `return LMS.Api.fSkipOriginal|LMS.Api.fSkipAfterHook` in a `before` hook to skip both all after hooks and the original.

`return 0` or `return LMS.Api.fSkipNone` will do nothing, so will `return nil` or just a `return`.

### Script hook mechanics

The execution order is the same as in event hooks.

The hook routine however is a tad bit different:

- obtain info about current event, set self/other/array owner context and backup previous values
  - loop (i=1, #beforeHookTable)
    - prepare a reference table with arguments (tArgs)
    - reset signalScriptAction flags
    - call beforeHookTable[i] hook if not nil:
      - observe the number set by signalScriptAction:
      - if number has flag `fSkipNextHook`, increment `i` thus skipping the next hook
      - if number has flag `fSkipOriginal`, do not call the original script, **this decision lasts till the end of the script and cannot be cancelled**
      - if number has flag `fSkipAfterHook`, do not call after hooks, **this decision lasts till the end of the script and cannot be cancelled**
      - if number has flag `fSkipQueue`, stop executing before hooks (break out of the loop)
      - if we didn't break or skip, only then:
      - copy the returned value into a temp result variable
      - copy the arguments from tArgs into temp variables
      - prepare for the next iteration, pop the ref table (if possible)
    - increment i
  - call original if exists and `fSkipOriginal` flag was not set, with arguments that could've been modified by Before hooks or not.
  - loop(i=1, #afterHookTable) if flag `fSkipAfterHook` was not set
    - prepare a reference table with arguments (tArgs)
    - reset signalScriptAction flags
    - call afterHookTable[i] hook if not nil, observe the return value, `continue;` if none, otherwise:
      - observe the number set by signalScriptAction:
      - if number has flag `fSkipNextHook`, increment `i` thus skipping the next hook
      - if number has flag `fSkipOriginal`, ignore (original has already been called or not)
      - if number has flag `fSkipAfterHook`, ignore (we're already in after hooks)
      - if number has flag `fSkipQueue`, stop executing after hooks (break out of the loop)
      - if we didn't break or skip, only then:
      - copy the returned value into a temp result variable
      - copy the arguments from tArgs into temp variables
      - prepare for the next iteration, pop the ref table (if possible)
    - increment i
- restore the previous self/other/array owner context
- deallocate temp argument array
- reset signalScriptAction flags
- return the temp result

A hook script function must always return some result, it can either be the `Result` argument or your own result.

Returning a different result than what was passed only makes sense in `After` hooks, since the original will overwrite any Result set by `Before` hooks.

But... if you have to return a result... how do you skip hooks?

To signal that you want to change the hook order, use the `LMS.Api.signalScriptAction` function.

It works exactly like `return (BitFlagsHere)` from an event.

## Shovel... Knight..?

Haven't talked about game-specific stuff because.... I don't know!

That's the neat part, *you* will get to poke at all the game scripts!

*You* will become a part of the great SK:PD reverse engineering effort!

I only know how GameMaker Studio runtime works, dunno about the game.

What I do know is that it's using Scribble v6.0 and Input... vsomething? by JujuAdams, they are both open source so peek at them.

Also do check the example script.
