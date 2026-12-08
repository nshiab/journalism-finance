[**Journalism Finance v2.0.7**](../index.md)

***

[Journalism Finance](../globals.md) / decodeMonteCarloValues

# Function: decodeMonteCarloValues()

> **decodeMonteCarloValues**(`c`): `object`[]

Defined in: [decodeMonteCarloResults.ts:72](https://github.com/nshiab/journalism-finance/blob/v2.0.7/src/finance/decodeMonteCarloResults.ts#L72)

Decodes a columnar `values` result back into the original object-array shape.

Keys are variable names. Each `Float64Array` has size `iterations × months`.

## Parameters

### c

#### cols

`number`

#### data

`Record`\<`string`, `Float64Array`\>

#### keys

`string`[]

#### rows

`number`

## Returns

`object`[]
