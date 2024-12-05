# Interface: OffChainAffirmationReceipt

[api/procedures/types](../wiki/api.procedures.types).OffChainAffirmationReceipt

## Table of contents

### Properties

- [legId](../wiki/api.procedures.types.OffChainAffirmationReceipt#legid)
- [metadata](../wiki/api.procedures.types.OffChainAffirmationReceipt#metadata)
- [signature](../wiki/api.procedures.types.OffChainAffirmationReceipt#signature)
- [signer](../wiki/api.procedures.types.OffChainAffirmationReceipt#signer)
- [uid](../wiki/api.procedures.types.OffChainAffirmationReceipt#uid)

## Properties

### legId

• **legId**: `BigNumber`

Index of the off chain leg within the instruction to be affirmed

#### Defined in

[api/procedures/types.ts:1032](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1032)

___

### metadata

• `Optional` **metadata**: `string`

(optional) Metadata value that can be used to attach messages to the receipt

#### Defined in

[api/procedures/types.ts:1044](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1044)

___

### signature

• **signature**: [`OffChainSignature`](../wiki/api.procedures.types.OffChainSignature)

Signature confirming the receipt details

#### Defined in

[api/procedures/types.ts:1040](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1040)

___

### signer

• **signer**: `string` \| [`Account`](../wiki/api.entities.Account.Account)

Signer of this receipt

#### Defined in

[api/procedures/types.ts:1036](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1036)

___

### uid

• **uid**: `BigNumber`

Unique receipt number set by the signer for their receipts

#### Defined in

[api/procedures/types.ts:1028](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1028)
