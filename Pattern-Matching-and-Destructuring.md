##### Function Definitions
- Elm supports very limited pattern matching in function definitions
- Rule of thumb is that if you can now the exact shape of the input you can pattern match on it in function definition.
 - records, tuples, custom types with only one member (i.e. no | )
 - but *not* lists, union types
```elm
> type Foo = Foo Int
> fooInt (Foo x) = x
<function...
> fooInt (Foo 10)
10 : Int

> pairFirst (x, y) = x
<function...
> pairFirst (1,2)
1 : number

> sumTwoRecordFields {x, y} = x + y
<function...
> sumTwoRecordFields { x = 10, y = 20 }
30 : number
```
##### Let Assignments
- You can destructure tuples and records in `let` assignments
```elm
let
  {x, y} = myRecord
in
  x + y
```
##### Case Statements
- Pattern matching in case statements is *everywhere*
- Mainly for covering the various members of union types
  - Dealing with `Maybe` / `Result`
  - As we'll see soon the `update` function of an Elm web application
```elm
maybeWithDefault : Maybe Int -> Int -> Int
maybeInt maybe default = 
  case maybe of
    Just val -> val
    Nothing -> default
-- FYI there's a built in version of this.
``` 
  - The `update` function of an Elm web app is usually structured as a big `case` statement to handle all the possible message types. [e.g](https://raw.githubusercontent.com/svoynow/elm-brownbag/more-counter/Main.elm)

