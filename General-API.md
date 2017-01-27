#General use API

##POST /api/v1/users/sign_in

Gets the authtentication token as well as the user business if he has one.

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"example@klopp.co", "password":"111111"}}' http://klopp.co/api/v1/users/sign_in`

**Response example:**`{"user":{"id":3,"authentication_token":"ivWJexwA9V_Qvaz-coYj","email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-27T17:58:10.286Z","business_id":3,"username":"Tuco"},"status":"ok","authentication_token":"ivWJexwA9V_Qvaz-coYj","business":{"id":3,"name":"Los Pollos Hermanos","description":"Where something good is always cooking","image":{"url":"/uploads/business/image/3/pollos_hermanos_logo.jpg"},"created_at":"2017-01-24T19:45:18.081Z","updated_at":"2017-01-26T19:10:11.998Z"}}`

##POST /api/v1/users

Registers a new user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"example@klopp.co", "password":"111111", "username": "Tuco"}}' http://klopp.co/api/v1/users`

**Response example:**`{"state":{"code":0},"data":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:40:02.608Z","authentication_token":"ym5J8vU3oWAdvzVCZqUp","business_id":null}}`