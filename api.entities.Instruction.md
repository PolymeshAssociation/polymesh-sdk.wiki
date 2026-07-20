[@polymeshassociation/polymesh-sdk](../wiki/README) / api/entities/Instruction

# api/entities/Instruction

## Classes

### Instruction

Defined in: [api/entities/Instruction/index.ts:112](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L112)

Represents a settlement Instruction to be executed on a certain Venue

#### Extends

- [`Entity`](../wiki/api.entities.Entity#abstract-entity)\<[`UniqueIdentifiers`](../wiki/#uniqueidentifiers), `string`\>

#### Properties

##### id

> **id**: `BigNumber`

Defined in: [api/entities/Instruction/index.ts:126](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L126)

Unique identifier number of the instruction

##### uuid

> **uuid**: `string`

Defined in: [api/entities/Entity.ts:46](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Entity.ts#L46)

###### Inherited from

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`uuid`](../wiki/api.entities.Entity#uuid)

#### Methods

##### affirm()

> **affirm**(`args?`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:910](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L910)

Affirm this instruction (authorize)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args?` | [`AffirmInstructionParams`](../wiki/api.procedures.types#affirminstructionparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

this method is of type [OptionalArgsProcedureMethod](../wiki/api.procedures.types#optionalargsproceduremethod), which means you can call [affirm.checkAuthorization](../wiki/api.procedures.types#checkauthorization-2) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### affirmAsMediator()

> **affirmAsMediator**(`args?`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:931](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L931)

Affirm this instruction as a mediator (authorize)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args?` | [`AffirmAsMediatorParams`](../wiki/api.procedures.types#affirmasmediatorparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

this method is of type [OptionalArgsProcedureMethod](../wiki/api.procedures.types#optionalargsproceduremethod), which means you can call [affirmAsMediator.checkAuthorization](../wiki/api.procedures.types#checkauthorization-2) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### details()

> **details**(): `Promise`\<[`InstructionDetails`](../wiki/api.entities.Instruction.types#instructiondetails)\>

Defined in: [api/entities/Instruction/index.ts:549](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L549)

Retrieve information specific to this Instruction

###### Returns

`Promise`\<[`InstructionDetails`](../wiki/api.entities.Instruction.types#instructiondetails)\>

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - instruction is not yet processed by the middleware (when querying from middleware)
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### executeManually()

> **executeManually**(`args?`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:943](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L943)

Executes an Instruction either of type `SettleManual` or a `Failed` instruction

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args?` | [`ExecuteManualInstructionParams`](../wiki/api.procedures.types#executemanualinstructionparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

this method is of type [OptionalArgsProcedureMethod](../wiki/api.procedures.types#optionalargsproceduremethod), which means you can call [executeManually.checkAuthorization](../wiki/api.procedures.types#checkauthorization-2) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### exists()

> **exists**(): `Promise`\<`boolean`\>

Defined in: [api/entities/Instruction/index.ts:390](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L390)

Determine whether this Instruction exists on chain (or existed and was pruned)

###### Returns

`Promise`\<`boolean`\>

###### Overrides

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`exists`](../wiki/api.entities.Entity#exists)

##### generateOffChainAffirmationReceipt()

> **generateOffChainAffirmationReceipt**(`args`): `Promise`\<[`OffChainAffirmationReceipt`](../wiki/api.procedures.types#offchainaffirmationreceipt)\>

Defined in: [api/entities/Instruction/index.ts:1289](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1289)

Generate an offchain affirmation receipt for a specific leg and UID

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args` | \{ `expiresAt?`: `Date`; `legId`: `BigNumber`; `metadata?`: `string`; `signer?`: `string` \| [`Account`](../wiki/api.entities.Account#account); `signerKeyRingType?`: [`SignerKeyRingType`](../wiki/api.procedures.types#signerkeyringtype); `uid`: `BigNumber`; \} | - |
| `args.expiresAt?` | `Date` | - |
| `args.legId` | `BigNumber` | index of the offchain leg in this instruction |
| `args.metadata?` | `string` | (optional) metadata to be associated with the receipt |
| `args.signer?` | `string` \| [`Account`](../wiki/api.entities.Account#account) | (optional) Signer to be used to generate receipt signature. Defaults to signing Account associated with the SDK |
| `args.signerKeyRingType?` | [`SignerKeyRingType`](../wiki/api.procedures.types#signerkeyringtype) | (optional) keyring type of the signer. Defaults to 'Sr25519' |
| `args.uid` | `BigNumber` | UID of the receipt |

###### Returns

`Promise`\<[`OffChainAffirmationReceipt`](../wiki/api.procedures.types#offchainaffirmationreceipt)\>

##### getAffirmations()

> **getAffirmations**(`paginationOpts?`): `Promise`\<[`ResultSet`](../wiki/api.entities.types#resultset)\<[`InstructionAffirmation`](../wiki/api.entities.Instruction.types#instructionaffirmation)\>\>

Defined in: [api/entities/Instruction/index.ts:585](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L585)

Retrieve every authorization generated by this Instruction (status and authorizing Identity or Account)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `paginationOpts?` | [`PaginationOptions`](../wiki/api.entities.types#paginationoptions) \| [`MiddlewarePaginationOptions`](../wiki/api.entities.types#middlewarepaginationoptions) |

###### Returns

`Promise`\<[`ResultSet`](../wiki/api.entities.types#resultset)\<[`InstructionAffirmation`](../wiki/api.entities.Instruction.types#instructionaffirmation)\>\>

###### Note

supports pagination.

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### getInvolvedPortfolios()

> **getInvolvedPortfolios**(`args`): `Promise`\<([`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio#defaultportfolio) \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio#numberedportfolio))[]\>

Defined in: [api/entities/Instruction/index.ts:1010](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1010)

Retrieve all the involved portfolios in this Instruction where the given identity is a custodian of

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args` | \{ `did`: `string`; \} |
| `args.did` | `string` |

###### Returns

`Promise`\<([`DefaultPortfolio`](../wiki/api.entities.DefaultPortfolio#defaultportfolio) \| [`NumberedPortfolio`](../wiki/api.entities.NumberedPortfolio#numberedportfolio))[]\>

##### getLegs()

> **getLegs**(`paginationOpts?`): `Promise`\<[`ResultSet`](../wiki/api.entities.types#resultset)\<[`Leg`](../wiki/api.entities.Instruction.types#leg)\>\>

Defined in: [api/entities/Instruction/index.ts:789](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L789)

Retrieve all legs of this Instruction

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `paginationOpts?` | [`PaginationOptions`](../wiki/api.entities.types#paginationoptions) \| [`MiddlewarePaginationOptions`](../wiki/api.entities.types#middlewarepaginationoptions) |

###### Returns

`Promise`\<[`ResultSet`](../wiki/api.entities.types#resultset)\<[`Leg`](../wiki/api.entities.Instruction.types#leg)\>\>

###### Note

supports pagination

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - instruction is not yet processed by the middleware (when querying from middleware)
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### getLockedInfo()

> **getLockedInfo**(): `Promise`\<[`InstructionLockedInfo`](../wiki/api.entities.Instruction.types#instructionlockedinfo)\>

Defined in: [api/entities/Instruction/index.ts:302](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L302)

Retrieve whether the Instruction is locked for execution on chain

###### Returns

`Promise`\<[`InstructionLockedInfo`](../wiki/api.entities.Instruction.types#instructionlockedinfo)\>

##### getMediators()

> **getMediators**(): `Promise`\<[`MediatorAffirmation`](../wiki/api.entities.Instruction.types#mediatoraffirmation)[]\>

Defined in: [api/entities/Instruction/index.ts:1062](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1062)

Returns the mediators for the Instruction, along with their affirmation status

###### Returns

`Promise`\<[`MediatorAffirmation`](../wiki/api.entities.Instruction.types#mediatoraffirmation)[]\>

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - instruction is not yet processed by the middleware (when querying from middleware)
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### getOffChainAffirmationForLeg()

> **getOffChainAffirmationForLeg**(`args`): `Promise`\<[`AffirmationStatus`](../wiki/api.entities.Instruction.types#affirmationstatus)\>

Defined in: [api/entities/Instruction/index.ts:1207](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1207)

Returns affirmation status for a specific offchain leg in this Instruction

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `args` | \{ `legId`: `BigNumber`; \} | - |
| `args.legId` | `BigNumber` | index of the leg whose affirmation status is to be fetched |

###### Returns

`Promise`\<[`AffirmationStatus`](../wiki/api.entities.Instruction.types#affirmationstatus)\>

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - legId provided is not an off-chain leg
 - instruction is not yet processed by the middleware (when querying from middleware)
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### getOffChainAffirmations()

> **getOffChainAffirmations**(): `Promise`\<[`OffChainAffirmation`](../wiki/api.entities.Instruction.types#offchainaffirmation)[]\>

Defined in: [api/entities/Instruction/index.ts:1142](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1142)

Returns affirmation statuses for offchain legs in this Instruction

###### Returns

`Promise`\<[`OffChainAffirmation`](../wiki/api.entities.Instruction.types#offchainaffirmation)[]\>

###### Note

uses middleware (if available) to retrieve information, otherwise directly queries from the chain

###### Throws

if
 - instruction does not exists
 - instruction is not yet processed by the middleware (when querying from middleware)
 - instruction is executed/rejected and was pruned from chain (when querying from chain)

##### getPendingAffirmationCount()

> **getPendingAffirmationCount**(): `Promise`\<`BigNumber`\>

Defined in: [api/entities/Instruction/index.ts:260](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L260)

Get the number of affirmations pending before instruction can be executed

###### Returns

`Promise`\<`BigNumber`\>

###### Note

The count is returned as 0 for pruned instructions as well

##### getStatus()

> **getStatus**(): `Promise`\<[`InstructionStatusResult`](../wiki/api.entities.Instruction.types#instructionstatusresult)\>

Defined in: [api/entities/Instruction/index.ts:834](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L834)

Retrieve current status of this Instruction

###### Returns

`Promise`\<[`InstructionStatusResult`](../wiki/api.entities.Instruction.types#instructionstatusresult)\>

###### Note

uses the middlewareV2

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

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`isEqual`](../wiki/api.entities.Entity#isequal)

##### isExecuted()

> **isExecuted**(): `Promise`\<`boolean`\>

Defined in: [api/entities/Instruction/index.ts:229](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L229)

Retrieve whether the Instruction has already been executed and pruned from
  the chain.

###### Returns

`Promise`\<`boolean`\>

##### isPending()

> **isPending**(): `Promise`\<`boolean`\>

Defined in: [api/entities/Instruction/index.ts:281](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L281)

Retrieve whether the Instruction is still pending on chain

###### Returns

`Promise`\<`boolean`\>

##### lockForExecution()

> **lockForExecution**(`opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:960](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L960)

Locks an Instruction of type `SettleAfterLock` for execution. Only a mediator of the instruction can lock the instruction.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

An Instruction can only be locked if
 - it has been affirmed by all parties
 - it is pending or has failed at least one time
 - all mediator affirmations are valid
 - all assets are in allowed venue list
 - all senders have the right amount of assets being transferred
 - all senders and receivers are compliant and have valid CDD claims
 - all assets' statistics are still valid
 - there are no frozen assets

###### Throws

if any of the above conditions are not met

###### Note

this method is of type [NoArgsProcedureMethod](../wiki/api.procedures.types#noargsproceduremethod), which means you can call [lockForExecution.checkAuthorization](../wiki/api.procedures.types#checkauthorization-1) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### onStatusChange()

> **onStatusChange**(`callback`): `Promise`\<[`UnsubCallback`](../wiki/api.entities.types#unsubcallback)\>

Defined in: [api/entities/Instruction/index.ts:356](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L356)

Retrieve current status of the Instruction. This can be subscribed to know if instruction fails

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `callback` | [`SubCallback`](../wiki/api.entities.types#subcallback)\<[`InstructionStatus`](../wiki/api.entities.Instruction.types#instructionstatus)\> |

###### Returns

`Promise`\<[`UnsubCallback`](../wiki/api.entities.types#unsubcallback)\>

###### Note

can be subscribed to, if connected to node using a web socket

###### Note

current status as `Executed` means that the Instruction has been executed/rejected and pruned from
  the chain.

##### reject()

> **reject**(`args?`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:905](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L905)

Reject this instruction

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args?` | [`RejectInstructionParams`](../wiki/api.procedures.types#rejectinstructionparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

reject on `SettleOnAffirmation` will execute the settlement and it will fail immediately.

###### Note

reject on `SettleOnBlock` behaves just like unauthorize

###### Note

reject on `SettleManual` behaves just like unauthorize

###### Note

this method is of type [OptionalArgsProcedureMethod](../wiki/api.procedures.types#optionalargsproceduremethod), which means you can call [reject.checkAuthorization](../wiki/api.procedures.types#checkauthorization-2) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### rejectAsMediator()

> **rejectAsMediator**(`opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:926](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L926)

Reject this instruction as a mediator

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Note

reject on `SettleOnAffirmation` will execute the settlement and it will fail immediately.

###### Note

reject on `SettleOnBlock` behaves just like unauthorize

###### Note

reject on `SettleManual` behaves just like unauthorize

###### Note

this method is of type [NoArgsProcedureMethod](../wiki/api.procedures.types#noargsproceduremethod), which means you can call [rejectAsMediator.checkAuthorization](../wiki/api.procedures.types#checkauthorization-1) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### toHuman()

> **toHuman**(): `string`

Defined in: [api/entities/Instruction/index.ts:1003](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L1003)

Return the Instruction's ID

###### Returns

`string`

###### Overrides

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`toHuman`](../wiki/api.entities.Entity#tohuman)

##### ~~withdraw()~~

> **withdraw**(`args?`, `opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:917](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L917)

Withdraw affirmation from this instruction (unauthorize)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `args?` | [`WithdrawInstructionParams`](../wiki/api.procedures.types#withdrawinstructionparams) |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Deprecated

Withdrawing affirmation is no longer supported in chain v8. If you need to revoke the affirmation, you can do that by using `reject` method.

###### Note

this method is of type [OptionalArgsProcedureMethod](../wiki/api.procedures.types#optionalargsproceduremethod), which means you can call [withdraw.checkAuthorization](../wiki/api.procedures.types#checkauthorization-2) on it to see whether the signing Account and Identity have the required roles and permissions to run it

##### ~~withdrawAsMediator()~~

> **withdrawAsMediator**(`opts?`): `Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

Defined in: [api/entities/Instruction/index.ts:938](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L938)

Withdraw affirmation from this instruction as a mediator (unauthorize)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `opts?` | [`ProcedureOpts`](../wiki/api.procedures.types#procedureopts) |

###### Returns

`Promise`\<[`GenericPolymeshTransaction`](../wiki/api.procedures.types#genericpolymeshtransaction)\<[`Instruction`](../wiki/#instruction), [`Instruction`](../wiki/#instruction)\>\>

###### Deprecated

Withdrawing affirmation is no longer supported in chain v8. If you need to revoke the affirmation, you can do that by using `rejectAsMediator` method.

###### Note

this method is of type [NoArgsProcedureMethod](../wiki/api.procedures.types#noargsproceduremethod), which means you can call [withdrawAsMediator.checkAuthorization](../wiki/api.procedures.types#checkauthorization-1) on it to see whether the signing Account and Identity have the required roles and permissions to run it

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

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`generateUuid`](../wiki/api.entities.Entity#generateuuid)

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

[`Entity`](../wiki/api.entities.Entity#abstract-entity).[`unserialize`](../wiki/api.entities.Entity#unserialize)

## Interfaces

### UniqueIdentifiers

Defined in: [api/entities/Instruction/index.ts:102](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L102)

#### Properties

##### id

> **id**: `BigNumber`

Defined in: [api/entities/Instruction/index.ts:103](https://github.com/PolymeshAssociation/polymesh-sdk/blob/8cfcdd85e51109951da8624e8070476695327c69/src/api/entities/Instruction/index.ts#L103)
