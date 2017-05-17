## GET /v1/requests

Return a list of all requests.

### Permissions
* Admins can see all requests.
* Users can only see their own.

### Return codes
* 200
* 401

```
{
  "bag_id": "a5180fb4-c64e-4a85-8a2f-abe25b0a0c79",
  "user": "shannon@bogan.biz",
  "content_type": "fake",
  "upload_link": "gerard.cummerata@okeefehills.info:/vel/path",
  "mirlyn_id": "5f585466-318b-4fd9-a7d3-7e2839588c68",
  "created_at": "1969-12-31 18:00:00 -0600",
  "updated_at": "2017-05-17 18:49:08 -0500"
}
```


