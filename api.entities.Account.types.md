[@polymeshassociation/polymesh-sdk](../wiki/README) / api/entities/Account/types

# api/entities/Account/types

## Enumerations

### AccountIdentityRelation

Defined in: [api/entities/Account/types.ts:45](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L45)

Represents the how an Account is associated to an Identity

#### Enumeration Members

##### MultiSigSigner

> **MultiSigSigner**: `"MultiSigSigner"`

Defined in: [api/entities/Account/types.ts:61](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L61)

The Account is one of many signers for a MultiSig

##### Primary

> **Primary**: `"Primary"`

Defined in: [api/entities/Account/types.ts:53](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L53)

The Account is the Identity's primary key (i.e. it has full permission)

##### Secondary

> **Secondary**: `"Secondary"`

Defined in: [api/entities/Account/types.ts:57](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L57)

The Account is a Secondary account. There are associated permissions that may limit what transactions it may authorize for the Identity

##### Unassigned

> **Unassigned**: `"Unassigned"`

Defined in: [api/entities/Account/types.ts:49](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L49)

The Account is not associated to any Identity

***

### AccountKeyType

Defined in: [api/entities/Account/types.ts:27](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L27)

Distinguishes MultiSig and Smart Contract accounts

#### Enumeration Members

##### MultiSig

> **MultiSig**: `"MultiSig"`

Defined in: [api/entities/Account/types.ts:35](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L35)

Account is a MultiSig. (i.e. multiple signatures are required to authorize transactions)

##### Normal

> **Normal**: `""`

Defined in: [api/entities/Account/types.ts:31](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L31)

Account is a standard type (e.g. corresponds to the public key of a sr25519 pair)

##### SmartContract

> **SmartContract**: `"SmartContract"`

Defined in: [api/entities/Account/types.ts:39](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L39)

Account represents a smart contract

## Interfaces

### AccountTypeInfo

Defined in: [api/entities/Account/types.ts:67](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L67)

The type of account, and its relation to an Identity

#### Properties

##### keyType

> **keyType**: [`AccountKeyType`](../wiki/#accountkeytype)

Defined in: [api/entities/Account/types.ts:71](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L71)

The type of Account

##### relation

> **relation**: [`AccountIdentityRelation`](../wiki/#accountidentityrelation)

Defined in: [api/entities/Account/types.ts:75](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L75)

How or if the account is associated to an Identity

***

### ActiveEraInfo

Defined in: [api/entities/Account/types.ts:133](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L133)

#### Properties

##### index

> **index**: `BigNumber`

Defined in: [api/entities/Account/types.ts:143](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L143)

The era number

###### Note

an era is roughly 1 day on most chains (dev chains may have shorter eras)

##### start

> **start**: `BigNumber`

Defined in: [api/entities/Account/types.ts:137](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L137)

The block number in which this era became active

***

### Balance

Defined in: [api/entities/Account/types.ts:7](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L7)

#### Extended by

- [`PortfolioBalance`](../wiki/api.entities.Portfolio.types#portfoliobalance)

#### Properties

##### free

> **free**: `BigNumber`

Defined in: [api/entities/Account/types.ts:11](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L11)

balance available for transferring and paying fees

##### locked

> **locked**: `BigNumber`

Defined in: [api/entities/Account/types.ts:15](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L15)

unavailable balance, either bonded for staking or locked for some other purpose

##### total

> **total**: `BigNumber`

Defined in: [api/entities/Account/types.ts:19](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L19)

free + locked

***

### HistoricPolyxTransaction

Defined in: [api/entities/Account/types.ts:78](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L78)

#### Extends

- [`EventIdentifier`](../wiki/api.client.types#eventidentifier)

#### Properties

##### amount

> **amount**: `BigNumber`

Defined in: [api/entities/Account/types.ts:100](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L100)

##### blockDate

> **blockDate**: `Date`

Defined in: [api/client/types.ts:183](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/client/types.ts#L183)

###### Inherited from

[`EventIdentifier`](../wiki/api.client.types#eventidentifier).[`blockDate`](../wiki/api.client.types#blockdate)

##### blockHash

> **blockHash**: `string`

Defined in: [api/client/types.ts:182](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/client/types.ts#L182)

###### Inherited from

[`EventIdentifier`](../wiki/api.client.types#eventidentifier).[`blockHash`](../wiki/api.client.types#blockhash)

##### blockNumber

> **blockNumber**: `BigNumber`

Defined in: [api/client/types.ts:181](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/client/types.ts#L181)

###### Inherited from

[`EventIdentifier`](../wiki/api.client.types#eventidentifier).[`blockNumber`](../wiki/api.client.types#blocknumber)

##### callId

> **callId**: [`CallIdEnum`](../wiki/types#callidenum) \| `undefined`

Defined in: [api/entities/Account/types.ts:108](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L108)

##### eventId

> **eventId**: [`EventIdEnum`](../wiki/types#eventidenum)

Defined in: [api/entities/Account/types.ts:110](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L110)

##### eventIndex

> **eventIndex**: `BigNumber`

Defined in: [api/client/types.ts:184](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/client/types.ts#L184)

###### Inherited from

[`EventIdentifier`](../wiki/api.client.types#eventidentifier).[`eventIndex`](../wiki/api.client.types#eventindex)

##### extrinsicIdx

> **extrinsicIdx**: `BigNumber` \| `undefined`

Defined in: [api/entities/Account/types.ts:106](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L106)

##### fromAccount

> **fromAccount**: [`Account`](../wiki/api.entities.Account#account) \| `undefined`

Defined in: [api/entities/Account/types.ts:88](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L88)

Account from which the POLYX transaction has been initiated/deducted in case of a transfer.

###### Note

this can be null in cases where some balance are endowed/transferred from treasury

##### fromIdentity

> **fromIdentity**: [`Identity`](../wiki/api.entities.Identity#identity) \| `undefined`

Defined in: [api/entities/Account/types.ts:83](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L83)

Identity from which the POLYX transaction has been initiated/deducted in case of a transfer.

###### Note

this can be null in cases where some balance are endowed/transferred from treasury

##### memo

> **memo**: `string` \| `undefined`

Defined in: [api/entities/Account/types.ts:105](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L105)

identifier string to help differentiate transfers

##### moduleId

> **moduleId**: [`ModuleIdEnum`](../wiki/types#moduleidenum)

Defined in: [api/entities/Account/types.ts:109](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L109)

##### toAccount

> **toAccount**: [`Account`](../wiki/api.entities.Account#account) \| `undefined`

Defined in: [api/entities/Account/types.ts:98](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L98)

Account in which the POLYX amount was deposited.

###### Note

this can be null in case when account balance was burned

##### toIdentity

> **toIdentity**: [`Identity`](../wiki/api.entities.Identity#identity) \| `undefined`

Defined in: [api/entities/Account/types.ts:93](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L93)

Identity in which the POLYX amount was deposited.

###### Note

this can be null in case when account balance was burned

##### type

> **type**: [`BalanceTypeEnum`](../wiki/types#balancetypeenum)

Defined in: [api/entities/Account/types.ts:101](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L101)

***

### StakingCommission

Defined in: [api/entities/Account/types.ts:167](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L167)

#### Properties

##### account

> **account**: [`Account`](../wiki/api.entities.Account#account)

Defined in: [api/entities/Account/types.ts:171](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L171)

The account of the validator

##### blocked

> **blocked**: `boolean`

Defined in: [api/entities/Account/types.ts:181](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L181)

`true` if the validator has been blocked

##### commission

> **commission**: `BigNumber`

Defined in: [api/entities/Account/types.ts:176](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L176)

The commission as a percentage (0-100)

***

### StakingLedger

Defined in: [api/entities/Account/types.ts:151](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L151)

#### Properties

##### active

> **active**: `BigNumber`

Defined in: [api/entities/Account/types.ts:154](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L154)

##### claimedRewards

> **claimedRewards**: `BigNumber`[]

Defined in: [api/entities/Account/types.ts:156](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L156)

##### stash

> **stash**: [`Account`](../wiki/api.entities.Account#account)

Defined in: [api/entities/Account/types.ts:152](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L152)

##### total

> **total**: `BigNumber`

Defined in: [api/entities/Account/types.ts:153](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L153)

##### unlocking

> **unlocking**: [`StakingUnlockingEntry`](../wiki/#stakingunlockingentry)[]

Defined in: [api/entities/Account/types.ts:155](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L155)

***

### StakingNomination

Defined in: [api/entities/Account/types.ts:113](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L113)

#### Properties

##### submittedInEra

> **submittedInEra**: `BigNumber`

Defined in: [api/entities/Account/types.ts:123](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L123)

The era in which the nomination was submitted

###### Note

nominations only effect future eras (1 era is approximately 1 day)

##### suppressed

> **suppressed**: `boolean`

Defined in: [api/entities/Account/types.ts:130](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L130)

Nominations maybe suppressed if they fail to meet the minimum bond or validators are over subscribed

###### Note

nominations are rarely suppressed on Polymesh

##### targets

> **targets**: [`Account`](../wiki/api.entities.Account#account)[]

Defined in: [api/entities/Account/types.ts:117](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L117)

The nominated validators

***

### StakingPayee

Defined in: [api/entities/Account/types.ts:159](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L159)

#### Properties

##### account

> **account**: [`Account`](../wiki/api.entities.Account#account)

Defined in: [api/entities/Account/types.ts:160](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L160)

##### autoStaked

> **autoStaked**: `boolean`

Defined in: [api/entities/Account/types.ts:164](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L164)

If true then rewards will be auto staked

***

### StakingUnlockingEntry

Defined in: [api/entities/Account/types.ts:146](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L146)

#### Properties

##### era

> **era**: `BigNumber`

Defined in: [api/entities/Account/types.ts:148](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L148)

##### value

> **value**: `BigNumber`

Defined in: [api/entities/Account/types.ts:147](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L147)

## Type Aliases

### AccountBalance

> **AccountBalance** = [`Balance`](../wiki/#balance)

Defined in: [api/entities/Account/types.ts:22](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Account/types.ts#L22)
