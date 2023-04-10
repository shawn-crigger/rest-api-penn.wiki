Create a new POST request to `http://localhost:8888/users/{id}/redeem` and replace the `id` with the ID of the user you want to change the points to.

Setup a `multipart/form-data` body with the parameters

- `points`: the number of points you want to subtract from the current user's point balance.

Setup your `Headers` with the following headers:

- `Content-Type`: `multipart/form-data`
- `Encoding-Type`: `raw`

And you will receive a JSON response with a `success` and `message` like the below example.


```JSON
{
	"success": true,
	"message": "User shawn Successfully 1000 redeemed points"
}
```