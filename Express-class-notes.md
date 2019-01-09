# Express
*Express flow
App.get('/foo', (req, res) => { }
* Req
body: this is not by default
header: { } these are inbound instructions
params: { } /foo/:id
method: " "
query: { } /foo?id=1+name=j
* every express value can take a 'next'
* Express gives you req, res, and next
* you should use req, res, and next all of the time
* you can use uuid instead of just id to get a new unique id each time