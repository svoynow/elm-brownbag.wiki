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
Functions can be declared to take / return _concrete_ types i.e. ```Pair Int Int`` or
can be _parametric_. For example:
```elm
length : List a -> Int
-- a is a type variable, length can take a List of anything
sum : List Int -> Int
-- sum will only take a list of Ints
```

So what's this about "one **or more** data constructors" ??

#### Sum Types / Union Types / Tagged Unions
- We've already seen one
```elm
type Bool = True | False
```
- True and False are the two data constructors for Bool
- We can use these just like Enums in a lot of other languages
```elm
type AccountType
  = Trial
  | Free
  | Premium
```
- But they are a lot more powerful than that
```elm
type User
  = Anonymous
  | LoggedIn String
```
- Can be recursive
- Can have type parameters
```elm
type Tree a
 = Leaf a
 | Branch (Tree a) (Tree a)
> x = Branch (Leaf "bar") (Leaf "foo")
Branch (Leaf "bar") (Leaf "foo") : Tree String
```
  