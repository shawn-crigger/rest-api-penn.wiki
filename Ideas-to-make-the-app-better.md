## Just some ways that would have made the API better.

 - Adding a Transactions table to keep track of `user_id`, `points`, 'type of transaction` and `datetime` 
 - Using a better DB class than the quick one I wrote to get started since I thought it would be better to use pure MYSQL PDO for the test.
 - Mocking the DB in PHPUnit instead of running the tests in order the way I did.
 - Adding CORS support and a JSON Output middleware so all output would be `JSON_ENCODED` and sent with the proper headers without having to repeat that code every time I outputted a response.
 - Adding an API KEY or JWT Token auth system middleware for security but that was not mentioned in the requirements.



