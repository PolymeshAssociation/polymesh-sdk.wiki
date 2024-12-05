# Interface: ModifyMultiSigParams

[api/procedures/types](../wiki/api.procedures.types).ModifyMultiSigParams

## Table of contents

### Properties

- [multiSig](../wiki/api.procedures.types.ModifyMultiSigParams#multisig)
- [requiredSignatures](../wiki/api.procedures.types.ModifyMultiSigParams#requiredsignatures)
- [signers](../wiki/api.procedures.types.ModifyMultiSigParams#signers)

## Properties

### multiSig

• **multiSig**: [`MultiSig`](../wiki/api.entities.Account.MultiSig.MultiSig)

The MultiSig to be modified

#### Defined in

[api/procedures/types.ts:1636](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1636)

___

### requiredSignatures

• `Optional` **requiredSignatures**: `BigNumber`

The required number of signatures for the MultiSig

#### Defined in

[api/procedures/types.ts:1644](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1644)

___

### signers

• `Optional` **signers**: [`Signer`](../wiki/api.entities.types#signer)[]

The signers to set for the MultiSig

#### Defined in

[api/procedures/types.ts:1640](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1640)
