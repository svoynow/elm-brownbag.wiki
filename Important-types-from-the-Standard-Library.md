- Not _built in_ but imported by default

##### Maybe
- Represents the idea of an optional value
- In principal the declaration looks like this:
```elm
type Maybe a = Nothing | Just a
```     
```elm
type alias User = 
  {
    name : String
  , address : String
  , phone : Maybe String
user1 = {name: "Joe", address: "123 Main St.", phone: Nothing}
user2 = {name: "Bob", address: "75 19th Ave.", phone: Just "4155431212"}
```
- If you write code that uses the phone field, the compiler will make you deal with the case where there is no value
- Some functions on Lists return a Maybe because the List itself may be empty.
```elm
-- from the List module
-- head : List a -> Maybe a -- returns Nothing if the list is empty or Just a if not

addOneToHead : List Int -> Maybe Int
addOneToHead x =
  case List.head(x) of
    Just val -> Just (val + 1)
    _ -> Nothing
```

##### Result
- Represents the idea of the result of the operation that may succeed or may return an error
```elm
type Result err val = Ok val | Err err
```
- If a function returns a Result, the compiler makes the caller deal with both the Ok and Err case. Just like we had to deal with the Nothing case in the Maybe example.
- examples: HTTP requests, calls to Geolocation and Local Storage APIs - anything that might fail.

##### Basic Data Structures
- List (we've seen)
- Array (for random access)
- Set
- Dict

Except for List, these are not default imports