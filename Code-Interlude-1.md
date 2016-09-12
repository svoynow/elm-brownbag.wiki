- If you haven't already, follow the instructions in the [here](https://github.com/svoynow/elm-brownbag/blob/hello-world/README.MD)

- You can checkout the `records` branch if you'd like

- Let's take a closer look at some code

```Elm
module Main exposing (..)

-- a library for generating markup
import Html exposing (..)

aString = "I am a String"

aNumber = 12345

aList = [1, 2, 3, 4, 5]

anotherList = ["foo", "bar", "baz"]

aTuple = (12, "foo")

myFunc = \x -> x + 1

myRecord = 
  {
    name = "John Doe"
  , address = "123 Main St."
  }

item x = 
  li [] [text x]

main =
  ul []
    [
      item aString
    , item (toString aNumber)
    , item (toString aList)
    , item (toString anotherList)
    , item (toString aTuple)
    , item (toString (myFunc aNumber))
    , item (toString myRecord)    
    ]
```
- Note that there are no explicit type declarations here, and it is fully functional