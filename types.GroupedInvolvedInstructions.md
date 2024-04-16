# Interface: GroupedInvolvedInstructions

[types](../wiki/types).GroupedInvolvedInstructions

## Table of contents

### Properties

- [custodied](../wiki/types.GroupedInvolvedInstructions#custodied)
- [owned](../wiki/types.GroupedInvolvedInstructions#owned)

## Properties

### custodied

• **custodied**: [`GroupedInstructions`](../wiki/types.GroupedInstructions)

Instructions where the Identity is the custodian of the leg portfolios

#### Defined in

[types/index.ts:1617](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L1617)

___

### owned

• **owned**: `Omit`\<[`GroupedInstructions`](../wiki/types.GroupedInstructions), ``"affirmed"``\>

Instructions where the Identity is the owner of the leg portfolios

#### Defined in

[types/index.ts:1621](https://github.com/PolymeshAssociation/polymesh-sdk/blob/f1df69ad/src/types/index.ts#L1621)
