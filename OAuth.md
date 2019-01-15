# OAuth
* OAuth 2.0 allows users to share specific data with an application while keeping their usernames, passwords, and other information private
* OAuth 2.0 flow is specifically for user authorization
* designed for applications that can store confidential information and maintain state
* Client libraries are available for the following languages: Go, Java, .Net, Node.js, PHP, Python, Ruby
* access Google APIs must have authorization credentials that identify the application to Google's OAuth 2.0 server
* You need OAuth 2.0 credentials, including a client ID and client secret, to authenticate users and gain access to Google's APIs
* OAuth 2.0 authentication experience includes a consent screen that describes the information that the user is releasing and the terms that apply
* Authenticating the user involves obtaining an ID token and validating it
* commonly used approaches for authenticating a user and obtaining an ID token are called the "server" flow and the "implicit" flow
* Create an anti-forgery state token: creating a unique session token that holds state between your app and the user's client
* Send an authentication request to Google: forming an HTTPS GET request with the appropriate URI parameters
* Confirm anti-forgery state token: response is sent to the redirect_uri that you specified in the request
* Exchange code for access token and ID token: includes a code parameter, a one-time authorization code that your server can exchange for an access token and ID token
* Obtain user information from the ID token:  ID Token is a JWT that is, a cryptographically signed Base64-encoded JSON object
* Authenticate the user: obtaining user information from the ID token, you should query your app's user database