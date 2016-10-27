Delete a connection between users, in case a user unfollows another for example.

**Endpoint**

`DELETE https://api.tapglue.com/0.4/me/connections/:Type/:UserToID`

**Example**

```bash
curl https://api.tapglue.com/0.4/me/connections/follow/19136842595045509 \
    -X DELETE \
    -u [[app:key]]:SESSION_TOKEN \
    -H "User-Agent: Tapglue Test UA" \
    -H 'Accept: application/json'
```