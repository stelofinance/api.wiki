This route is for updating your username
> **PUT** `https://api.stelo.finance/user/username`
### Security
This route requires a [user session](#).
### Body
```json
{
  "username": ""
}
```
Field Name | Type | Description
---|:---:|---
username | `string` | **REQUIRED**. Minimum of 2 characters, maximum of 32, and must be an alphanum. 
### Responses
HTTP Code | Error Code | Description
---|:---:|---
200 | | Your username was updated.
400 | [G000](#) | Invalid JSON Body
400 | [U000](#) | Username Taken