# Remote APIs
* When you call an asynchronous API, there are two crucial moments in time: the moment you start the call, and the moment when you receive an answer
* for any API request you'll want to dispatch at least three different kinds of actions: 1)An action informing the reducers that the request began 2)An action informing the reducers that the request finished successfully 3)An action informing the reducers that the request failed
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object
* function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed
* The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data
* Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API
* Using getState can be really useful to react differently depending on the current state
