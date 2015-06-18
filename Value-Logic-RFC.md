## Purpose

Represent a logical (true or false) value.

## Goals

- Non-numeric (do not use 0 and 1)
- Symbolic (do not use a string)
- Distinct from an undefined (none) value
- Allow alternative words that add meaning

## Rationale

## Recommendation

- Use the following words, case insensitive: [`true` `false` `on` `off` `yes` `no`]
- Prefer lowercase as standard form

-------------------------

## Grammar

### ABNF

### EBNF

    Logic ::= 'true' | 'false' | 'on' | 'off' | 'yes' | 'no'

*Yes, EBNF is case sensitive. This is just a draft.*

### Rebol PARSE

    logic=: ["true" | "false" | "on" | "off" | "yes" | "no"]

-------------------------

# Votes

Add your name in the appropriate column.

> If you vote -1, you MUST include an improved proposal or specific suggestion. If you vote +1 or 0, you MAY include an improved proposal or specific suggestion.

| +1          | 0           | -1          | Date       | Comment |
|-------------|-------------|-------------|------------|------------------------------------------|
| Gregg Irwin |             |             | 2015-06-18 | Author |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |

-------------------------

# Background

Most programming languages call this a boolean value, but logic values are broader. Ren only defines values for truth and falsity at this time, but a value of 'unknown', if added, would support 3-valued logic. 

## Possible formats

These were considered:

    `low`
    `high`

But `low` and `high` are common words outside the domain of digital logic circuits and `on/off` serve a similar purpose.

## Examples

    `true`
    `false`
    `on`
    `off`
    `yes`
    `no`

## References

[Wikipedia - Boolean Data Type] (https://en.wikipedia.org/wiki/Boolean_data_type)

[Wikipedia - Three-Valued Logic] (https://en.wikipedia.org/wiki/Three-valued_logic)
