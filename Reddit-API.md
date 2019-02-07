# Reddit API
* Entry Point
   * is going to be index.js and importing the dependencies that are needed
* Action Creators and Constants
   * this is going to be your app.js where you have the request, invalidate, and select functions 
* Reducers
   * this is going to be your reducers.js and you have your root reducer and the functions for posts and selected
* Store 
   * this is going to be your configureStore.js here are you are going to have your middleware and configure the store
* Container Components
   * this is going to be your containers/Root.js which will be the root of the app
   * this is going to be your containers/AsyncApp.js where you will import your component files and the asynchronous function and the handlers
* Presentational Components
   * this is going to be your components/Picker.js where the change is going to happen and what you want to happen
   * this is going to be your components/Posts.js where the posts are made  