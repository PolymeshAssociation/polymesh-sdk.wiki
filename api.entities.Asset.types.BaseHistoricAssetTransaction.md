# Interface: BaseHistoricAssetTransaction

[api/entities/Asset/types](../wiki/api.entities.Asset.types).BaseHistoricAssetTransaction

## Hierarchy

- [`EventIdentifier`](../wiki/types.EventIdentifier)

  ↳ **`BaseHistoricAssetTransaction`**

  ↳↳ [`HistoricAssetTransaction`](../wiki/api.entities.Asset.types.HistoricAssetTransaction)

  ↳↳ [`HistoricNftTransaction`](../wiki/api.entities.Asset.types.HistoricNftTransaction)

## Table of contents

### Properties

- [blockDate](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blockdate)
- [blockHash](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blockhash)
- [blockNumber](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blocknumber)
- [event](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#event)
- [eventIndex](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#eventindex)
- [extrinsicIndex](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#extrinsicindex)
- [from](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#from)
- [fundingRound](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#fundinground)
- [instructionId](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#instructionid)
- [instructionMemo](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#instructionmemo)
- [to](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#to)

## Properties

### blockDate

• **blockDate**: `Date`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockDate](../wiki/types.EventIdentifier#blockdate)

#### Defined in

[types/index.ts:761](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L761)

___

### blockHash

• **blockHash**: `string`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockHash](../wiki/types.EventIdentifier#blockhash)

#### Defined in

[types/index.ts:760](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L760)

___

### blockNumber

• **blockNumber**: `BigNumber`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockNumber](../wiki/types.EventIdentifier#blocknumber)

#### Defined in

[types/index.ts:759](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L759)

___

### event

• **event**: [`EventIdEnum`](../wiki/types.EventIdEnum)

Event identifying the type of transaction

#### Defined in

[api/entities/Asset/types.ts:111](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L111)

___

### eventIndex

• **eventIndex**: `BigNumber`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[eventIndex](../wiki/types.EventIdentifier#eventindex)

#### Defined in

[types/index.ts:762](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L762)

___

### extrinsicIndex

• **extrinsicIndex**: `BigNumber`

Index value of the extrinsic which led to the Asset transaction within the `blockNumber` block

#### Defined in

[api/entities/Asset/types.ts:116](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L116)

___

### from

• **from**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Origin portfolio involved in the transaction. This value will be null when the `event` value is `Issued`

#### Defined in

[api/entities/Asset/types.ts:102](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L102)

___

### fundingRound

• `Optional` **fundingRound**: `string`

Name of the funding round (if provided while issuing the Asset). This value is present only when the value of `event` is `Issued`

#### Defined in

[api/entities/Asset/types.ts:121](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L121)

___

### instructionId

• `Optional` **instructionId**: `BigNumber`

ID of the instruction being executed. This value is present only when the value of `event` is `Transfer`

#### Defined in

[api/entities/Asset/types.ts:125](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L125)

___

### instructionMemo

• `Optional` **instructionMemo**: `string`

Memo provided against the executed instruction. This value is present only when the value of `event` is `Transfer`

#### Defined in

[api/entities/Asset/types.ts:129](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L129)

___

### to

• **to**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Destination portfolio involved in the transaction . This value will be null when the `event` value is `Redeemed`

#### Defined in

[api/entities/Asset/types.ts:106](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L106)
