# Mongoose Middleware
* Middleware is also called pre and post hooks
* Middleware are functions which are passed control during execution of asynchronous functions
* Middleware is specified on the schema level and is useful for writing plugins
* Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware
* Document middleware functions, _this_ refers to the document: validate, save, remove, init
* Query middleware functions, _this_ refers to the query
* Query middleware is supported for the following Model and Query functions: count, find, findOne, findOnAndDelete, findOneAndRemove, remove, update, updateOne, updateMany
* Aggregate middleware executes when you call exec() on an aggregate object
* Aggregate middleware, _this_ refers to the aggregation object
* Model middleware functions, this refers to the model
* Model middleware is supported by the insertMany model function
* If you specify schema.pre('remove'), Mongoose will register this middleware for doc.remove() by default
* If you want to your middleware to run on Query.remove() use schema.pre('remove', { query: true, document: false }, fn)
* create() function fires save() hooks
* Pre middleware functions are executed one after another, when each middleware calls next
* Use Cases for Middleware: complex validation, removing dependent docs, asynchronous defaults, asynchronous tasks that a certain action tiggers
* pre hook errors out, mongoose won't execute subsequent middleware or the hooked function, instead it will pass an error to the callback and/or reject the returned promise
* when you have multiple errors and you call the next() function mongoose will only report the first error
* _post_ middleware are executed after the hooked method and all of its pre middleware have been done
* if there are 2 params in your post hook function mongoose will assume that the second param is a next()
* save() triggers validate()
* mongoose has a built in pre('save') hook that calls validate()
* Mongoose has both query and document hooks for remove()
* You are able to pass options to Schema.pre() and Schema.post() to switch whether Mongoose calls your remove() hook for Document.remove() or Model.remove()
* pre('save') and post('save') hooks are not executed  on update(), findOneAndUpdate(), and more
* document middleware, this refers to the document being updated which differs from Query Middleware