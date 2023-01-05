[Here is the source for Registry][registry].

Originally this class was made to "hold" globals because "Globals Are Bad". But somethings *should* be globals; just about everything in your game is going to need to play sound, so why pass around a `Registry` instance just so you can feel good about not having globals? This class may go away in a future version.

To that end, the `Registry` has an `exposeGlobals` method that takes everything given to the registry and adds it to the global namespace.

Here's the old docs:

Try not to make globals. If you find yourself needing the same resources again and again in your `Scene`s or `GameObject`s, consider maintaining a `Registry` of those things.

That way your custom `Scene` or `GameObject` isn't looking in places it shouldn't for things it shouldn't have access to.

`Registry` is comically simple:

  * `add`: Store the `instance` in the `Registry` by the `key`.
  * `get`: Get whatever you stored before back out with this `key`.


[registry]: https://github.com/drhayes/squeak.lua/blob/main/squeak/registry.lua
