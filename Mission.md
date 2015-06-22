Ren is a vocabulary for certain kinds of values. It is not a language.
> A vocabulary is a set of words. A language is a vocabulary and rules for what a string of words might mean to a person or a machine that hears them. To define a word is to tell what it means. When you define a word, you add it to your vocabulary and to the vocabulary of each person who hears you. Then you can use the word. -- Guy L. Steele *- Growing a Language*

Ren is a strongly-typed format. A value's syntax (its lexical form) identifies its type.

Ren is a lightweight data-exchange text format. It is programming language independent with familiar conventions.

#### Goals
- Improve the data signal-to-noise ratio
- Be easy for humans to read and write
- Keep it simple, but not too simple
- Define common, useful datatypes
- Be easy to parse and generate

#### Uses
- Data exchange between people and machines
- Document-oriented (schema-free) databases
- Embedded data storage
- Configuration files
- Messaging

-------------------------

### Alt Mission (per Doc's comments)

Ren is a text-oriented, human readable data format.

#### Goals
- Interoperability between Rebol family (Redbol) and other languages
- Have a rich set of datatypes with syntax closer to the commonly used one in human-to-human communication
- Be easy for humans to read and write
- Keep it simple, but not too simple

#### Uses
- Simple communication between people and machines
- Configuration files

-------------------------

# Votes

Add your name in the appropriate column.

> If you vote -1, you MUST include an improved proposal or specific suggestion. If you vote +1 or 0, you MAY include an improved proposal or specific suggestion.

| +1          | 0           | -1          | Date       | Comment |
|-------------|-------------|-------------|------------|------------------------------------------|
| Gregg Irwin |             |             | 2015-06-17 | Author                                   |
| PeterWAWood |             |             | 2015-06-18 | especially all datatypes should have a precise literal form |
|             |             |             |            |                      |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |
|             |             |             |            | |

-------------------------

### Considerations

- Simple data should be clear and easy to read and write naturally. 
- Allow readability, but don't cripple the spec trying to enforce it.

> The newest computer can merely compound, at speed, the oldest problem in the relations between human beings, and in the end the communicator will be confronted with the old problem, of what to say and how to say it. -- Edward R Murrow

#### Simple, but not too simple

We could, if we wanted, define an even simpler format (MinRen) that omits all but the base types (e.g. list, number, symbol, string). That would make it extremely general, and easy to implement. It would also basically make it Lisp. There is something to be said for this, however, and could be considered as a less human friendly alternative for serialization scenarios.

#### Generality now versus organic growth

In some cases we can generalize in Ren, allowing a wide range of values that may not be supported in all implementations the same way. Or we can be more restrictive. An example is tuples. Should we limit values in each part to 0-255? If we do, it complicates the grammar slightly, and will also surely lead to people implementing language data structures based on that. What happens, then, if a valid argument is made to allow 4 digits, or any int value? Existing data is still valid (+1) but implementations based on the original spec may not be. And it's *our* fault, because we told them those were the rules.

One of JSON's strengths is that the spec hasn't changed much. Even there, implementations do not strictly adhere to it (e.g. allowing comments or enforcing the 18-level depth limit).

#### General versus specific



#### Redbol compatibility

Very important, but arbitrary implementation limits in Redbol languages should not restrict Ren. e.g., valid years in dates in R2 are -65535 to 16383. Limits in Ren should come from the intended and expected use of a value type. 

#### Implementations in other languages

Rebol has a concept of pseudo types (the any-*! types, number!, and series!). These group value types by how they can be treated and what operations they support. When mapping values to other languages, there are many ways it could be done, and we may provide some reference examples. e.g. any-string! values could just become strings, or they could be a type that contains both the string contents and a metadata tag that an extended parser annotates them with (email!, url!, etc.). Tuplex values with 2, 3, and 4 parts will be common. One or a few generic structures may be used for all of them, or they may map to a generic array or collection.

We need to consider both low level, static languages (C, Go, Red/System), and high level dynamic languages (Python, Ruby, Javascript).

Consider tuples and points. Is is allowed for an implementation to say it only supports 3 and 4 part tuples? And do we have any say in whether they use separate data structures for 3, 4, and N part tuples or if they have to use a single structure for all? Or how many parts they can have? Do we say "You really shouldn't use a generic collection to store the values, because that's inefficient"? What they SHOULD do is state what their limitations are, and provide good user feedback when they run up against those limits. What we SHOULD do is define types whose limitations make sense, if they exist. For example, I can imagine up to 16 parts being useful in a tuple. It's a nice number for 128-bit values. Someone may want more, at which point it isn't technically valid Ren. Or do we impose any limit at all?

Points came up as being problematic as well, once you add more parts. But is there a line where things suddenly get harder? i.e., why is 3 harder than 2? How much harder is 4 than 3?

Maybe the idea behind [TypedArrays] (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays) could be employed: 

#### From JSON RFC 4627

4.  Parsers

   A JSON parser transforms a JSON text into another representation.  A
   JSON parser MUST accept all texts that conform to the JSON grammar.
   A JSON parser MAY accept non-JSON forms or extensions.

   An implementation may set limits on the size of texts that it
   accepts.  An implementation may set limits on the maximum depth of
   nesting.  An implementation may set limits on the range of numbers.
   An implementation may set limits on the length and character contents
   of strings.

5. Generators

   A JSON generator produces JSON text.  The resulting text MUST
   strictly conform to the JSON grammar.



-------------

### Comments

#### Gregg

The limits I see are: 1) What do we need to talk about? 2) How much can we keep in our heads? That's why we need groupings. We also have a tight lexical limit which is important for writing values naturally.

If you want absolute specificity, that's up to you. Ren's goal is to give you *somewhat* specific ways to achieve that, much more than the general tools JSON or Lisp provide. It should lighten your load by giving you a richer vocabulary to build upon. Ren should not judge you, should you ~~ab~~use a datatype for some purpose its creators did not envision or intend.

Ren is a lever and a wedge. The world isn't ready for 50+ datatypes, or we wouldn't be having this conversation. We must ease them, as gently as possible, into the light.

Ren shouldn't be tied to implementation limits. We *cannot* change Ren as, or because, implementations change. That will defeat its purpose.

Ren should be much closer to JSON (broad) than exacting schemas (specific), while still *allowing* you to create specific dialects that, themselves, are defined in Ren. That is, we need to define the parts of speech used to build langauge and communicate. Simple wins every time.

Redbol compatibility is important, but the *core* of Ren should be more general, with specifics coming later at a "higher" level. e.g., Ren has implied-stringwhich covers multiple Redbol types in order to simplify the rules.

I want to write the commandments, the declaration of independence at this point; not the entire bible or detailed laws. We have to hold some truths to be self-evident. And when you take on the task of codifying dialects for every possible datatype that Ren can represent (which is all of them, ever), I will be your biggest fan. But those rules will not be in the Ren core definition.