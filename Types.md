##### Type aliases
- Two use cases
  - Records (as we've seen)
```elm
type alias Address = 
  { address : String
  , city : String 
  , state : String
  , zip : String
  }
```
  - Aliasing a built in type (to make code more self-documenting)
```elm
type alias Name = String
type alias Rank = Int
```
- Important to remember that the alias is still equivalent to the underlying type and will type check as such.

#### Algebraic Data Types (_jargon alert!_)
- Type declarations consist of two parts
  - a _type constructor_
  - one or more _data constructors_
```elm
type Point = Point Int Int
```
The type constructor is to the left of the = and the data constructor is to the right

_data constructor_ makes sense, since that's how you make a value of that type e.g.
```elm
> Point 0 10
Point 0 10 : Point
```
But _type constructor_???

Well, type definitions can have *type* parameters
```elm
type Pair a b = Pair a b
```
Here a and b can be _any_ types, but any actual instance will have those types filled in:
```elm
> type Pair a b = Pair a b
> Pair 10 "foo"
Pair 10 "foo" : Pair number String
```
If you wanted to annotate a function with Pair as the type of an argument or return value you'd have to supply real types
```
sum : Pair Int Int -> Int
...
```

So what's this about "one **or more** data constructors" ??

#### Sum Types / Union Types / Tagged Unions
- We've already seen one
```elm
type Bool = True | False
```
- True and False are the two data constructors for Bool

  