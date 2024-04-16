# Class: AssetHolders

[api/entities/Asset/Fungible/AssetHolders](../wiki/api.entities.Asset.Fungible.AssetHolders).AssetHolders

Handles all Asset Holders related functionality

## Hierarchy

- `Namespace`\<[`FungibleAsset`](../wiki/api.entities.Asset.Fungible.FungibleAsset)\>

  ↳ **`AssetHolders`**

## Table of contents

### Methods

- [get](../wiki/api.entities.Asset.Fungible.AssetHolders.AssetHolders#get)

## Methods

### get

▸ **get**(`paginationOpts?`): `Promise`\<[`ResultSet`](../wiki/types.ResultSet)\<[`IdentityBalance`](../wiki/api.entities.Asset.types.IdentityBalance)\>\>

Retrieve all the Asset Holders with their respective balance

#### Parameters

| Name | Type |
| :------ | :------ |
| `paginationOpts?` | [`PaginationOptions`](../wiki/types.PaginationOptions) |

#### Returns

`Promise`\<[`ResultSet`](../wiki/types.ResultSet)\<[`IdentityBalance`](../wiki/api.entities.Asset.types.IdentityBalance)\>\>

**`Note`**

supports pagination

#### Defined in

[api/entities/Asset/Fungible/AssetHolders/index.ts:17](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/api/entities/Asset/Fungible/AssetHolders/index.ts#L17)
