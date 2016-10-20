For certain entities we provide a set of private fields that you can only set with a [backend token](/docs/authentication#section-backend-token).

**Backend Token Required**

> Writing private fields requires the use of the `BACKEND_TOKEN`.

## User

There are following private fields for the user object.

|Key|Description|Example|
|---|-----------|-------|
|`type`|Type of the user.|`"type": "celebrity"`|
|`verified`|Status is the user is verified.|`"verified": true`|

```json
{
    "private": {
        "type": "celebrity",
        "verified": true
    }
}
```

## Comment

There are following private fields for the comment object.

|Key|Description|Example|
|---|-----------|-------|
|`visible`|Determines if the comment is visible or not.|`"visible": true`|

```json
{
    "private": {
        "visible": true
    }
}
```
