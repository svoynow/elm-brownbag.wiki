- Very much like javascript objects with a couple of very important exceptions
 - No `this`
 - Fields are typed
- You can also think of them as [Tuples](Tuples) where the members have _names_
```elm
> myRecord = {firstName = "Bob", streetAddress = "123 Main St"}
{ firstName = "Bob", streetAddress = "123 Main St" }
    : { firstName : String, streetAddress : String }
> myRecord2 = {name = "Bob", address = "123 Main St"}
{ name = "Bob", address = "123 Main St" } : { address : String, name : String }
```
- `myRecord` and `myRecord2` have _different_ types
- Generally you give your record types a name with the using the _type aliases_
```elm
> type alias Person =  { firstName : String, streetAddress : String }
-- you also automatically get a constructor function
> user = Person "Bob" "123 Main St."
{ firstName = "Bob", streetAddress = "123 Main St." } : Person
-- and accessor functions
> .firstName user
"Bob" : String
```

