#General use API

##POST /api/v1/users/sign_in

Gets the authtentication token

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"example@klopp.co", "password":"111111"}}' http://klopp.co/api/v1/users/sign_in`

**Response example:**`{"user":{"id":3,"authentication_token":"67SjNKeYLdmzq9CHrUEs","email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:48:10.244Z","business_id":3},"status":"ok","authentication_token":"67SjNKeYLdmzq9CHrUEs"}`

##POST /api/v1/users

Registers a new user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"example@klopp.co", "password":"111111", "username": "Tuco"}}' http://klopp.co/api/v1/users`

**Response example:**`{"state":{"code":0},"data":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:40:02.608Z","authentication_token":"ym5J8vU3oWAdvzVCZqUp","business_id":null}}`