The best way that I would teach a student about what I had read would be from a vocabulary/definitions/facts list.

# Different Kinds of Prototypal inheritance: ES6 and Edition

* Delegate Prototype: an object that serves as a base for another object.The new object then gets a reference to the prototype 
* Accessing the property of new object: checks the properties object first. If it is not found then it will check the prototype and make its way up the chain until it finally gets back to the Object.prototype
* Method delegation: this can preserve memory resources because you are going to need one copy of each method to be shared by all of the instances
* Preserve instance safety: this will require you to create a copy of the state for each object
* Concatenative inheritance: this is the process of copying the properties from one object to another without retaining a reference between the two objects
* Cloning: this is a great way to store default state for objects
* Functional mixins: these are functions created for the purpose of extending existing objects 
* Functions for extensions: the advantage to this is that it allows you to use the function closure to encapsulate private data, you are able to enforce private state
* Privileged methods: these are any methods defined within the closure's function scope 
* Stamp: it is a composable factory function that returns object instances based on its descriptor
* Composable: this is a stamp
* Methods: added to the object’s delegate prototype
* Properties: added to new object instances by assignment
* Initializers: array of functions that will run in sequence. Stamp details and arguments get passed to initializers
* staticProperties: set of static properties that will be copied by assignment to the stamp