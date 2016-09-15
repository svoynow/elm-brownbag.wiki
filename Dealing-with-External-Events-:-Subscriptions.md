- What about things events that might change the state of your application that *aren't* DOM events?
 - Time
 - Geolocation
 - Data from websockets
 - Mouse and Keyboard events
- *Subscriptions*
 - `Html.App.program` expects a subscriptions function of type `Model -> Sub Msg`
 - `Sub` like `Cmd` is an opaque type that will at some point produce `Msg`s that will get fed into your input function
 - As with HTTP responses, when you set up a subscription, you need to specify what sort of `Msg` it should send your `update` function
 - The simplest example is from the `Time` package
```elm
module Subscriptions exposing (main)

import Time exposing (Time)
import Html.App as App
import Html exposing (..)
import Html.Attributes exposing (..)

type alias Model = 
  {
    lastTick : Time
  }

type Msg 
  = Tick Time

initialModel : Model
initialModel = 
  {
    lastTick = 0.0
  }

update : Msg -> Model -> (Model, Cmd msg)
update msg model = 
  case msg of
    Tick t ->
      { model | lastTick = t } ! []


view : Model -> Html msg
view model = body [style [("margin", "100px")]]
        [ 
          div [] [text <| toString model.lastTick] 
        ]

subscriptions : Model -> Sub Msg
subscriptions model =
      Time.every Time.second Tick
  
main : Program Never
main = App.program
  {
    init = initialModel ! []
  , update = update
  , view = view
  , subscriptions = subscriptions
  }
```
