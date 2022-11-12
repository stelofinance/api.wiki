This route is for updating your password
## Route
> **PUT** `https://api.stelo.finance/user/password`
## Security
This route utilizes [user session security](#).
## Body
```json
{
  "password": ""
}
```
* password
  * string
  * required
  * minimum 8 characters
  * maximum 32 characters
## Responses
### 200
* Password updated
### 400
* [G000](#): Invalid JSON Body