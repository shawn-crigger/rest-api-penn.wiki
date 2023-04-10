Create a new POST request to `http://localhost:8888/users/{id}/earn` replace the `id` with the ID of the user you want to change the points to.

Setup a `multipart/form-data` body with the parameters

- id: id of the user you want to change
- points: number of points you want to add to the current user's point balance.

Setup your `Headers` with the following headers:

- `Content-Type`: `multipart/form-data`
- `Encoding-Type`: `raw`

You will receive a JSON response with a `success` and `message` key

```json
{
	"success": true,
	"message": "User shawn Successfully earned 10 points"
}
```
