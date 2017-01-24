##Get /api/v1/users/get_businesses

Returns all available businesses and how much klopps the current users has available for each one.

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"example@klopp.co"}' http://klopp.co/api/v1/users/get_businesses`

**Response example:** `{"businesses":[{"business":{"id":2,"name":"Welchez cafe","description":"Es un cafe","image":{"url":"/uploads/business/image/2/welchez.jpg"},"created_at":"2017-01-21T22:37:21.432Z","updated_at":"2017-01-21T22:37:21.432Z"},"klopps":250},{"business":{"id":3,"name":"Los Pollos Hermanos","description":"Where something good is always cooking","image":{"url":"/uploads/business/image/3/pollos_hermanos_logo.jpg"},"created_at":"2017-01-24T19:45:18.081Z","updated_at":"2017-01-24T19:45:18.081Z"},"klopps":0}]}`

##Get /api/v1/users/get_rewards

Returns all rewards for a given business.

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pQbsfbr5ntsQbwE5Z67c", "user_email":"example@klopp.co", "business_id": 1}' http://klopp.co/api/v1/users/get_rewards`

**Response example:** `{"rewards":[{"id":1,"name":"Panini","business_id":2,"klopps":250,"image":{"url":"/uploads/reward/image/1/panini.jpg"},"is_active":false,"created_at":"2017-01-21T22:38:23.845Z","updated_at":"2017-01-21T22:38:41.589Z"},{"id":2,"name":"Flan de cafe","business_id":2,"klopps":120,"image":{"url":"/uploads/reward/image/2/flan.jpg"},"is_active":true,"created_at":"2017-01-21T22:39:20.709Z","updated_at":"2017-01-21T22:39:48.475Z"}]}`

##POST /api/v1/klopps/costumer_request

Request klopps to a business

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "business_id":1}' http://klopp.co/api/v1/klopps/costumer_request`

##POST /api/v1/rewards/costumer_request

Request a reward to a business

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "reward_id": 1}' http://klopp.co/api/v1/rewards/costumer_request`