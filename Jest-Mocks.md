# Jest Mocking

* Mocking: this is a technique to isolate test subjects by replacing dependencies w/ objects that you are able to control and to also inspect
* Dependency: this can be anything your subject needs to depends on
* Mocking Function: this is to replace something we do not control with something we do control
* Mocking Function features: capture calls, set return values, change the implementation
* Create mocking function: jest.fn()
* Mocking function modifications: you are able to change the return value, implementation, or promise resolution
* Use mocking function: passing it directly as an argument to the function you are testing. You are able to run your test subject then assert how the mock was called and with what arguments 
*  Types of module and function mocking in Jest: jest.fn = mock a function, jest.mock = mock a module, jest.spyOn = spy of mock a function
* jest.mock: does this automatically for all functions in a module
* jest.spyOn: does the same thing but allows restoring the original function
* Purpose for jest.spyOn: you use this to “spy” calls to the math function though you leave the original implementation in place
* Purpose for jest.mock: automatically set all exports of a module to the Mock Function