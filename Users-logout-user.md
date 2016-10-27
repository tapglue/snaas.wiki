Logging out users will destroy the session token.

**Endpoint**

`DELETE https://api.tapglue.com/0.4/me/logout`

**Example**

```bash
curl https://api.tapglue.com/0.4/me/logout \
		-X DELETE \
    -u [[app:key]]:SESSION_TOKEN \
    -H "User-Agent: Tapglue Test UA" \
    -H 'Accept: application/json'
```