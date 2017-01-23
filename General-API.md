#General use API

##POST /api/v1/users/sign_in

Gets the authtentication token

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"111111"}}' http://localhost:3000/api/v1/users/sign_in`

##POST /api/v1/users

Registers a new user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"Hello1234"}}' http://localhost:3000/api/v1/users`