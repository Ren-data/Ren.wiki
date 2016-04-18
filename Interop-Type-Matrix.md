Needs to be cleaned up. And see why github table format wraps the first col on impl-string when committed, but not in preview.

|    Ren           | REBOL/Red      | Javascript | Java   | .NET       | PHP        | Python         | Ruby       | Wolfram |
|------------------|----------------|------------|--------|------------|------------|----------------|------------|---------|
| binary           | binary!        |            |        |            |            | bytes          |            |         |
| string!          | char!          | string!    |        |            |            |                |            |         |
| impl-string      | datatype!      |            |        |            |            |                |            |         |
| date-time        | date!          |            | Date   | DateTime   |            | datetime       |            |         |
| hashtag          | issue!         |            |        |            |            |                |            |         |
| impl-string      | email!         | string     |        |            |            |                |            |         |
| impl-string      | url!           |            |        |            |            |                |            |         |
| impl-string      | file!          |            |        |            |            |                |            |         |
| impl-string      | get-word!      |            |        |            |            |                |            |         |
| impl-string      | lit-word!      |            |        |            |            |                |            |         |
| impl-string      | path!          |            |        |            |            |                |            |         |
| impl-string      | refinement!    |            |        |            |            |                |            |         |
| list             | block!         | array      |        |            | array      | list           | array      |         |
| logic            | logic!         | true/false |        | Boolean    | boolean    | boolean        | boolean    |         |
| impl-string      | email!         |            |        | MailAddress|            |                |            |         |
| impl-string      | file!          |            |        |            |            |                |            |         |
| impl-string      | get-path!      |            |        |            |            |                |            |         |
| impl-string      | get-word!      |            |        |            |            |                | symbol     |         |
| map              | hash!/map!     | object     |        |            | array      | dictionary     | hash       |         |
| money            | money!         | number     |        |            |            |                |            |         |
| none             | none!          | null       |        |            | NULL       | none           | nil        |         |
| number           | decimal!       | number     |        | Decimal    | float      | float          | float      | real    |
| number           | integer!       | number     |        | Integer    | integer    | integer        | integer    | integer |
|                  |                |            |        |            |            |                |            | rational|
|                  |                |            |        |            |            |                |            | complex |
| number           | number!        |            |        | Decimal    | number     | number         | number     |         |
| list             | list!          |            |        |            |            |                |            |         |
| impl-string      | lit-path!      |            |        |            |            |                |            |         |
| impl-string      | lit-word!      |            |        |            |            |                |            |         |
| percent          | percent!       | number     |        |            |            |                |            |         |
| point            | pair!          | string/array|       | Sys.UI.Point|           | tuple          |            |         |
| list             | paren!         | array      |        |            |            |                |            |         |
| impl-string      | path!          | string     |        |            |            |                |            |         |
| impl-string      | refinement!    | string     |        |            |            |                |            |         |
| impl-string      | set-path!      |            |        |            |            |                |            |         |
| name             | set-word!      |            |        |            |            |                | symbol     |         |
| string           | string!        | string     |        | String     | string     | string         | string     |         |
| string           | tag!           | string     |        |            |            |                |            |         |
| time             | time!          |            |        | TimeSpan   |            | time           |            |         |
| tuplex???        | tuple!         | string/array|       |            |            | tuple          |            |         |
| impl-string      | url!           | string     |        | Uri        |            |                |            |         |
| word             | word!          | string     |        |            |            |                | symbol     |         |
