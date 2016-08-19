## Auth ##

- This Api Authentication it's based on [JWT](https://jwt.io/) (Json Web Tokens).

- JWT provides two methods : `sign` and `verify`.

	- Sign method is used to combine the user data with a private key provided by the server that creates a token which is send back to the user from http-response.

	- Verify method is used for authentication and verification of user identity and credibility. This method verifies the token sended by the user with the private key registered by the server and if the result set is true the user are authenticated.
	
- The token generated can be passed in two forms on Http Request:
	
	- In the Headers, passing a header object with key `x-access-token` and the value is the token provided by the server with method sign.
	
	- In the query parameters, passing a query parameter `access_token` which is value are the token provided by the server with method sign  

### Routes ###

- `GET api/v1/getToken` - Get the token from the server for future Api authentication.

- The authentication is made by a middleware on the server side that intercepts the http-request and validates if the token it's correct or not. If the user as been successfully authenticated the middleware call the next function and the user can be perform some other requests to the Api. If the token it's incorrect a http-response it's back to the user with the information that the user has an invalid token. 