- If you want to communicate with JS outside of you Elm app (possibly to integrate with a 3rd party library such as Google Maps), Elm provides the `port` mechanism

- There are two kinds of ports
  - inbound - where data from external JS gets sent into your Elm app. When you declare an inbound port