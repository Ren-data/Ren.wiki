> Note that the intro text was added in the mission doc, to try and *add* clarity, compared to what's on ren-data.org. --Gregg

1) _Ren is a vocabulary for certain kinds of values._

It sounds fuzzy to me. It should start rather with "Ren is a text-oriented, human readable data format."

> Ren-data.org has what you ask for. This is actually more specific and, I think, correct. Are you saying it's incorrect, or just not good from a marketing standpoint? One reason for it was to explicitly *exclude* the concept of interpretation. i.e., Ren is *only* data. --Gregg

2) _Ren is a strongly-type format._

This kind of qualification is usually reserved for programming languages, so this makes Ren sounds like a source code format rather than a data format to me. Also, this probably won't be true unless all the Ren implementations have a native datatype corresponding to each of Ren's ones (e.g. word! becoming a string makes that statement false to me).

> I understand. We can lose this but, again, Ren having types does not imply anything about their implementation in a given language. It just means we define words that map to lexical forms. Would you say, instead, that Ren doesn't have types? And if we *just* said Ren is *not* a language, and that the syntax defines the type, how is this not clear and accurate? --Gregg

3) _Improve the data signal-to-noise ratio_

The first goal that I would expect is: "Interoperability between Rebol family (Redbol) and other languages". I consider this the only goal worth working for and it's missing from the list! :-\

> Do you disagree with the statement itself? Your suggestion may be the big one, though. You will note that I do *not* mention Rebol differently than I mention JSON throughout. My concern is that if we make this Rebol-centric, it will absolutely turn people away, because they will see it as being tied to Rebol, changing with Rebol, and apt to die if Rebol dies. I do not see Redbol interop as the only goal. It is the most important goal right now, but not the only one. If Javascript died tomorrow, JSON would live on. If Redbol dies, Ren should live on. To this end, I want Ren to be the best data format it can be, rather than limiting it just so every Redbol lang can load it. As you have said, if it's just Redbol interop, you don't need Ren.

4) _Define common, useful datatypes_

This sounds unclear and subjective to me. I would replace it by "Have a rich set of datatypes with syntax closer to the commonly used one in human-to-human communication".

> Yours is too long for a bullet item. ;) Above, you said you didn't like _Ren is a vocabulary for certain kinds of values_ or _Ren is a strongly-typed format_, but here you want to say it has a rich set of datatypes. I'm confused. On the syntax, that only applies to some types, doesn't it? It does not apply to maps, braced strings, INF, NaN, or binary. --Gregg

5) _Be easy to parse and generate_

This goal is probably contradictory with having a "rich set of datatypes", so I wouldn't mention it.

> So, you don't think this should be a goal? Certainly people can argue about how well we achieve that goal, but I think it *must* be a goal. The goals may pull against each other. I think that's OK. It's a balancing act. --Gregg


6) _Data exchange between people and machines_

I would rephrase it as "Simple communication between people and machines".

> I'm OK with that. --Gregg

7) _Document-oriented (schema-free) databases_, _Embedded data storage_

This implies some form of Ren-specific database engine (else it's just a blob of data and putting it in a database has little or no value).

> To me it implies that it's a valid alternative to JSON for that purpose, nothing more. --Gregg

8) _Messaging_

This is a word I am uncomfortable with, as it is used in computing to mean many different things at different levels of abstraction. I would avoid it or split it into more domain-specific usages, listed as examples.

> For this, and most of your other issues, it sounds like you want to be more specific, while I think it's better to be more general. We've said it's a text format for data exchange. How might someone misinterpret _Messaging_ (i.e., what else might it mean) in this context? --Gregg