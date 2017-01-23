##GET /api/v1/klopps/costumer_requests

Gets the pending requests of the user business

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/klopps/costumer_requests`

**Response example:** `{"costumer_requests":[{"id":2,"user_id":1,"business_id":1,"state":"pending","created_at":"2017-01-22T19:18:06.813Z","updated_at":"2017-01-22T19:18:06.813Z"}]}`

##GET /api/v1/rewards/costumer_requests

Gets the pending requests of the user business

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "business_id":1}' http://localhost:3000/api/v1/rewards/costumer_requests`

**Response example:** `{"costumer_requests":[{"id":2,"user_id":1,"business_id":1,"state":"pending","created_at":"2017-01-22T19:18:06.813Z","updated_at":"2017-01-22T19:18:06.813Z"}]}`

##POST /api/v1/klopps/redeem

Responds to a klopp request, giving klopps to the user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "klopp_request_id":3, "klopps":169, "invoice_number":"2y42i3u4i234"}' http://localhost:3000/api/v1/klopps/redeem`

##POST /api/v1/rewards/redeem

Responds to a reward request, substracting klopps to the user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "rewards_request_id":3 }' http://localhost:3000/api/v1/rewards/redeem`

##POST /api/v1/klopps/reject_request

Rejects a klopp request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "klopp_request_id":1}' http://localhost:3000/api/v1/klopps/reject_request`

##POST /api/v1/rewards/reject_request

Rejects a reward request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"a@a.com", "reward_request_id":1}' http://localhost:3000/api/v1/rewards/reject_request`