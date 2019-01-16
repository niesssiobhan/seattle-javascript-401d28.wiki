# Authorization
* JWTs can be signed using a secret a public/private key pair using RSA or ECDSA
* Signed tokens can verify the integrity of the claims contained within it
* encrypted tokens hide claims from other parties
* tokens are signed using public/private key pairs
* signature certifies that only the party holding the private key is the one that signed it
* Authorization: This is the most common scenario for using JWT
* Single Sign On is a feature that widely uses JWT
* Information Exchange: JSON Web Tokens are a good way of securely transmitting information between parties
* JWTs can be signed using public/private key pairs you are able to trust that the sender is who they say that they are
* signature is calculated using the header and the payload so you know that the content hasn't been tampered with
* JSON Web Tokens consist of three parts: header, payload, signature
* Header: consists of two parts: the type of the token, JWT, and the signing algorithm being used
* Payload: contains the claims
* Claims: statements about an entity and additional data
* There are three types of claims: registered, public, private
* Public claims: can be defined at will by those using JWTs
* Registered Claims: are a set of predefined claims which are recommended, to provide a set of useful, interoperable claims
* Private Claims: custom claims created to share information between parties that agree on using them and are neither registered or public claims
* Signature: to create the signature you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign it