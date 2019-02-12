# Context and Hooks
* Context provides a way to share values between components without having to explicitly pass a prop through every level of the tree
* Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language
* Using context, we can avoid passing props through intermediate elements
* Context is primarily used when some data needs to be accessible by many components at different nesting levels
* sometimes the same data needs to be accessible by many components in the tree, and at different nesting levels
* When React renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider above it in the tree
* Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes
* One Provider can be connected to many consumers
* Providers can be nested to override values deeper within the tree
* All consumers that are descendants of a Provider will re-render whenever the Provider’s value prop changes
* A React component that subscribes to context changes. This lets you subscribe to a context within a function component
* To keep context re-rendering fast, React needs to make each context consumer a separate node in the tree
* If two or more context values are often used together, you might want to consider creating your own render prop component that provides both
* Hooks are backwards-compatible
* React will preserve this state between re-renders
* The only argument to useState is the initial state
* Hooks are functions that let you “hook into” React state and lifecycle features from function components
* Hooks don’t work inside classes — they let you use React without classes
* React provides a few built-in Hooks like useState
* create your own Hooks to reuse stateful behavior between different components
* Effects are declared inside the component so they have access to its props and state
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions
