# Interface: HistoricAssetTransaction

[api/entities/Asset/types](../wiki/api.entities.Asset.types).HistoricAssetTransaction

## Hierarchy

- [`BaseHistoricAssetTransaction`](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction)

  ↳ **`HistoricAssetTransaction`**

## Table of contents

### Properties

- [amount](../wiki/api.entities.Asset.types.HistoricAssetTransaction#amount)
- [asset](../wiki/api.entities.Asset.types.HistoricAssetTransaction#asset)
- [blockDate](../wiki/api.entities.Asset.types.HistoricAssetTransaction#blockdate)
- [blockHash](../wiki/api.entities.Asset.types.HistoricAssetTransaction#blockhash)
- [blockNumber](../wiki/api.entities.Asset.types.HistoricAssetTransaction#blocknumber)
- [event](../wiki/api.entities.Asset.types.HistoricAssetTransaction#event)
- [eventIndex](../wiki/api.entities.Asset.types.HistoricAssetTransaction#eventindex)
- [extrinsicIndex](../wiki/api.entities.Asset.types.HistoricAssetTransaction#extrinsicindex)
- [from](../wiki/api.entities.Asset.types.HistoricAssetTransaction#from)
- [fundingRound](../wiki/api.entities.Asset.types.HistoricAssetTransaction#fundinground)
- [instructionId](../wiki/api.entities.Asset.types.HistoricAssetTransaction#instructionid)
- [instructionMemo](../wiki/api.entities.Asset.types.HistoricAssetTransaction#instructionmemo)
- [to](../wiki/api.entities.Asset.types.HistoricAssetTransaction#to)

## Properties

### amount

• **amount**: `BigNumber`

Amount of the fungible tokens involved in the transaction

#### Defined in

[api/entities/Asset/types.ts:138](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L138)

___

### asset

• **asset**: [`FungibleAsset`](../wiki/api.entities.Asset.Fungible.FungibleAsset)

#### Defined in

[api/entities/Asset/types.ts:133](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L133)

___

### blockDate

• **blockDate**: `Date`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[blockDate](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blockdate)

#### Defined in

[types/index.ts:761](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L761)

___

### blockHash

• **blockHash**: `string`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[blockHash](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blockhash)

#### Defined in

[types/index.ts:760](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L760)

___

### blockNumber

• **blockNumber**: `BigNumber`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[blockNumber](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#blocknumber)

#### Defined in

[types/index.ts:759](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L759)

___

### event

• **event**: [`EventIdEnum`](../wiki/types.EventIdEnum)

Event identifying the type of transaction

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[event](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#event)

#### Defined in

[api/entities/Asset/types.ts:111](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L111)

___

### eventIndex

• **eventIndex**: `BigNumber`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[eventIndex](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#eventindex)

#### Defined in

[types/index.ts:762](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L762)

___

### extrinsicIndex

• **extrinsicIndex**: `BigNumber`

Index value of the extrinsic which led to the Asset transaction within the `blockNumber` block

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[extrinsicIndex](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#extrinsicindex)

#### Defined in

[api/entities/Asset/types.ts:116](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L116)

___

### from

• **from**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Origin portfolio involved in the transaction. This value will be null when the `event` value is `Issued`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[from](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#from)

#### Defined in

[api/entities/Asset/types.ts:102](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L102)

___

### fundingRound

• `Optional` **fundingRound**: `string`

Name of the funding round (if provided while issuing the Asset). This value is present only when the value of `event` is `Issued`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[fundingRound](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#fundinground)

#### Defined in

[api/entities/Asset/types.ts:121](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L121)

___

### instructionId

• `Optional` **instructionId**: `BigNumber`

ID of the instruction being executed. This value is present only when the value of `event` is `Transfer`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[instructionId](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#instructionid)

#### Defined in

[api/entities/Asset/types.ts:125](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L125)

___

### instructionMemo

• `Optional` **instructionMemo**: `string`

Memo provided against the executed instruction. This value is present only when the value of `event` is `Transfer`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[instructionMemo](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#instructionmemo)

#### Defined in

[api/entities/Asset/types.ts:129](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L129)

___

### to

• **to**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Destination portfolio involved in the transaction . This value will be null when the `event` value is `Redeemed`

#### Inherited from

[BaseHistoricAssetTransaction](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction).[to](../wiki/api.entities.Asset.types.BaseHistoricAssetTransaction#to)

#### Defined in

[api/entities/Asset/types.ts:106](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/api/entities/Asset/types.ts#L106)
