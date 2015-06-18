## Purpose

Represent an undefined value (nil, nothing, no value).

## Goals

- Non-numeric (do not use 0)
- Symbolic (do not use a string)
- Distinct from a logical false value
- Clear it isn't a null character, or a void pointer

## Rationale

## Recommendation

- Use the word `none`, case insensitive
- Disallow alternative names (nil, null, nothing, etc.) to avoid confusion
- Prefer lowercase as standard form

-------------------------

## Grammar

### ABNF

### EBNF

    None ::= 'none'

*Yes, EBNF is case sensitive. This is just a draft.*

### Rebol PARSE

    none=: ["none"]

-------------------------

# Votes

Add your name in the appropriate column.

> If you vote -1, you MUST include an improved proposal or specific suggestion. If you vote +1 or 0, you MAY include an improved proposal or specific suggestion.

| +1          | 0           | -1          | Date       | Comment |
|-------------|-------------|-------------|------------|------------------------------------------|
| Gregg Irwin |             |             | 2015-06-15 | Author |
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

- May be used as an empty type constructor in some implementations


## Possible formats

These were considered:

    none
    null
    nil
    nothing
    nul
    undef
    undefined
    void
    0

## Examples

> Asking for an example of something that isn't is a great conversation starter.

    `none`

## References

[Wikipedia - Null] (https://en.wikipedia.org/wiki/Null_pointer)

[Wikipedia - Option Type] (https://en.wikipedia.org/wiki/Option_type)