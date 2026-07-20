[@polymeshassociation/polymesh-sdk](../wiki/README) / api/entities/NumberedPortfolio

# api/entities/NumberedPortfolio

## Classes

### NumberedPortfolio

Defined in: [api/entities/NumberedPortfolio.ts:31](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L31)

Represents a numbered (non-default) Portfolio for an Identity

#### Extends

- [`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio)

#### Properties

##### id

> **id**: `BigNumber`

Defined in: [api/entities/NumberedPortfolio.ts:45](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L45)

Portfolio identifier number

##### owner

> **owner**: [`Identity`](../wiki/api.entities.Identity#identity)

Defined in: [api/entities/Portfolio/index.ts:76](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L76)

Identity of the Portfolio's owner

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`owner`](../wiki/api.entities.Portfolio#owner)

##### uuid

> **uuid**: `string`

Defined in: [api/entities/Entity.ts:46](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Entity.ts#L46)

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`uuid`](../wiki/api.entities.Portfolio#uuid)

#### Methods

##### createdAt()

> **createdAt**(): `Promise`\<[`EventIdentifier`](../wiki/api.client.types#eventidentifier) \| `null`\>

Defined in: [api/entities/NumberedPortfolio.ts:107](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L107)

Retrieve the identifier data (block number, date and event index) of the event that was emitted when this Portfolio was created

###### Returns

`Promise`\<[`EventIdentifier`](../wiki/api.client.types#eventidentifier) \| `null`\>

###### Note

uses the middlewareV2

###### Note

there is a possibility that the data is not ready by the time it is requested. In that case, `null` is returned

##### exists()

> **exists**(): `Promise`\<`boolean`\>

Defined in: [api/entities/NumberedPortfolio.ts:133](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L133)

Return whether this Portfolio exists

###### Returns

`Promise`\<`boolean`\>

###### Overrides

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`exists`](../wiki/api.entities.Portfolio#exists)

##### getAssetBalances()

> **getAssetBalances**(`args?`): `Promise`\<[`PortfolioBalance`](../wiki/api.entities.Portfolio.types#portfoliobalance)[]\>

Defined in: [api/entities/Portfolio/index.ts:138](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L138)

Retrieve the balances of all fungible assets in this Portfolio

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args?` | \{ `assets`: (`string` \| [`FungibleAsset`](../wiki/api.entities.Asset.Fungible#fungibleasset))[]; \} | - |
| `args.assets?` | (`string` \| [`FungibleAsset`](../wiki/api.entities.Asset.Fungible#fungibleasset))[] | array of FungibleAssets (or tickers) for which to fetch balances (optional, all balances are retrieved if not passed) |

###### Returns

`Promise`\<[`PortfolioBalance`](../wiki/api.entities.Portfolio.types#portfoliobalance)[]\>

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`getAssetBalances`](../wiki/api.entities.Portfolio#getassetbalances)

##### getCollections()

> **getCollections**(`args?`): `Promise`\<[`PortfolioCollection`](../wiki/api.entities.Portfolio.types#portfoliocollection)[]\>

Defined in: [api/entities/Portfolio/index.ts:217](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L217)

Retrieve the NFTs held in this portfolio

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args?` | \{ `collections`: (`string` \| [`NftCollection`](../wiki/api.entities.Asset.NonFungible.NftCollection#nftcollection))[]; \} | - |
| `args.collections?` | (`string` \| [`NftCollection`](../wiki/api.entities.Asset.NonFungible.NftCollection#nftcollection))[] | array of NftCollection (or tickers) for which to fetch holdings (optional, all holdings are retrieved if not passed) |

###### Returns

`Promise`\<[`PortfolioCollection`](../wiki/api.entities.Portfolio.types#portfoliocollection)[]\>

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`getCollections`](../wiki/api.entities.Portfolio#getcollections)

##### getCustodian()

> **getCustodian**(): `Promise`\<[`Identity`](../wiki/api.entities.Identity#identity)\>

Defined in: [api/entities/Portfolio/index.ts:328](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L328)

Retrieve the custodian Identity of this Portfolio

###### Returns

`Promise`\<[`Identity`](../wiki/api.entities.Identity#identity)\>

###### Note

if no custodian is set, the owner Identity is returned

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`getCustodian`](../wiki/api.entities.Portfolio#getcustodian)

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [api/entities/NumberedPortfolio.ts:78](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L78)

Return the Portfolio name

###### Returns

`Promise`\<`string`\>

##### getTransactionHistory()

> **getTransactionHistory**(`filters?`): `Promise`\<[`HistoricSettlement`](../wiki/api.entities.Portfolio.types#historicsettlement)[]\>

Defined in: [api/entities/Portfolio/index.ts:370](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L370)

Retrieve a list of transactions where this portfolio was involved. Can be filtered using parameters

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `filters` | \{ `account?`: `string`; `assetId?`: `string`; `ticker?`: `string`; \} | - |
| `filters.account?` | `string` | Account involved in the settlement |
| `filters.assetId?` | `string` | - |
| `filters.ticker?` | `string` | ticker involved in the transaction |

###### Returns

`Promise`\<[`HistoricSettlement`](../wiki/api.entities.Portfolio.types#historicsettlement)[]\>

###### Note

uses the middlewareV2

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`getTransactionHistory`](../wiki/api.entities.Portfolio#gettransactionhistory)

##### isCustodiedBy()

> **isCustodiedBy**(`args?`): `Promise`\<`boolean`\>

Defined in: [api/entities/Portfolio/index.ts:122](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L122)

Return whether an Identity is the Portfolio custodian

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args?` | \{ `identity`: `string` \| [`Identity`](../wiki/api.entities.Identity#identity); \} | - |
| `args.identity?` | `string` \| [`Identity`](../wiki/api.entities.Identity#identity) | optional, defaults to the signing Identity |

###### Returns

`Promise`\<`boolean`\>

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`isCustodiedBy`](../wiki/api.entities.Portfolio#iscustodiedby)

##### isEqual()

> **isEqual**(`entity`): `boolean`

Defined in: [api/entities/Entity.ts:61](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Entity.ts#L61)

Determine whether this Entity is the same as another one

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `entity` | [`Entity`](../wiki/api.entities.Entity#abstract-entity)\<`unknown`, `unknown`\> |

###### Returns

`boolean`

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`isEqual`](../wiki/api.entities.Portfolio#isequal)

##### isOwnedBy()

> **isOwnedBy**(`args?`): `Promise`\<`boolean`\>

Defined in: [api/entities/Portfolio/index.ts:109](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L109)

Return whether an Identity is the Portfolio owner

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args?` | \{ `identity`: `string` \| [`Identity`](../wiki/api.entities.Identity#identity); \} | - |
| `args.identity?` | `string` \| [`Identity`](../wiki/api.entities.Identity#identity) | defaults to the signing Identity |

###### Returns

`Promise`\<`boolean`\>

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`isOwnedBy`](../wiki/api.entities.Portfolio#isownedby)

##### modifyName()

> **modifyName**(`args`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`NumberedPortfolio`](../wiki/#numberedportfolio), [`NumberedPortfolio`](../wiki/#numberedportfolio)\>\>

Defined in: [api/entities/NumberedPortfolio.ts:73](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L73)

Rename portfolio

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args` | [`RenamePortfolioParams`](../wiki/api.procedures.types#renameportfolioparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`NumberedPortfolio`](../wiki/#numberedportfolio), [`NumberedPortfolio`](../wiki/#numberedportfolio)\>\>

###### Note

Only the owner is allowed to rename the Portfolio.

###### Note

this method is of type [ProcedureMethod](../wiki/api.procedures.types#proceduremethod), which means you can call [modifyName.checkAuthorization](../wiki/api.procedures.types#checkauthorization-3) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### moveFunds()

> **moveFunds**(`args`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<`void`, `void`\>\>

Defined in: [api/entities/Portfolio/index.ts:313](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L313)

Moves funds from this Portfolio to another one owned by the same Identity

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args` | [`MoveFundsParams`](../wiki/api.procedures.types#movefundsparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<`void`, `void`\>\>

###### Note

required role:
  - Portfolio Custodian

###### Note

this method is of type [ProcedureMethod](../wiki/api.procedures.types#proceduremethod), which means you can call [moveFunds.checkAuthorization](../wiki/api.procedures.types#checkauthorization-3) on it to see whether the signing Account and Identity have the required roles and permissions to run it

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`moveFunds`](../wiki/api.entities.Portfolio#movefunds)

##### quitCustody()

> **quitCustody**(`opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<`void`, `void`\>\>

Defined in: [api/entities/Portfolio/index.ts:321](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L321)

Returns the custody of the portfolio to the portfolio owner unilaterally

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<`void`, `void`\>\>

###### Note

required role:
  - Portfolio Custodian

###### Note

this method is of type [NoArgsProcedureMethod](../wiki/api.procedures.types#noargsproceduremethod), which means you can call [quitCustody.checkAuthorization](../wiki/api.procedures.types#checkauthorization-1) on it to see whether the signing Account and Identity have the required roles and permissions to run it

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`quitCustody`](../wiki/api.entities.Portfolio#quitcustody)

##### setCustodian()

> **setCustodian**(`args`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`AuthorizationRequest`](../wiki/api.entities.AuthorizationRequest#authorizationrequest), [`AuthorizationRequest`](../wiki/api.entities.AuthorizationRequest#authorizationrequest)\>\>

Defined in: [api/entities/NumberedPortfolio.ts:162](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L162)

Send an invitation to an Identity to assign it as custodian for this Numbered Portfolio

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args` | [`SetCustodianParams`](../wiki/api.procedures.types#setcustodianparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`AuthorizationRequest`](../wiki/api.entities.AuthorizationRequest#authorizationrequest), [`AuthorizationRequest`](../wiki/api.entities.AuthorizationRequest#authorizationrequest)\>\>

###### Note

this will create an [Authorization Request](../wiki/api.entities.types#authorizationrequest) which has to be accepted by the `targetIdentity`.
  An [Account](../wiki/api.entities.Account#account) or [Identity](../wiki/api.entities.Identity#identity) can fetch its pending Authorization Requests by calling [authorizations.getReceived](../wiki/api.entities.common.namespaces.Authorizations#getreceived).
  Also, an Account or Identity can directly fetch the details of an Authorization Request by calling [authorizations.getOne](../wiki/api.entities.common.namespaces.Authorizations#getone)

###### Note

required role:
  - Portfolio Custodian

###### Note

this method is of type [ProcedureMethod](../wiki/api.procedures.types#proceduremethod), which means you can call [setCustodian.checkAuthorization](../wiki/api.procedures.types#checkauthorization-3) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### toHuman()

> **toHuman**(): [`HumanReadable`](../wiki/api.entities.Portfolio#humanreadable)

Defined in: [api/entities/Portfolio/index.ts:445](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Portfolio/index.ts#L445)

Return the Portfolio ID and owner DID

###### Returns

[`HumanReadable`](../wiki/api.entities.Portfolio#humanreadable)

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`toHuman`](../wiki/api.entities.Portfolio#tohuman)

##### generateUuid()

> `static` **generateUuid**\<`Identifiers`\>(`identifiers`): `string`

Defined in: [api/entities/Entity.ts:14](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Entity.ts#L14)

Generate the Entity's UUID from its identifying properties

###### Type Parameters

| Type Parameter |
| ------ |
| `Identifiers` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `identifiers` | `Identifiers` | - |

###### Returns

`string`

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`generateUuid`](../wiki/api.entities.Portfolio#generateuuid)

##### unserialize()

> `static` **unserialize**\<`Identifiers`\>(`serialized`): `Identifiers`

Defined in: [api/entities/Entity.ts:23](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Entity.ts#L23)

Unserialize a UUID into its Unique Identifiers

###### Type Parameters

| Type Parameter |
| ------ |
| `Identifiers` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `serialized` | `string` | UUID to unserialize |

###### Returns

`Identifiers`

###### Inherited from

[`Portfolio`](../wiki/api.entities.Portfolio#abstract-portfolio).[`unserialize`](../wiki/api.entities.Portfolio#unserialize)

## Interfaces

### UniqueIdentifiers

Defined in: [api/entities/NumberedPortfolio.ts:23](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L23)

#### Properties

##### did

> **did**: `string`

Defined in: [api/entities/NumberedPortfolio.ts:24](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L24)

##### id

> **id**: `BigNumber`

Defined in: [api/entities/NumberedPortfolio.ts:25](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/NumberedPortfolio.ts#L25)
