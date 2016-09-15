- If you haven't already, follow the instructions in the [README](https://github.com/svoynow/elm-brownbag/blob/hello-world/README.MD)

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
- Note that there are no explicit type declarations, but it totally works!
- The compiler can almost always infer the types of your expressions and functions
- _However_ it is generally considered good style/manners to include them for documentation purposes
- Good to check and see if what the compiler thinks that types are match what _you_ think they are.
- It often helps to write the types *first* to make sure you know what you're trying to do, and so the compiler can help you get it right.

```elm
module Main exposing (..)

import Html exposing (..)

aString : String
aString = "I am a String"

aNumber : Int
aNumber = 12345

aList : List Int
aList = [1, 2, 3, 4, 5]

anotherList : List String
anotherList = ["foo", "bar", "baz"]

aTuple : (Int, String)
aTuple = (12, "foo")

myFunc : Int -> Int
myFunc = \x -> x + 1

type alias Person = 
  {
    name : String
  , address : String
  }

-- myRecord : { name: String, address: String} -- boo!
myRecord : Person  
myRecord = 
  {
    name = "John Doe"
  , address = "123 Main St."
  }

item : String -> Html a
item x = 
  li [] [text x]

main : Html a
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