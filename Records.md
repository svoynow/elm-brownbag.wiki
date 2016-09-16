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
> user.firstName
"Bob" : String
```
- There's a special syntax for creating modified versions of existing records
```elm
> type alias Person =  { firstName : String, streetAddress : String }
> bob = Person "Bob" "123 Main St."
> mary = { bob | firstName = "Mary" }
{ firstName = "Mary", streetAddress = "123 Main St." }
    : { streetAddress : String, firstName : String }
> bob
{ firstName = "Bob", streetAddress = "123 Main St." } : Person
-- bob remains unchanged, mary is a different record. Everything is immutable
``` 

Elm supports `structural typing` for records
- this means that a function can be declared:
```elm
fullName : {firstName, lastName} -> String
fullName r = r.firstName ++ " " + r.lastName
```
- which means it will accept any record that has _at least_ those two fields

