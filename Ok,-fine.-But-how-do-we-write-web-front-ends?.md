- The answer will seem familiar if you've worked with Redux (Dan Abramov, creator of Redux, cites Elm as 'prior art' for the design of Redux)

- First a summary, then we'll break it down. You create a `main` function that returns an instance of the `Program` type. This contains 3 things (there are more complicated versions, but we'll stick to this for now)
   - a `model` - this represents the state of your application. This is usually represented by a record type. You need to provide its initial state.
   - a `view` function that takes an instance of your model type and returns a tree of virtual DOM nodes
   - an `update` function that takes the current model, a message and returns a new model 

- Messages are a union type that you define to represent all the things that can happen in your app.
```elm
-- generally named Msg by convention
type Msg
   = UpdateNameField String
   | UpdateAddressField String
   | SubmitForm String
   | ReceiveFormResponse FormResponse
```

- In the community this goes by the name of the __The Elm Architecture__ or __TEA__ for short
- So, the skeleton of a basic Elm app looks like this:
```elm
module Main exposing (main)

import Html.App as App
import Html exposing (..)

type alias Model = 
  {

  }

model : Model
model = {}

type Msg = NoOp

view : Model -> Html Msg
view model = div [] []

update : Msg -> Model -> Model
update msg model = 
  case msg of
    NoOp -> model

main = 
  App.beginnerProgram { model = model, view = view, update = update}
```
---
- An outline of The Elm Architecture
  - Your model is the entire state of your application (the front end, anyway)
  - Your view is a pure function of your model
  - Your update function is the only way that your model changes (based on incoming messages)
  - There are only **3** sources for messages that get fed into your update function:
    - DOM events (click, focus, blur etc.)
    - The results of asynchronous tasks (i.e. HTTP Requests)
    - External events (mouse clicks, websocket data, clock ticks etc.)


- OK, now let's build something really simple, just a button and a counter.
- Then two separate buttons for increment and decrement
- Let's add a form field
- Then a button to clear it.
- You should get the idea of the flow of adding functionality to an Elm app
 - Figure out how you need to model the state, add field(s) to your model accordingly
 - attach events to your view
 - handle your new event(s) in your update
- The order in which you do these is a matter of taste, but you can see how the compiler makes sure you don't forget anything.