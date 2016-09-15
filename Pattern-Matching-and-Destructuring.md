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
  - Dealing with Maybe / Result

