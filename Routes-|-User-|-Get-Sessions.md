This route is for getting all the open [user sessions](#) on your account.
## Route
> **PUT** `https://api.stelo.finance/user/sessions`
## Security
This route utilizes [user session security](#).
## Responses
### 200
```json
[
  {
    "id": 0,
    "used_at": ""
    "user_id": 0,
    "wallet_id": 0
  }
]
```
* id: ID of the user session
  * int
* used_at: the wallet's address
  * string
* user_id: The wallet owner's user_id
  * int