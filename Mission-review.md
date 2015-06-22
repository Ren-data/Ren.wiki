1) _Ren is a vocabulary for certain kinds of values._

It sounds fuzzy to me. It should start rather with "Ren is a text-oriented, human readable data format."

2) _Ren is a strongly-type format._

This kind of qualification is usually reserved for programming languages, so this makes Ren sounds like a source code format rather than a data format to me. Also, this probably won't be true unless all the Ren implementations have a native datatype corresponding to each of Ren's ones (e.g. word! becoming a string makes that statement false to me).

3) _Improve the data signal-to-noise ratio_

The first goal that I would expect is: "Interoperability between Rebol family (Redbol) and other languages". I consider this the only goal worth working for and it's missing from the list! :-\

4) _Define common, useful datatypes_

This sounds unclear and subjective to me. I would replace it by "Have a rich set of datatypes with syntax closer to the commonly used one in human-to-human communication".

5) _Be easy to parse and generate_

This goal is probably contradictory with having a "rich set of datatypes", so I wouldn't mention it.

6) _Data exchange between people and machines_

I would rephrase it as "Simple communication between people and machines".

7) _Document-oriented (schema-free) databases_, _Embedded data storage_

This implies some form of Ren-specific database engine (else it's just a blob of data and putting it in a database has little or no value).

8) _Messaging_

This is a word I am uncomfortable with, as it is used in computing to mean many different things at different levels of abstraction. I would avoid it or split it into more domain-specific usages, listed as examples.