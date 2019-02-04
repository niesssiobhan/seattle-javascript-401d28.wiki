# Redux
* Jest:
   * Ability to run tests in parallel
   * Snapshot testing
   * Jasmine for assertion
   * Code coverage
   * In-built Manual mocking
* jest — Unit Testing framework for ReactJs developed by Facebook
* babel-jest — To support ES6 and ES7 for our tests
* enzyme — JS testing utility developed by Airbnb to make it easier to assert React Components
* react-addons-test-utils — Provides the React TestUtils which we won’t use directly but it is required as a dependency to enzyme
* react-test-renderer — Used to grab snapshot of DOM tree rendered by React DOM/ React Native components
* redux-mock-store — Used to mock our Redux store
* reducer consists of initial state and switch statement to handle every action
* Sometimes one switch/case may handle few actions, because the business logic is the same and outcome should be the same
* unit tests starts with boilerplate setup and writing empty tests just to outline what needs to be tested