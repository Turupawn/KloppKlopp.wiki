#General use API

##POST /api/v1/users/sign_in

Gets the authtentication token

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"111111"}}' http://localhost:3000/api/v1/users/sign_in`

##POST /api/v1/users

Registers a new user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user":{"email":"a@a.com", "password":"Hello1234"}}' http://localhost:3000/api/v1/users`

#Normal users API

##Get /api/v1/users/get_businesses

Request all available businesses and how much klopps the current users has available for each business.

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"a@a.com"}' http://localhost:3000/api/v1/users/get_businesses`

**Response example:** `{"businesses":[{"business":{"id":1,"name":"A","description":"AA","image":{"url":"/uploads/business/image/1/a.png"},"created_at":"2017-01-16T19:07:27.751Z","updated_at":"2017-01-16T19:43:04.705Z"},"klopps":376},{"business":{"id":2,"name":"B","description":"BBx","image":{"url":"/uploads/business/image/2/rect3578.png"},"created_at":"2017-01-16T20:50:19.649Z","updated_at":"2017-01-16T20:53:53.318Z"},"klopps":0},{"business":{"id":3,"name":"Taco pollo","description":"el taco mas pollo","image":{"url":"/uploads/business/image/3/lolz.png"},"created_at":"2017-01-18T01:55:02.276Z","updated_at":"2017-01-18T01:55:02.276Z"},"klopps":0},{"business":{"id":4,"name":"Mc Donalds","description":"Amalo","image":{"url":"/uploads/business/image/4/ronn.jpg"},"created_at":"2017-01-18T20:51:18.588Z","updated_at":"2017-01-18T20:56:28.759Z"},"klopps":0}]}`

##GET /api/v1/klopps/costumer_requests

Returns all klopp requests for a given business

`curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_requests`

##GET /api/v1/rewards/costumer_requests

Returns all rewards requests for a given business

`curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/rewards/costumer_requests`

##POST /api/v1/klopps/costumer_request

Request klopps to a business

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_request`

#Businesses API

##GET /api/v1/klopps/costumer_requests

Gets the pending requests of the user business

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_requests`

**Response example:** `{"costumer_requests":[{"id":2,"user_id":1,"business_id":1,"state":"pending","created_at":"2017-01-22T19:18:06.813Z","updated_at":"2017-01-22T19:18:06.813Z"}]}`

##GET /api/v1/klopps/costumer_requests

Gets the pending requests of the user business

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_requests`

**Response example:** `{"costumer_requests":[{"id":2,"user_id":1,"business_id":1,"state":"pending","created_at":"2017-01-22T19:18:06.813Z","updated_at":"2017-01-22T19:18:06.813Z"}]}`

##POST /api/v1/rewards/redeem

Responds to a klopp request, giving klopps to the user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "rewards_request_id":3 }' http://localhost:3000/api/v1/rewards/redeem`

##POST /api/v1/klopps/reject_request

Rejects a klopp request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "klopp_request_id":1}' http://localhost:3000/api/v1/klopps/reject_request`

##POST /api/v1/rewards/reject_request

Rejects a reward request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "reward_request_id":1}' http://localhost:3000/api/v1/rewards/reject_request`