On the browser platform you will unavoidably be dealing with JSON. As well as handling with HTTP requests, you may also have occasion to create custom event handlers for your DOM elements, in which case you will be responsible for handling the payload.

You need a well defined way to police the boundaries between the more dynamic and less rich type system of Javascript and that of Elm. In other words, how to turn these blobs of JSON into well defined / typed Elm values, and vice versa (although that's more straightforward).

##### Encoding
[Json.Encode](http://package.elm-lang.org/packages/elm-lang/core/4.0.5/Json-Encode)
Elm has an opaque type `Value` to represent Javascript values. You can't directly construct one, but the `Json.Encode` package provides methods for creating them from various Elm types
```elm
> import Json.Encode exposing (..)
> int 5
5 : Json.Encode.Value
> float 5.0
5 : Json.Encode.Value
> bool True
True : Json.Encode.Value
> list [int 1, int 2,int 3,int 4]
{ 0 = 1, 1 = 2, 2 = 3, 3 = 4 } : Json.Encode.Value
> object [("foo", Json.Encode.int 10), ("bar", Json.Encode.string "baz")]
{ foo = 10, bar = "baz" } : Json.Encode.Value
```
Then to convert this to a string you call the `encode` function
```
-- encode : Int -> Value -> String -- the first parameter is just indentation for pretty-printing
> jsVal = object [("foo", Json.Encode.int 10), ("bar", Json.Encode.string "baz")]
{ foo = 10, bar = "baz" } : Json.Encode.Value
> encode 0 jsVal
"{\"foo\":10,\"bar\":\"baz\"}" : String
```
You would write code like this to generate a JSON payload for an HTTP Post

##### Decoding
[Json.Decode](http://package.elm-lang.org/packages/elm-lang/core/4.0.5/Json-Decode)
Unlike encoding, you won't generally be directly decoding JSON into Elm values (although you can). Instead you will most commonly be defining an `Encoder` that you will pass off to something (an HTTP task) to tell it how to handle the result before passing it back into your `update` function
