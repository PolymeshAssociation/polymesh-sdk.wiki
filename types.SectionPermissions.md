# Interface: SectionPermissions\<T\>

[types](../wiki/types).SectionPermissions

Signer/agent permissions for a specific type

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | type of Permissions (Asset, Transaction, Portfolio, etc) |

## Hierarchy

- **`SectionPermissions`**

  ↳ [`TransactionPermissions`](../wiki/types.TransactionPermissions)

## Table of contents

### Properties

- [type](../wiki/types.SectionPermissions#type)
- [values](../wiki/types.SectionPermissions#values)

## Properties

### type

• **type**: [`PermissionType`](../wiki/types.PermissionType)

Whether the permissions are inclusive or exclusive

#### Defined in

[types/index.ts:1000](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L1000)

___

### values

• **values**: `T`[]

Values to be included/excluded

#### Defined in

[types/index.ts:996](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L996)
