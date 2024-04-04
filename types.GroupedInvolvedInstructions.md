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

[types/index.ts:1621](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L1621)

___

### owned

• **owned**: `Omit`\<[`GroupedInstructions`](../wiki/types.GroupedInstructions), ``"affirmed"``\>

Instructions where the Identity is the owner of the leg portfolios

#### Defined in

[types/index.ts:1625](https://github.com/PolymeshAssociation/polymesh-sdk/blob/b7600eab/src/types/index.ts#L1625)
