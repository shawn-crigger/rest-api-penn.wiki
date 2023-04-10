Create a new POST request to `http://localhost:8888/users`

Setup a `multipart/form-data` body with the parameters

- `name`: User Name of the new user
- `email`: A valid email address of the new user

Setup your `Headers` with the following headers:

- `Content-Type`: `multipart/form-data`
- `Encoding-Type`: `raw`

And you will receive a success or a failure message if an invalid parameter is sent

```json
{
	"success": true,
	"message": "Successfully added new user Mittens The Wonderdog with 0 points."
}
```

on failure, you will receive the following JSON response

```
{
	"success": false,
	"error": "User already exists."
}
```