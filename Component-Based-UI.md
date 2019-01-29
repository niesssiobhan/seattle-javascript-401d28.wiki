# Component Based UI
* JSX: syntax extension to JavaScript
* React separates concerns with loosely coupled units called “components”
* Children with JSX: tag is empty, you may close it immediately with />
* JSX tags may contain children
* It is safe to embed user input in JSX
* React DOM escapes any values embedded in JSX before rendering them
* Everything is converted to a string before being rendered
* React.createElement() performs a few checks to help you write bug-free code but essentially it creates an object
* Elements are the smallest building blocks of React apps
* element describes what you want to see on the screen
* root: everything inside it will be managed by React DOM
* To render a React element into a root DOM node, pass both to ReactDOM.render()
* React elements are immutable
* when you create an element, you can’t change its children or attributes
