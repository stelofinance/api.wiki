This route is for updating your session's currently active wallet.
## Route
> **PUT** `https://api.stelo.finance/user/session/wallet`
## Security
This route utilizes [user session security](#).
## Body
```json
{
  "wallet_id": 0
}
```
* wallet_id: ID of the wallet you want to switch your session to.
  * int
  * required
## Responses
### 200
* Active wallet updated
### 400
* [G000](#): Invalid JSON Body
### 404
* [U002](#): Wallet Not Found