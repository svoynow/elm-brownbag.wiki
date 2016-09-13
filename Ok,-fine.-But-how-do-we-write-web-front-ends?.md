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