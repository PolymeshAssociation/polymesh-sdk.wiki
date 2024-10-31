# Enumeration: PermissionGroupType

[api/entities/types](../wiki/api.entities.types).PermissionGroupType

## Table of contents

### Enumeration Members

- [ExceptMeta](../wiki/api.entities.types.PermissionGroupType#exceptmeta)
- [Full](../wiki/api.entities.types.PermissionGroupType#full)
- [PolymeshV1Caa](../wiki/api.entities.types.PermissionGroupType#polymeshv1caa)
- [PolymeshV1Pia](../wiki/api.entities.types.PermissionGroupType#polymeshv1pia)

## Enumeration Members

### ExceptMeta

• **ExceptMeta** = ``"ExceptMeta"``

not authorized:
  - externalAgents

#### Defined in

[api/entities/types.ts:739](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b55e6373/src/api/entities/types.ts#L739)

___

### Full

• **Full** = ``"Full"``

all transactions authorized

#### Defined in

[api/entities/types.ts:734](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b55e6373/src/api/entities/types.ts#L734)

___

### PolymeshV1Caa

• **PolymeshV1Caa** = ``"PolymeshV1Caa"``

authorized:
  - corporateAction
  - corporateBallot
  - capitalDistribution

#### Defined in

[api/entities/types.ts:746](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b55e6373/src/api/entities/types.ts#L746)

___

### PolymeshV1Pia

• **PolymeshV1Pia** = ``"PolymeshV1Pia"``

authorized:
  - asset.issue
  - asset.redeem
  - asset.controllerTransfer
  - sto (except for sto.invest)

#### Defined in

[api/entities/types.ts:754](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b55e6373/src/api/entities/types.ts#L754)
