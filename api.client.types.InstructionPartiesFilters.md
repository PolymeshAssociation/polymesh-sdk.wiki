# Interface: InstructionPartiesFilters

[api/client/types](../wiki/api.client.types).InstructionPartiesFilters

Filters for instructions

## Table of contents

### Properties

- [asset](../wiki/api.client.types.InstructionPartiesFilters#asset)
- [identity](../wiki/api.client.types.InstructionPartiesFilters#identity)
- [mediator](../wiki/api.client.types.InstructionPartiesFilters#mediator)
- [party](../wiki/api.client.types.InstructionPartiesFilters#party)
- [receiver](../wiki/api.client.types.InstructionPartiesFilters#receiver)
- [sender](../wiki/api.client.types.InstructionPartiesFilters#sender)
- [size](../wiki/api.client.types.InstructionPartiesFilters#size)
- [start](../wiki/api.client.types.InstructionPartiesFilters#start)
- [status](../wiki/api.client.types.InstructionPartiesFilters#status)

## Properties

### asset

• `Optional` **asset**: `string` \| [`Asset`](../wiki/api.entities.Asset.types#asset)

The asset ID to filter by

#### Defined in

[api/client/types.ts:228](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L228)

___

### identity

• `Optional` **identity**: `string` \| [`Identity`](../wiki/api.entities.Identity.Identity)

The DID of the identity to filter by

#### Defined in

[api/client/types.ts:224](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L224)

___

### mediator

• `Optional` **mediator**: `string` \| [`Identity`](../wiki/api.entities.Identity.Identity)

The mediator did to filter by

#### Defined in

[api/client/types.ts:244](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L244)

___

### party

• `Optional` **party**: `string` \| [`Identity`](../wiki/api.entities.Identity.Identity)

The party did to filter by

#### Defined in

[api/client/types.ts:248](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L248)

___

### receiver

• `Optional` **receiver**: `string` \| [`Identity`](../wiki/api.entities.Identity.Identity)

The receiver did to filter by

#### Defined in

[api/client/types.ts:240](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L240)

___

### sender

• `Optional` **sender**: `string` \| [`Identity`](../wiki/api.entities.Identity.Identity)

The sender did to filter by

#### Defined in

[api/client/types.ts:236](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L236)

___

### size

• `Optional` **size**: `BigNumber`

The number of results to return

#### Defined in

[api/client/types.ts:252](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L252)

___

### start

• `Optional` **start**: `BigNumber`

The number of results to skip

#### Defined in

[api/client/types.ts:256](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L256)

___

### status

• `Optional` **status**: [`InstructionStatusEnum`](../wiki/api.client.types.InstructionStatusEnum)

The status to filter by

#### Defined in

[api/client/types.ts:232](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/client/types.ts#L232)
