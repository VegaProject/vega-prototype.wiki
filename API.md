# General
General methods are found in the VegaToken contract these will be phased out in new versions, but for now here they are. 
## General Methods

### Exchange methods
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `DepositAndCreateOrder` | `liquidationId [uint]` | Deposits tokens referenced in `liquidation`, and places order on decentralized exchange, currently only on EtherDelta | |
| `WithdrawEther` | `liquidationId [uint]` | Withdraws Ether from decentralized exchange currently only on EtherDelta | |

----------------

# Tokens Overview
Vega Tokens are at the core of what the Vega software can provide. 
## Tokens Methods

### Balances and transfers
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `balanceOf` | `_owner [address]` | Returns the balance of given address | `uint` |
| `transfer` | `_to [address], _value [uint]` | Transfers Vega Tokens to a valid Ethereum wallet or contract address. | `bool` |
| `approve` | `_spender [address], _value [uint]` | Approves another Ethereum wallet or contract address to use functions of the Vega token on behalf of the owner. | `bool` |
| `allowance` | `_owner [address], _value [uint]` | Returns the allowence of a `_spender` for a given address. | `uint` |
| `transferFrom` | `_from [address], _to [address], _value [uint256]` | Trasfers tokens from another wallet or contract address that has given approval using `approve`.| `bool` |
| `offerRewardFee` | `_owner [address], _value [uint]` | Returns the current reward being charged for offer rewards paid to addresses that have forwarded a vale to the given address | `uint` |

### Vote Forwarding
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `forward` | `_proxy [address], _value [uint]` | Forwards token weight to a proxy address. This function can be used for both forwarding and revoking voting weight. | bool |
| `managed` | `_proxy [address]` | Returns the amount of forwarded tokens under the given addresses control. | `uint` |




### Migration methods
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `migrateToNewContract`| _value [uint] | Migrates tokens to new contract | |


### Reward methods
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `rewardFinder` | `proposalID [uint256]` | Rewards the finder of a proposal (now called an "offer"). | |
| `claimPointReward` | `claim [uint256]` | Calls getPoints from the Club contract, and converts to Vega  Tokens at the currently established reward rate | |

----------------

# Offers Overview
Offers are the proposals created by members of the fund, that determine the course of the fund.

| Offer Type  | Offer Description | Development Status |
| ------------- | ------------- | ------------- |
| project     | An offer to the fund, to fund a project of some kind. | Working |
| liquidation | An offer to liquidate one or more project offers  | Working |
| finders     | A new finders fee proposal | Working |
| reward      | Propose an offer to implement a new reward amount for offers | Working |
| quorum      | Propose a new needed min for a proposal to pass | Working |
| mint        | A new proposal to have a second token offering | Not ready yet |
| credit      | A proposal to raise ETH using debt methods | Not ready yet |
| Distribution | An offer to distribute fund holdings to token holders | Not ready yet |

## Offer Methods

### Project
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `newProject` | `beneficiary [address], etherAmount [uint], liquidateDate [uint], description [string], transactionBytecode [bytes]` | Creates a new project offer. | `offerId` |
| `checkProjectCode` | `offerNumber [uint], beneficiary [address], etherAmount [uint], liquidateDate [uint], transactionBytecode [bytes]` | Returns boolan that determins if a sha3 hash of the offer is true or false. | `bool` |
| `projectVote` | `offerNumber [uint], supportsOffer [bool]` | Returns a `voteID`. This is how a Vega member would vote for an offer. | `voteId` |
| `executeProject` | `offerNumber [uint], transactionBytecode [bytes]` | Executes a project offer. |  |

### Liquidation
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `newLiquidation` | `offerId [uint], etherAmount [uint], tokens [uint], transactionBytecode [bytes]` | Creates a new liquidation offer. | `liquidationId` |
| `checkLiquidationCode` | `liquidationNumber [uint], offerId [uint], etherAmount [uint], tokens [uint], transactionBytecode [bytes]` | Returns boolan that determins if a sha3 hash of the offer is true or false. | `bool` |
| `liquidationVote` | `liquidationNumber [uint], supportsOffer [bool]` | Returns a `voteID`. This is how a Vega member would vote for an offer. | `voteId` |
| `executeLiquidation` | `liquidationNumber [uint], transactionBytecode [bytes]` | Executes a liquidation offer. |  |


### Finders Fee
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `newFinders` | `fee [uint], transactionBytecode [bytes]` | Creates a new finders offer. | `findersId` |
| `checkFindersCode` | `findersNumber [uint], fee [uint], transactionBytecode [bytes]` | Returns boolan that determins if a sha3 hash of the offer is true or false. | `bool` |
| `findersVote` | `findersNumber [uint], supportsOffer [bool]` | Returns a `voteID`. This is how a Vega member would vote for an offer. | `voteId` |
| `executeFinders` | `findersNumber [uint], transactionBytecode [bytes]` | Executes a finders offer. |  |


### Rewards
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `newRewards` | `rewardRate [uint], transactionBytecode [bytes]` | Creates a new rewards offer. | `rewardsId` |
| `checkRewardsCode` | `rewardsNumber [uint], rewardRate [uint], transactionBytecode [bytes]` | Returns boolan that determins if a sha3 hash of the offer is true or false. | `bool` |
| `rewardsVote` | `rewardsNumber [uint], supportsOffer [bool]` | Returns a `voteID`. This is how a Vega member would vote for an offer. | `voteId` |
| `executeRewards` | `rewardsNumber [uint], transactionBytecode [bytes]` | Executes a rewards offer. |  |


### Quorum
| Method | Params | Action | Return |
| ------------- | ------------- | ------------- | ------------- |
| `newQuorum` | `minQuorum [uint], transactionBytecode [bytes]` | Creates a new Quorum offer. | `quorumId` |
| `checkQuorumCode` | `quorumNumber [uint], minQuorum [uint],  transactionBytecode [bytes]` | Returns boolan that determins if a sha3 hash of the offer is true or false.  | `bool` |
| `quorumVote` | ` fquorumNumber [uint], supportsOffer [bool]` | Returns a voteId. | `voteId` |
| `executeQuorum` | ` fquorumNumber [uint], transactionBytecode [bytes]` | Executed a quorum offer. |  |

### Mint methods
TODO

### Credit methods
TODO

### Distribution methods
TODO

----------------
