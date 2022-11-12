This route is for getting all the wallets you are assigned to.
## Route
> **GET** `https://api.stelo.finance/user/assigned_wallets`
## Security
This route utilizes [user session security](#).
## Responses
### 200
```json
[
  {
    "id": 0,
    "address": "",
    "user_id": 0
  }
]
```
* id: ID of the wallet
  * int
* address: the wallet's address
  * string
* user_id: The wallet owner's user_id
  * int