## Offers
Offers are the proposals created by members of the fund, that determine the course of the fund.

| Offer Type  | Offer Description | Development Status |
| ------------- | ------------- | ------------- |
| project     | An offer to the fund, to fund a project of some kind. | Working |
| liquidation | An offer to liquidate one or more project offers  | Working |
| reward      | Propose an offer to implement a new reward amount for offers | Working |
| finders     | A new finders fee proposal | Working |
| mint        | A new proposal to have a second token offering | Not ready yet |
| credit      | A proposal to raise ETH using debt methods | Not ready yet |

## Tokens
### Balances and transfers
| Commands | Params | Action |
| ------------- | ------------- | ------------- |
| `balanceOf` | `(_owner [address])` | Returns the balance of given address |
| `transfer` | `(_to [address], _value [uint256])` | Transfers Vega Tokens to a valid Ethereum wallet or contract address. |
| `approve` | `(_spender [address], _value [uint256])` | Approves another Ethereum wallet or contract address to use functions of the Vega token on behalf of the owner. |
| `allowance` | `(_owner [address], _value [uint256])` | Returns the allowence of a `_spender` for a given address |
| `transferFrom` | `(_from [address], _to [address], _value [uint256])` | Trasfers tokens from another wallet or contract address that has given approval using `approve`|

### Migration methods
