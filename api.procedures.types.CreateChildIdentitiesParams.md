# Interface: CreateChildIdentitiesParams

[api/procedures/types](../wiki/api.procedures.types).CreateChildIdentitiesParams

## Table of contents

### Properties

- [childKeyAuths](../wiki/api.procedures.types.CreateChildIdentitiesParams#childkeyauths)
- [expiresAt](../wiki/api.procedures.types.CreateChildIdentitiesParams#expiresat)

## Properties

### childKeyAuths

• **childKeyAuths**: [`ChildKeyWithAuth`](../wiki/api.procedures.types.ChildKeyWithAuth)[]

List of child keys along with their off chain authorization signatures

#### Defined in

[api/procedures/types.ts:1685](https://github.com/PolymeshAssociation/polymesh-sdk/blob/752fe88c/src/api/procedures/types.ts#L1685)

___

### expiresAt

• **expiresAt**: `Date`

Expiry date until which all the off chain authorizations received from each key will be valid

#### Defined in

[api/procedures/types.ts:1680](https://github.com/PolymeshAssociation/polymesh-sdk/blob/752fe88c/src/api/procedures/types.ts#L1680)
