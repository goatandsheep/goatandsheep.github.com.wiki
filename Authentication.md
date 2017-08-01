Different ways of doing authentication

## Sessions

1. Have a database of all the people currently logged into the system
2. Include the client-side token at every request
3. Validate it every request

## JWT

> JSON Web Tokens

* Multiple values encoded with safe algorithms
* Values separated by periods