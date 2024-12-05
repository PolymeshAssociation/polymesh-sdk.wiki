# Interface: InvestInOfferingParams

[api/procedures/types](../wiki/api.procedures.types).InvestInOfferingParams

## Table of contents

### Properties

- [fundingPortfolio](../wiki/api.procedures.types.InvestInOfferingParams#fundingportfolio)
- [maxPrice](../wiki/api.procedures.types.InvestInOfferingParams#maxprice)
- [purchaseAmount](../wiki/api.procedures.types.InvestInOfferingParams#purchaseamount)
- [purchasePortfolio](../wiki/api.procedures.types.InvestInOfferingParams#purchaseportfolio)

## Properties

### fundingPortfolio

• **fundingPortfolio**: [`PortfolioLike`](../wiki/api.entities.types#portfoliolike)

portfolio from which funds will be withdrawn to pay for the Asset tokens

#### Defined in

[api/procedures/types.ts:1546](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1546)

___

### maxPrice

• `Optional` **maxPrice**: `BigNumber`

maximum average price to pay per Asset token (optional)

#### Defined in

[api/procedures/types.ts:1554](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1554)

___

### purchaseAmount

• **purchaseAmount**: `BigNumber`

amount of Asset tokens to purchase

#### Defined in

[api/procedures/types.ts:1550](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1550)

___

### purchasePortfolio

• **purchasePortfolio**: [`PortfolioLike`](../wiki/api.entities.types#portfoliolike)

portfolio in which the purchased Asset tokens will be stored

#### Defined in

[api/procedures/types.ts:1542](https://github.com/PolymeshAssociation/polymesh-sdk/blob/cc1f5a5c2/src/api/procedures/types.ts#L1542)
