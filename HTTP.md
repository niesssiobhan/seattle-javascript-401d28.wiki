# HTTP
* HTTP: Hypertext Transfer Protocol
* allows communications between a variety of hosts and clients
* communication between a host and a client occurs request/response pair
* HTTPS is for secure communications
* GET: fetch and existing resource 
* POST: create a new resource 
* PUT: update an existing resource
* DELETE: delete and existing resource
* HEAD: similar to GET but there is no message body. This is used to retrieve the server headers for a particular resource
* TRACE: this is used to retrieve the hops that a request takes to round trip from the server
* OPTIONS: this is used to retrieve the server capabilities
* 202: the request was accepted
* 204: there was no content
* 205: the content needs to be reset
* 206: the response only contains partial content
* 301: was moved permanently
* 303: the resource is temperately located in a new URL
* 304: the server has determined that the resource has not changed and the client should use its cached copy
* 400: there was a bad request
* 401: the request was not authorized
* 403: the request was forbidden
* 405: the method was not allowed
* 409: there was a conflict
* 501: the server does not yet support the requested functionality
* 503: this could happen if an internal system on the server has failed or the server is overloaded   