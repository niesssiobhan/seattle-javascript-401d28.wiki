# Component Composition
* component lifecycle: details the life of a component
* components are born
* A component can only be in one stage at a time
* stays updating perpetually until it gets removed from the virtual DOM
* The lifecycle methods allow us to run code at specific points in the component’s life or in response to changes in the component’s life
* class-based components: the first method that runs is the constructor method
* constructor is where you would initialize component state
* determine if your component should re-render or not by returning true or false
* make your web app more efficient by cutting down on extra re-render
* forceUpdate is a method that directly causes a re-render
* getDerivedStateFromError on the other hand is a lifecycle method that isn’t directly part of the component lifecycle
* A higher-order component is a function that takes a component and returns a new component.
* setState is asynchronous
* The React context API allows you to create global context objects that can be given to any component you make
