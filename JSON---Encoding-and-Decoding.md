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
```elm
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

Json.Decode provides function that give you decoders for all the basic types, and you put them together to build a `Decoder` for more complex types. (Note that a lot of these have the same names as the _encoder_ functions, so be careful if you're importing them into the same module)
```elm
> import Json.Decode exposing (..)
> anInt = "5"
"5" : String
> decodeString int anInt
Ok 5 : Result.Result String Int
> objWithInt = "{\"foo\": 5}"
"{\"foo\": 5}" : String
> decoder = "foo" := int -- means apply the int decoder to the field named "foo"
<decoder> : Json.Decode.Decoder Int
> decodeString decoder objWithInt
Ok 5 : Result.Result String Int
> anArray = "[1, 2, 3, 4, 5]"
"[1, 2, 3, 4, 5]" : String
> decodeString (list int) anArray
Ok [1,2,3,4,5] : Result.Result String (List Int)
```
- `list` is a function that takes a `Decoder` (in this case the one returned by `int`) and returns another decoder. So to decode a list of String, you'd create a decoder `List String`
- The most common case is to need to decode JSON into values of a type you have defined
```elm
> type alias BlogPost = {id : Int, title: String, body: String}
> postDecoder = object3 BlogPost ("id" := int) ("title" := string) ("body" := string)
<decoder> : Json.Decode.Decoder BlogPost
> postJson = "{\"id\": 11, \"title\": \"Hello World\", \"body\": \"Lorem Ipsum..\"}"
"{\"id\": 11, \"title\": \"Hello World\", \"body\": \"Lorem Ipsum..\"}" : String
> decodeString postDecoder postJson
Ok { id = 11, title = "Hello World", body = "Lorem Ipsum.." }
    : Result.Result String BlogPost
```




