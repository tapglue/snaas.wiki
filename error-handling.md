When an error occurs, our API will return an appropriate HTTP status code and an error message description.

In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that resulted from the provided information (e.g. a required parameter was missing, etc.), and codes in the 5xx range indicate an error with our servers.

## Client Errors

|Code|Category|Description|
|----|--------|-----------|
|`401`|Unauthorized|The supplied credentials, if any, are not sufficient to access the resource.|
|`403`|Forbidden|You don't have access to whatever it is you're asking for.|
|`404`|Not Found|The requested resource was not found on the server.|
|`405`|Method Not Allowed|The method (i.e. POST is not allowed for the resource.|
|`406`|Not Accessible|We found what you're looking for, but it can't be represented in the format you requested.|
|`409`|Conflict|You cannot create or update a resource because another resource already exists or conflicts with one you are submitting.|
|`415`|Unsupported Media Type|You did not specify the request Content-Type header to have a value of `application/json`.|
|`422`|Unprocessable Entity|The request looks alright, but one or more of the parameters looks a little screwy. It is possible that you sent data in the wrong format (e.g. an array where we expected a string).|
|`429`|Too Many Requests|Your application is sending too many simultaneous requests. It might be a good idea to check your [Rate Limits](rate-limits)|

## Server Errors

|Code|Category|Description|
|----|--------|-----------|
|`500`|Server Error|We couldn't return the representation due to an internal server error.|
|`503`|Service Unavailable|We are temporarily unable to return the representation. Please wait for a bit and try again.|
|`504`|Gateway Timeout|This means the request is taking too long. It doesn't necessarily mean that we didn't receive your request and aren't chugging away on the changes you made though, so you may want to check before retrying.|

## Custom Error Codes

In order to facilitate the integration, the API will reply with a custom error body. Bellow you can see an example of it:

```json
{
  "errors":[
    {
      "code":1502,
      "message":"error while reading the application user"
    }
  ]
}
```

The error message is not meant to be consumed by the end-user of the application, it's purpose is to help the developer understand what happened with the request. As such, in case of an error, we recommend **NOT** displaying the message from the API to your users.

If you'd like to display meaningful errors, below you can see a list of the errors that we currently have in our API. This list might update over time as we improve our code and as such you should check it from time to time.

Errors are divided into sections to which they belong to as well as request errors and server errors. Request errors will be between x000 and x499 while server errors (known as internal errors) are between x500 and x999. For example: 1003 is a request error as the e-mail address is not valid while 1503 is an internal error as the user session could not be internally read by our systems.

### User login error handling

As login end-points are an attack vector targeted by malicious users, our API will intentionally not respond with a clear error message whenever a login is attempted.


### Existing error codes

Bellow you can find the error codes that are present in our system as of 27.11.2015

#### User Errors

|Code|Message|Description|
|----|-------|-----------|
|`1001`|application user not found|The user was not found in our system|
|`1002`|email address already in use|The specified e-mail address is currently in use by another user|
|`1003`|user email is not valid|The specified e-mail address is not valid|
|`1004`|user first name must be between 2 and 40 characters|User first_name field length validation failed because the field is either too short or too long|
|`1005`|user id is not valid|The ID of the user is not in a format recognized by our system|
|`1006`|user last name must be between 2 and 40 characters|User last_name field length validation failed because the field is either too short or too long|
|`1007`|user email and username are both empty|This error occurs when both email and user_name fields of our e-mail are empty.|
|`1008`|username already in use|This error occurs when the user_name field of the user is empty|
|`1009`|type at least 3 characters to search|In order to search for a user in our system you have to send at least 3 characters|
|`1012`|user username must be between 2 and 40 characters|User user_name field length validation failed because the field is either too short or too long|

#### Internal User Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Connection Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Internal Connection Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Event Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Internal Event Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Authentication Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||

#### Server Errors

|Code|Message|Description|
|----|-------|-----------|
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||
|``|||