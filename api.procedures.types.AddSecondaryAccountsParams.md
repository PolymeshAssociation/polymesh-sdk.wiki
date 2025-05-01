# Interface: AddSecondaryAccountsParams

[api/procedures/types](../wiki/api.procedures.types).AddSecondaryAccountsParams

## Table of contents

### Properties

- [accounts](../wiki/api.procedures.types.AddSecondaryAccountsParams#accounts)
- [expiresAt](../wiki/api.procedures.types.AddSecondaryAccountsParams#expiresat)

## Properties

### accounts

• **accounts**: [`AccountWithSignature`](../wiki/api.procedures.types.AccountWithSignature)[]

List of accounts to be added as secondary accounts along with their off chain authorization signatures

#### Defined in

[api/procedures/types.ts:671](https://github.com/PolymeshAssociation/polymesh-sdk/blob/995f17653/src/api/procedures/types.ts#L671)

___

### expiresAt

• **expiresAt**: `Date`

Expiry date until which all the off chain authorizations received from each account is valid

#### Defined in

[api/procedures/types.ts:666](https://github.com/PolymeshAssociation/polymesh-sdk/blob/995f17653/src/api/procedures/types.ts#L666)
