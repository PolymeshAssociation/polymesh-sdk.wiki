# Interface: HistoricAssetTransaction

[api/entities/Asset/types](../wiki/api.entities.Asset.types).HistoricAssetTransaction

## Hierarchy

- [`EventIdentifier`](../wiki/types.EventIdentifier)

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

[api/entities/Asset/types.ts:108](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L108)

___

### asset

• **asset**: [`FungibleAsset`](../wiki/api.entities.Asset.Fungible.FungibleAsset)

#### Defined in

[api/entities/Asset/types.ts:90](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L90)

___

### blockDate

• **blockDate**: `Date`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockDate](../wiki/types.EventIdentifier#blockdate)

#### Defined in

[types/index.ts:761](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L761)

___

### blockHash

• **blockHash**: `string`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockHash](../wiki/types.EventIdentifier#blockhash)

#### Defined in

[types/index.ts:760](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L760)

___

### blockNumber

• **blockNumber**: `BigNumber`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[blockNumber](../wiki/types.EventIdentifier#blocknumber)

#### Defined in

[types/index.ts:759](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L759)

___

### event

• **event**: [`EventIdEnum`](../wiki/types.EventIdEnum)

Event identifying the type of transaction

#### Defined in

[api/entities/Asset/types.ts:103](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L103)

___

### eventIndex

• **eventIndex**: `BigNumber`

#### Inherited from

[EventIdentifier](../wiki/types.EventIdentifier).[eventIndex](../wiki/types.EventIdentifier#eventindex)

#### Defined in

[types/index.ts:762](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L762)

___

### extrinsicIndex

• **extrinsicIndex**: `BigNumber`

Index value of the extrinsic which led to the Asset transaction within the `blockNumber` block

#### Defined in

[api/entities/Asset/types.ts:113](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L113)

___

### from

• **from**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Origin portfolio involved in the transaction. This value will be null when the `event` value is `Issued`

#### Defined in

[api/entities/Asset/types.ts:94](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L94)

___

### fundingRound

• `Optional` **fundingRound**: `string`

Name of the funding round (if provided while issuing the Asset). This value is present only when the value of `event` is `Issued`

#### Defined in

[api/entities/Asset/types.ts:118](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L118)

___

### instructionId

• `Optional` **instructionId**: `BigNumber`

ID of the instruction being executed. This value is present only when the value of `event` is `Transfer`

#### Defined in

[api/entities/Asset/types.ts:122](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L122)

___

### instructionMemo

• `Optional` **instructionMemo**: `string`

Memo provided against the executed instruction. This value is present only when the value of `event` is `Transfer`

#### Defined in

[api/entities/Asset/types.ts:126](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L126)

___

### to

• **to**: ``null`` \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio.NumberedPortfolio) \| [`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio.DefaultPortfolio)

Destination portfolio involved in the transaction . This value will be null when the `event` value is `Redeemed`

#### Defined in

[api/entities/Asset/types.ts:98](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/api/entities/Asset/types.ts#L98)
