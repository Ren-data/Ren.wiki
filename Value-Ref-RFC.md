# **DRAFT**

## Purpose

An identifier that, while it can be used in any way, conveys the meaning that it refers to something else. For example, user handles (`@name`), a cross-reference location or annotation (`@source.code#add`, `@version 1.2.3`), or an address/offset (`@1234:0030`).

## Goals

- Provide functionality similar to the Issue type, but with a distinct sigil that conveys a different meaning.
- Support the now-common format for user nicknames.
- Be usable in more cases, and with a more general name, than the Email type.
- Still be usable if the `@name` trend fades.

## Rationale

The `@name` format is everywhere now, and will likely last for some time. Even if that use fades, the concept of a reference to something else is universal. Word values fill that need as well, but are more symbolic of references to values rather than people, places, or things.

## Recommendation

Treat it as an implied string, in the context of Ren. This allows more non-breaking tokens in the lexical space.

- Base the format on Issue, using `@` as the sigil instead of `#`.
- Allow all standard non-breaking characters, and also `:#@$,/\%^'`
- Disallow standard breaking characters `[ ] { } " ( ) ; < >`
- Limit ...
- Use the names: `Ref`, `ref!`
- Other leading name choices: `at!`, `label!`

Other names that were considered or proposed: `reference addr target attention locus address location badge cite handle quote mention`

A number of names ending in "tag" were also considered, when `hashtag!` was considered as an alternate name for `issue!`.

-------------------------

## Grammar

Refs start with an at sign (`@`) and continue until the first delimiting character (such as a space) is reached.

*Formal grammar TBD*

-------------------------

# Votes

Add your name in the appropriate column.

> If you vote -1, you MUST include an improved proposal or specific suggestion. If you vote +1 or 0, you MAY include an improved proposal or specific suggestion.

| +1          | 0           | -1          | Date       | Comment |
|-------------|-------------|-------------|------------|------------------------------------------|
| <your name> |             |             | 2015-xx-xx | Author |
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

## Possible formats

## Examples

## References

