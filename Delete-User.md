Create a new `DELETE` request to `http://localhost:8888/users/{id}`. 

The user will be deleted if it exists. 

You will receive a JSON response on success or failure. But you can verify using the `GET` `/users` request.

```JSON
{
	"success": true,
	"message": "Successfully deleted user"
}
```

Or on failure

```JSON


{
	"success": false,
	"message": "User with ID:11 does not exist."
}
```