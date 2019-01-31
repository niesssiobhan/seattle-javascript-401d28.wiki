# Props and State
* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string
* cannot return false to prevent default behavior in React
* generally not need to call addEventListener to add listeners to a DOM element after it is created
* mutable state is typically kept in the state property of components, and only updated with setState()
* form elements such as <input>, <textarea>, and <select> typically maintain their own state and update it based on user input
* value attribute is set on our form element, the displayed value will always be this.state.value
* handleChange runs on every keystroke to update the React state, the displayed value will update as the user types.
* state mutation will have an associated handler function
* <textarea> uses a value attribute instead
* <select> creates a drop-down list
* <input type="text">, <textarea>, and <select> all work very similarly - they all accept a value attribute that you can use to implement a controlled component
* <input type="file"> lets the user choose one or more files from their device storage to be uploaded to a server or manipulated by JavaScript via the File API.