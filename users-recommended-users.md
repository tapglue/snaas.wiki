Retrieve recommended users for a based on a type and period.

**Endpoint**

`GET https://api.tapglue.com/0.4/recommendations/users/:type/:period`

**Example**

```bash
curl https://api.tapglue.com/0.4/recommendations/users/active/week \
    -u [[app:key]]:SESSION_TOKEN \
    -H "User-Agent: Tapglue Test UA" \
    -H 'Accept: application/json'
```

**Response**

```json
{
  "users": [
    {
      "about": "",
      "email": "dalton.reels@seekstoyboy.com",
      "first_name": "Ignatius",
      "follower_count": 0,
      "followed_count": 0,
      "friend_count": 0,
      "id": 50990686438162435,
      "id_string": "50990686438162435",
      "is_follower": false,
      "is_followed": false,
      "is_friend": false,
      "last_name": "Lynn",
      "user_name": "Winifred",
      "created_at": "2016-08-17T12:33:57.527749722Z",
      "updated_at": "2016-08-23T12:54:22.210945843Z"
    },
    {
      "about": "",
      "custom_id": "1",
      "email": "joaquina.sipple@officedomain.com",
      "first_name": "ray",
      "follower_count": 0,
      "followed_count": 0,
      "friend_count": 0,
      "id": 51866027566301187,
      "id_string": "51866027566301187",
      "is_follower": false,
      "is_followed": false,
      "is_friend": false,
      "last_name": "Imani",
      "user_name": "Finn",
      "created_at": "2016-08-23T13:29:41.493060108Z",
      "updated_at": "2016-08-23T13:29:41.493060108Z"
    }
  ],
  "users_count": 2
}
```