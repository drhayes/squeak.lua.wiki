[Here is the source for GameObject][gob].

These are all the things in the game. They are *mostly* containers for `Component`s. `Component`s do basically all of the heavy lifting of the game.

`GameObject` has `x` and `y` properties for position. It also has `update` and `draw` and `sendMessage` methods. You probably won't need to override `update` and `draw` since you can add `Component`s that contain the actual logic, but maybe you don't need a whole `Component` for something that only works with one particular `GameObject`.

`sendMessage` is a good way to tell a `GameObject` and all its `Component`s that something happened to this `GameObject`. Maybe the `GameObject` is an enemy that was stomped by the player; you could then send it a `stomp` message so it can play an animation, play sounds, change its AI, whatever.

The methods to deal with `Component`s are:

  * `add`: Adds an instance of a `Component` to this `GameObject`.
  * `remove`: Removes an instance of a `Component` from this `GameObject`.
  * `has`: Returns `true` if a `Component` of this type is present in this `GameObject`.
    * Remember: pass the type of the `Component`, not the instance.
    * Also: This returns true if there is more than one as well!

`GameObject`s also have lifecycle methods:

  * `gobAdded`: Called when the `GameObject` is added to a `GobsList`.
  * `gobRemoved`: Called when the `GameObject` is removed from a `GobsList`.

`GameObject`s also have `update` and `draw` and `sendMessage` methods, but they only call the same methods on their contained `Component`s.



[gob]: https://github.com/drhayes/squeak.lua/blob/main/squeak/gameObject.lua
