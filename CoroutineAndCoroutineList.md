[Here is the source for Coroutine][coroutine]. [Here is the source for CoroutineList][coroutineList].

`Coroutine` provides a handy way of inserting scripted behavior to a `GameObject` or a `Scene`.

The `Coroutine` class provides methods for waiting for a set time or waiting for an animation to complete, etc.

Its constructor takes a function that is turned into a coroutine. The function should have this signature:

```lua
function(co, dt)
  -- co:wait(3)
  -- co:waitUntil(...)
end
```

The `co` argument passed to this function is the `Coroutine` instance itself. `dt` is the time parameter and is probably not needed the first time this function is called. Or ever. Still early days on the coroutine stuff.

The coroutine should `yield` so as not to cause an infinite loop or end too quickly. It will be resumed next frame; the two arguments it will be resumed with are `co`, the `Coroutine` instance, and `dt`, the time parameter for the update.

When the coroutine is dead, the `Coroutine`'s `update` method sets its `removeMe` property to `true`.

A `CoroutineList` maintains a list of `Coroutine` instances. As they complete and set their `removeMe` properties to `true` the list will remove the instances from itself.

A `CoroutineList` has an `add` method. The `add` method takes a function that will be passed as the constructor argument to a `Coroutine`. See above for its arguments.


[coroutine]: https://github.com/drhayes/squeak.lua/blob/main/squeak/components/coroutine.lua
[coroutineList]: https://github.com/drhayes/squeak.lua/blob/main/squeak/coroutineList.lua
