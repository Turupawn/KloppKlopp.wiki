#General use API

##POST /api/v1/users/sign_in

Gets the authtentication token

Params:

* user
* email
* password

`curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"111111"}}' http://localhost:3000/api/v1/users/sign_in`

##POST /api/v1/users

Registers a new user

Params:

* user
* email
* password

`curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"Hello1234"}}' http://localhost:3000/api/v1/users`

#Normal users API

##Get /api/v1/users/get_businesses

Request all available businesses and how much klopps the current users has available for each business.

Params:

* user_token
* user_email

`curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"a@a.com"}' http://localhost:3000/api/v1/users/get_businesses`

##POST /api/v1/klopps/costumer_request

Request klopps to a business

Params:

* user_token
* user_email
* business_id

`curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_request`

#Businesses API

##GET /api/v1/klopps/costumer_requests

Gets the pending requests of the user business

Params:

* user_token
* user_email
* business_id

`curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_requests`

##POST /api/v1/klopps/redeem

Responds to a klopp request, giving klopps to the user

Params:

* user_token
* user_email
* klopp_request_id
* klopps
* invoice_number

`curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "klopp_request_id":3, "klopps":500, "invoice_number":"a4d321h809234f2"}' http://localhost:3000/api/v1/klopps/redeem`

##POST /api/v1/klopps/reject_request

Rechaza una solicitud de Klopps, en caso que un cliente la mande por accidente, por molestar etc...

Params:

* user_token
* user_email
* klopp_request_id

`curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "klopp_request_id":1}' http://localhost:3000/api/v1/klopps/reject_request`