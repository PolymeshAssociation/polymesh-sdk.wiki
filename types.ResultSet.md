# Interface: ResultSet\<T\>

[types](../wiki/types).ResultSet

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Properties

- [count](../wiki/types.ResultSet#count)
- [data](../wiki/types.ResultSet#data)
- [next](../wiki/types.ResultSet#next)

## Properties

### count

• `Optional` **count**: `BigNumber`

**`Note`**

methods will have `count` defined when middleware is configured, but be undefined otherwise. This happens when the chain node is queried directly

#### Defined in

[types/index.ts:795](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/types/index.ts#L795)

___

### data

• **data**: `T`[]

#### Defined in

[types/index.ts:790](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/types/index.ts#L790)

___

### next

• **next**: [`NextKey`](../wiki/types#nextkey)

#### Defined in

[types/index.ts:791](https://github.com/PolymeshAssociation/polymesh-sdk/blob/3a0b2c23/src/types/index.ts#L791)
