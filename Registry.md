[Here is the source for Registry][registry].

Try not to make globals. If you find yourself needing the same resources again and again in your `Scene`s or `GameObject`s, consider maintaining a `Registry` of those things.

That way your custom `Scene` or `GameObject` isn't looking in places it shouldn't for things it shouldn't have access to.

`Registry` is comically simple:

  * `add`: Store the `instance` in the `Registry` by the `key`.
  * `get`: Get whatever you stored before back out with this `key`.


[registry]: https://github.com/drhayes/squeak.lua/blob/main/squeak/registry.lua
