# Dynamic Forms

* Forms are integral to any modern application
* dynamic forms serve as a basic medium for users to interact with your app
* Developers rely on forms for everything: securely logging in the user, searching and filtering the product list, booking a product, and building a cart, etc
* More complex applications built for enterprises are usually more form-intensive, with the input fields spanning over multiple tabs
* Unlike other DOM elements, HTML form elements work differently in React
* each input element gets a component of its own
* The container component is responsible for maintaining the state
* a callback function to handle form events and then using the container’s state to store the form data
* The callback function is triggered on events, including change of form control values, or on form submission
* The function then pushes the form values into the local state of the component and the data is then said to be controlled by the component
* Elements like <input>and <textarea> maintain their own state, which they update when the input values change
* You can query the DOM for the value of an input field using a ref
* React recommends using controlled components over refs to implement forms
* Controlled components are more straightforward — the form data is handled by a React component
* Creating a reusable form component from scratch will help you bolster your understanding of React forms
* in JavaScript, class methods are not bound by default
* Alternatively, you can use class fields to do binding outside the constructor

