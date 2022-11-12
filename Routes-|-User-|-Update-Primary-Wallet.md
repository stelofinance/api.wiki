This route is for updating your account's primary wallet. This is the wallet you'll log into by default and the wallet that funds will arrive in if sent to your username.
## Route
> **PUT** `https://api.stelo.finance/user/wallet`
## Security
This route utilizes [user session security](#).
## Body
```json
{
  "wallet_id": 0
}
```
* wallet_id
  * int
  * required
## Responses
### 200
* Primary wallet updated
### 400
* [G000](#): Invalid JSON Body
### 404
* [U003](#): User Not Found
* [U002](#): Wallet Not Found