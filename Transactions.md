## Digit Asset Transfer

| Attr | Type | Required | memo | DefaultValue | Reference |
| --- | :---: | :---: | :---: | --- | --- |
| TxType | number | Y | Transaction Type | - | 'T' |
| AccountNonce | u64 | Y | nonce of the account | - | - |
| TokenId | u64 | Y | Token Id | - | - |
| Recipient | common.Address | Y | receiver | - | - |
| Amount | u64| Y | transfered amount | - | - |
| Payload | []Byte| N | additional Info for this transaction | - | - |

## Contract Process

| Attr | Type | Required | memo | DefaultValue | Reference |
| --- | :---: | :---: | :---: | --- | --- |
| TxType | number | Y | Transaction Type | - | 'C' |
| AccountNonce | u64 | Y | nonce of the account | - | - |
| TokenId | u64 | Y | Token Id | - | - |
| Amount | u64| Y | transfered amount | - | - |
| ContractId | u64| Y | which contract | - | - |
| ContractInst | u64| Y | instance contract | - | - |
| Payload | []Byte| N | additional Info for this transaction | - | - |

1. Each ContractId has a balance account, all ContractInsts share same AccountNonce
2. Calling Process with tokenId/Amount means transfer token to the balance account of ContractId
3. Calling with no ContractInst means creating new ContractId, it could be rejected when ContractId exists. Payload is the contract's code
4. Calling with a non-existant ContractInst will create a new ContractInst automatically.

## SubToken Process


| Attr | Type | Required | memo | DefaultValue | Reference |
| --- | :---: | :---: | :---: | --- | --- |
| TxType | number | Y | Transaction Type | - | 'D' |
| AccountNonce | u64 | Y | nonce of the account | - | - |
| TokenId | u64 | Y | Token Id | - | - |
| Recipient | common.Address | Y | receiver | - | - |
| Amount | u64| Y | transfered amount | - | - |
| Payload | []Byte| N | additional Info for this transaction | - | - |
1. When TxType is 'D', this transaction represents a SubToken process
2. When Recipient is nil, Payload is the verication routine of block, transaction will be rejected when TokenId exists
3. When Creating, Payload represents

### block verication and token distribution
SubToken maybe used as anchor of any side chains in only 3 steps
1. When creating Sub-token, register an verification routine
2. Side chain generates and broadcasts specified block into network
3. Verification routine will process the block and make token distribution

** note **

  1. Verification routine will "CREATE" and "AWARD" sub-token  to those block's coinBase
  2. Well-formed block is formatted as [Block Format](https://)
  3. Verification will do sub-token transfer according to the block's request
  4. Verification routine is automatically called on well-formed data block arrival.
