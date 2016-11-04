Delete a comment on an object.

**Endpoint**

`DELETE https://api.tapglue.com/0.4/posts/:PostID/comments/:CommentID`

**Example**

```bash
curl https://api.tapglue.com/0.4/posts/:PostID/comments/:CommentID \
    -X DELETE \
    -u APP_TOKEN:SESSION_TOKEN \
    -H "User-Agent: Tapglue Test UA" \
    -H 'Accept: application/json'
```