- Code is organized in modules. Every module begins with a declaration
```elm
module MyModule exposing (this, that, theOtherThing)
```
- `exposing` declares which names (functions / types etc.) your module makes available to other modules. Use `(..)` to expose everything
- You `import` other modules
```elm
import Html 
-- you can use all exposed names in Html, but must use the fully qualified name i.e. Html.text
import Html as H 
-- H is now an alias for Html so, H.text
import Html exposing (text, div)
-- you can use text and div without qualification, and all the other names are still available fully qualified
import Html as H exposing (text, div)
-- you can use text and div without qualification, and you can use the alias H to access all other names
```

If your app contains multiple modules, their names must match your directory structure.
```
├── Main.elm
├── views
│   ├── Calendar.elm
│   ├── Table.elm
├── types
│   ├── Msg.elm
│   ├── Model.elm
```
```Calendar.elm``` has to contain ```module Views.Calendar...```, ```Model.elm``` has to contain ```module Types.Msg....```

        