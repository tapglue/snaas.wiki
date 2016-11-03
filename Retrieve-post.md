Retrieve a single post.

**Endpoint**

`GET https://api.tapglue.com/0.4/posts/:PostID`

**Example**

```bash
curl https://api.tapglue.com/0.4/posts/:PostID \
    -u APP_TOKEN:SESSION_TOKEN \
    -H "User-Agent: Tapglue Test UA" \
    -H 'Accept: application/json'
```

**Response**

```json
{
  "attachments": [
    {
      "contents": {
        "en": "http://image.url/image.png"
      },
      "name": "image",
      "type": "url"
    },
    {
      "contents": {
        "en": "I started running, its really great."
      },
      "name": "storyText",
      "type": "text"
    }
  ],
  "counts": {
    "comments": 3,
    "likes": 10
  },
  "created_at": "2015-12-21T16:45:12.77353746Z",
  "id": "16226743413116589",
  "is_liked": false,
  "tags": [
    "running",
    "cardio",
    "fitness"
  ],
  "updated_at": "2015-12-21T16:45:12.773537681Z",
  "user_id": "16226732054941357",
  "visibility": 30
}
```