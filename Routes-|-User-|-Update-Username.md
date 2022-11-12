This route is for updating your username
## Route
> **PUT** `https://api.stelo.finance/user/username`
## Security
This route utilizes [user session security](#).
## Body
```json
{
  "username": ""
}
```
* username
  * string
  * required
  * minimum 2 characters
  * maximum 32 characters
  * Must be alphanum
## Responses
### 200
* Username updated
### 400
* [G000](#): Invalid JSON Body
* [U000](#): Username Taken