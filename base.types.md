# Module: base/types

## Table of contents

### Interfaces

- [TransactionPayload](../wiki/base.types.TransactionPayload)

### Type Aliases

- [PolymeshError](../wiki/base.types#polymesherror)
- [PolymeshTransaction](../wiki/base.types#polymeshtransaction)
- [PolymeshTransactionBatch](../wiki/base.types#polymeshtransactionbatch)

## Type Aliases

### PolymeshError

Ƭ **PolymeshError**: [`PolymeshError`](../wiki/base.PolymeshError.PolymeshError)

#### Defined in

[base/types.ts:48](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/base/types.ts#L48)

___

### PolymeshTransaction

Ƭ **PolymeshTransaction**\<`ReturnValue`, `TransformedReturnValue`, `Args`\>: [`PolymeshTransaction`](../wiki/base.PolymeshTransaction.PolymeshTransaction)\<`ReturnValue`, `TransformedReturnValue`, `Args`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `ReturnValue` | `unknown` |
| `TransformedReturnValue` | `ReturnValue` |
| `Args` | extends `unknown`[] \| [] = `unknown`[] |

#### Defined in

[base/types.ts:38](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/base/types.ts#L38)

___

### PolymeshTransactionBatch

Ƭ **PolymeshTransactionBatch**\<`ReturnValue`, `TransformedReturnValue`, `Args`\>: [`PolymeshTransactionBatch`](../wiki/base.PolymeshTransactionBatch.PolymeshTransactionBatch)\<`ReturnValue`, `TransformedReturnValue`, `Args`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `ReturnValue` | `unknown` |
| `TransformedReturnValue` | `ReturnValue` |
| `Args` | extends `unknown`[][] = `unknown`[][] |

#### Defined in

[base/types.ts:43](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/base/types.ts#L43)
