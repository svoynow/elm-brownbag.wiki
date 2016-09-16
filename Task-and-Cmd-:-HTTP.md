We've gone as far as `App.beginnerProgram` can take us. The `Html` module also provides `App.program` which has a slightly more complicated signature that allows your program to perform asynchronous tasks and listen for external events. 

It takes:
  - **init** - which is a tuple of the initial state of your model and a list of commands (`Cmd`) to perform asynchronously before initially rendering the view
  - **update** - the same as `beginnerProgram` except instead of just returning the new state of the model, returns a tuple of the model and a list of asynchronous commands (`Cmd`) to fire off
  - **view** - the same as `beginnerProgram`
  - **subscriptions** - this is for subscribing your update function to `Msg`s generated outside of your application (i.e. websockets, geolocation, time). Don't worry about the details for now

This is one of the harder bits of Elm to wrap your brain around. The Elm functions that you write don't actually _do_ anything, they just declaratively define for the runtime what you want to _have done_. 

The abstractions for this are `Task` and `Cmd`. A `Task` specifies the types of the possible error and the success.
Libraries that perform async actions (like HTTP) expose methods that return `Task`s.

For example here's the signature for `Http.get`
```elm
get : Decoder value -> String -> Task Error value
```
Let's unpack:

- a `Decoder` is a function that transforms a JSON string into some sort of Elm value (we'll get to these in a bit)
- `value` is the elm type that your `Decoder` will return
- the `String` is the URL to GET
- `Task Error value` means it will return a task that _when it gets executed_ will either return an `Http.Error` or a value of your type.
- Remember: creating a task doesn't actually _do_ anything, it's just a recipe

You can `Perform` a task. This transforms the the `Task` into a `Cmd`
- There's only one way (so far) that input gets into your program to change it's state, and that's your update function being called with a `Msg`
- You perform a task by specifying what sorts of `Msg` it should transform success and failure into.
```elm
perform : (x -> msg) -> (a -> msg) -> Task x a -> Cmd msg
```
Let's unpack:
- The third parameter is your Task with error type a and result type x
- The first and second parameters are functions that take each of those and turn them into a msg (here msg is a type variable, but in practice it's always going to be your `Msg` type). These are going to be data constructors of your `Msg` type that wrap up the `x` and `a` types respectively.
```elm
type Msg 
  = FetchData (List Things)
  | FetchDataError Http.Error
-- etc.
```
- Depending on whether the task results in the error or the result case, the appropriate one of those functions will be called, and wrapped up in that Cmd
- Walking through the process step by step
  - create a task (`Http.get` for example)
  - call perform on the task specifying the `Msg`s it should generate on success and failure
  - use the resulting Cmd in your programs `init`, or return it from your `update`
  - the Elm runtime will perform the task asynchronously and your update function will (eventually) receive the appropriate Msg and payload depending on success or failure





