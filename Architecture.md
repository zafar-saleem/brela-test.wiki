I had some options regarding choosing the best architecture for this app. One option was to choose simple components base architecture. I did not choose that because it could turn the project into `speghatti code` which is hard to read, maintain and scale.

`Redux`, a most widely use state management library for react, was another option. However, I did not choose that because `redux` would have been an overkill for such a small project. I had to write a lot of boilerplate code.

Another option I had was to use `React Context API with/without useReducer hook`. For such a small project I did not see this as a viable option by taking care of state at reducer level. Also scaling with this approach would be more cumbersome as everytime new page/component is added will have its own reducer to take care of the state.

Another option I had was to choose React Hooks architecture which I chose. This option for such a small project seems to be viable and it is scalable as you can add more pages into this project in `pages` folder and it will have its own `route` in `App.js` file.
