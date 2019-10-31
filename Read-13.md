## What is the JSON Web Token structure?

  * Header
  * Payload
  * Signature


## Header

  * The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm 
    being used, such as HMAC SHA256 or RSA.


## Payload 

  * The second part of the token is the payload, which contains the claims. Claims are statements about an entity 
    (typically, the user) and additional data. There are three types of claims: registered, public, and private 
    claims.
     * Registered claims: These are a set of predefined claims which are not mandatory but recommended, to provide 
       a set of useful, interoperable claims. Some of them are: iss (issuer), exp (expiration time), sub 
       (subject), aud (audience), and others.

     * Public claims: These can be defined at will by those using JWTs. But to avoid collisions they should be 
       defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant 
       namespace.

     * Private claims: These are the custom claims created to share information between parties that agree on 
       using them and are neither registered or public claims.

## Signature 

  * To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm 
    specified in the header, and sign that.
