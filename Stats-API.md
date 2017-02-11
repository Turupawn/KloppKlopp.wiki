##GET /api/v1/stats/top_rewards

Gets the list of all customers (users) of the current user business and how many klopps the have recieved

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"h3Es_Wa67VJnTqLyxJxZ", "user_email":"example@klopp.co", "state":"pending"}' http://klopp.co/api/v1/stats/top_rewards`

**Response example:** `{"rewards":[{"reward":{"id":4,"name":"Combo familiar","business_id":2,"klopps":1200,"image":{"url":"/uploads/reward/image/4/los_pollos_familiar.jpg"},"is_active":true,"created_at":"2017-01-29T03:45:47.910Z","updated_at":"2017-01-29T04:06:27.416Z"},"count":4},{"reward":{"id":3,"name":"Combo personal","business_id":2,"klopps":400,"image":{"url":"/uploads/reward/image/3/los_pollos_personal.jpg"},"is_active":true,"created_at":"2017-01-29T03:45:27.416Z","updated_at":"2017-01-29T03:45:27.416Z"},"count":10}]}`

##GET /api/v1/stats/top_rewards

Gets the list of all rewards of the current user business and how many times they have been redeemed

**Curl call example:** `curl -H "Content-Type: application/json" -X GET -d '{"user_token":"h3Es_Wa67VJnTqLyxJxZ", "user_email":"example@klopp.co", "state":"pending"}' http://klopp.co/api/v1/stats/top_users`

**Response example:** `{"users":[{"user":{"id":6,"email":"juan@gmail.com","created_at":"2017-02-04T02:35:16.495Z","updated_at":"2017-02-04T03:20:14.213Z","authentication_token":"tsrpV8N2Sx4b9KB_KDWZ","business_id":null,"username":"Juan"},"klopps":300},{"user":{"id":13,"email":"Ruperto@gmail.com","created_at":"2017-02-07T21:36:30.584Z","updated_at":"2017-02-07T21:36:30.584Z","authentication_token":"vTvZWPiF-xHYHx57KWQd","business_id":null,"username":"Ruperto"},"klopps":300},{"user":{"id":4,"email":"ana@gmail.com","created_at":"2017-02-02T00:09:55.493Z","updated_at":"2017-02-06T17:56:42.517Z","authentication_token":"Z55hmUu2sDJadb7RBhWy","business_id":null,"username":"Ana"},"klopps":300}]}`