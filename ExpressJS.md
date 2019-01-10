# ExpressJS
* middleware: functions that have access to request and response object
* (req, res): are modified by the middleware and are used for tasks like parsing request bodies, adding response headers and more
* the order that middleware is called is very important: the first functions is executed, then the route handler, and then the end of the function
* a route handler can be used as middleware itself
* cookie-parser: parses cookie header and populate req.cookies with an object keyed by cookie names
* express-session: creates a session middleware with the given option
* Router is like a mini express application
* Express 4.0 comes with the new Router
* Express 4.0 provides you with the routing APIs like .use, .get, .param, and route
* to start the application you will need to have package.json
* run npm install
* node will use the server.js file
* Express Router: it is a mini express application 
* you are able to create multiple express.Router()s and then apply them to your application and that is very powerful
* Using the Router you are able to create applications to be modular and flexible and doing so by creating multiple instances of the Router
* Rout Middleware router.use(): this is a way to do a thing before a request is processed. This could be things like checking if a user is authenticated, logging data for analytics
* you use router.use() to define middleware
* the order you place your middleware are routers are very important. Things will happen in the order that they appear
* Route Middleware for Parmas: creates middleware that will run for a certain route parameter
