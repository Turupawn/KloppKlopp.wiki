##GET /api/v1/klopps/costumer_requests

Gets the pending requests of the user business. The state param accepts "pending", "completed", "rejected", "*" and defaults to "pending"

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "state":"pending"}' http://klopp.co/api/v1/klopps/costumer_requests`

**Response example:** `{"costumer_requests":[{"costumer_request":{"id":1,"user_id":3,"business_id":3,"state":"pending","created_at":"2017-01-24T20:01:02.345Z","updated_at":"2017-01-24T20:01:02.345Z"},"user":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:48:10.244Z","authentication_token":null,"business_id":3}},{"costumer_request":{"id":2,"user_id":3,"business_id":3,"state":"pending","created_at":"2017-01-24T21:52:14.802Z","updated_at":"2017-01-24T21:52:14.802Z"},"user":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:48:10.244Z","authentication_token":null,"business_id":3}}]}`

##GET /api/v1/rewards/costumer_requests

Gets the pending requests of the user business. The state param accepts "pending", "completed", "rejected", "*" and defaults to "pending"

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "state":"pending"}' http://klopp.co/api/v1/rewards/costumer_requests`

**Response example:** `{"costumer_requests":[{"costumer_request":{"id":1,"user_id":3,"reward_id":3,"state":"pending","created_at":"2017-01-24T22:25:29.974Z","updated_at":"2017-01-24T22:25:29.974Z"},"reward":{"id":3,"name":"Combo personal","business_id":3,"klopps":400,"image":{"url":"/uploads/reward/image/3/personal.jpg"},"is_active":true,"created_at":"2017-01-24T19:46:39.669Z","updated_at":"2017-01-24T19:46:39.669Z"},"user":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:48:10.244Z","authentication_token":null,"business_id":3}},{"costumer_request":{"id":2,"user_id":3,"reward_id":3,"state":"pending","created_at":"2017-01-24T22:25:34.122Z","updated_at":"2017-01-24T22:25:34.122Z"},"reward":{"id":3,"name":"Combo personal","business_id":3,"klopps":400,"image":{"url":"/uploads/reward/image/3/personal.jpg"},"is_active":true,"created_at":"2017-01-24T19:46:39.669Z","updated_at":"2017-01-24T19:46:39.669Z"},"user":{"id":3,"email":"example@klopp.co","created_at":"2017-01-24T19:40:02.608Z","updated_at":"2017-01-24T19:48:10.244Z","authentication_token":null,"business_id":3}}]}`


##GET /api/v1/klopps/log

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"Hbas4sasQ3DxBc8QHve3", "user_email":"example@klopp.co"}' http://klopp.co/api/v1/klopps/log`

**Response example:** `{"log":[{"klopp_log":{"id":1,"user_id":2,"business_id":2,"klopps":666,"invoice_number":"holis1234","created_at":"2017-01-29T21:34:51.797Z","updated_at":"2017-01-29T21:34:51.797Z"},"user":{"id":2,"email":"a@a.com","created_at":"2017-01-29T03:58:00.103Z","updated_at":"2017-01-29T05:43:06.283Z","authentication_token":null,"business_id":null,"username":"Tuco"}}]}`

##GET /api/v1/rewards/log

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"Hbas4sasQ3DxBc8QHve3", "user_email":"example@klopp.co"}' http://klopp.co/api/v1/rewards/log`

**Response example:** `{"log":[{"reward_log":{"id":1,"user_id":2,"reward_id":3,"klopps":400,"created_at":"2017-01-29T21:37:39.287Z","updated_at":"2017-01-29T21:37:39.287Z"},"user":{"id":2,"email":"a@a.com","created_at":"2017-01-29T03:58:00.103Z","updated_at":"2017-01-29T05:43:06.283Z","authentication_token":null,"business_id":null,"username":"Tuco"},"reward":{"id":3,"name":"Combo personal","business_id":2,"klopps":400,"image":{"url":"/uploads/reward/image/3/los_pollos_personal.jpg"},"is_active":true,"created_at":"2017-01-29T03:45:27.416Z","updated_at":"2017-01-29T03:45:27.416Z"}}]}`

##POST /api/v1/klopps/redeem

Responds to a klopp request, giving klopps to the user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "klopp_request_id":3, "klopps":169, "invoice_number":"2y42i3u4i234"}' http://klopp.co/api/v1/klopps/redeem`

##POST /api/v1/rewards/redeem

Responds to a reward request, substracting klopps to the user

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "reward_request_id":3 }' http://klopp.co/api/v1/rewards/redeem`

##POST /api/v1/klopps/reject_request

Rejects a klopp request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "klopp_request_id":1}' http://klopp.co/api/v1/klopps/reject_request`

##POST /api/v1/rewards/reject_request

Rejects a reward request

**Curl call example:** `curl -H "Content-Type: application/json" -X POST -d '{"user_token":"pUbcjDx4q9JL3zQsjeCc", "user_email":"example@klopp.co", "reward_request_id":1}' http://klopp.co/api/v1/rewards/reject_request`