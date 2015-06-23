> Note that the intro text was added in the mission doc, to try and *add* clarity, compared to what's on ren-data.org. --Gregg

1) _Ren is a vocabulary for certain kinds of values._

It sounds fuzzy to me. It should start rather with "Ren is a text-oriented, human readable data format."

> Ren-data.org has what you ask for. This is actually more specific and, I think, correct. Are you saying it's incorrect, or just not good from a marketing standpoint? One reason for it was to explicitly *exclude* the concept of interpretation. i.e., Ren is *only* data. --Gregg

> I think that everything describing a data format should be as accurate as possible, and this sentence (like others in the page) is too broad and vague. --Nenad

> As I mentioned on Gitter, I am trying to be broad and vague in the Mission saving specifics for the grammar. --Gregg

2) _Ren is a strongly-type format._

This kind of qualification is usually reserved for programming languages, so this makes Ren sounds like a source code format rather than a data format to me. Also, this probably won't be true unless all the Ren implementations have a native datatype corresponding to each of Ren's ones (e.g. word! becoming a string makes that statement false to me).

> I understand. We can lose this but, again, Ren having types does not imply anything about their implementation in a given language. It just means we define words that map to lexical forms. Would you say, instead, that Ren doesn't have types? And if we *just* said Ren is *not* a language, and that the syntax defines the type, how is this not clear and accurate? --Gregg

> "we define words that map to lexical forms" This would only work in Redbol, and only if you stick to a common subset. Otherwise, you _might_ be able to deserialize Ren values to other languages, but won't be able to serialize them back (because no 1:1 mapping between Ren types and lexical formats in other languages, think about all types you would map to just strings, how to map them back to Ren types??) Also, you would use some words to mean special types, like "true", "none", ... This is rather "weak typing", one lexical form for several datatypes. So there are cases in Ren where "the syntax does not define the type". --Nenad

> It's up to the tool how specific they are in the internal representation. If all they do is mapp every string type to their string! then, yes, you can't tell the difference. But that's not Ren's fault. If they recognize implied-string values separately, they're just emitted without quotes. If they parse implied strings into URLs and other specific values, they can emit them that way as well (which may lead to construction syntax as an extension mechanism). For "none", "true", etc., they are special literals. I'm open to suggestions because, without that, we need a special notation for NONE and LOGIC. --Gregg

3) _Improve the data signal-to-noise ratio_

The first goal that I would expect is: "Interoperability between Rebol family (Redbol) and other languages". I consider this the only goal worth working for and it's missing from the list! :-\

> Do you disagree with the statement itself? Your suggestion may be the big one, though. You will note that I do *not* mention Rebol differently than I mention JSON throughout. My concern is that if we make this Rebol-centric, it will absolutely turn people away, because they will see it as being tied to Rebol, changing with Rebol, and apt to die if Rebol dies. I do not see Redbol interop as the only goal. It is the most important goal right now, but not the only one. If Javascript died tomorrow, JSON would live on. If Redbol dies, Ren should live on. To this end, I want Ren to be the best data format it can be, rather than limiting it just so every Redbol lang can load it. As you have said, if it's just Redbol interop, you don't need Ren.

> The statement itself is way too broad, so not helpful IMHO. Let's be more realistic, Ren is designed with Redbol in mind, not acknowledging it in the docs for marketing purposes is fine, but that won't change that fact. Moreover, the initial idea of Ren was to promote Rebol format everywhere, trying to separate Ren from Rebol is IMHO leading nowhere. "If Javascript died tomorrow, JSON would live on" I don't believe that statement to be true. ;-) "rather than limiting it just so every Redbol lang can load it" Let's turn the sentence differently, if Redbol can't load it, why should I, or any other person in the Redbol community, care about it? :-) Interop between Rebol languages is a trivial problem to solve, but interop with other languages is IMHO worth working on and a well-designed Rebol format subset is the only doable option I see (but I would be glad to be proved wrong there). --Nenad

> I don't think Redbol interop is trivial in the general case (like you, I'm happy to be wrong). Between Red and R3, yes, if they choose to stay aligned. Already, R3 can't load all valid R2, R2 can't load valid R3, R3 can't load Red, none of them can load World or Boron. *BUT*, each of them can load *MOST* Redbol data. My thought, inspired by something you said long ago (so I can blame you for my thinking ;-), is that having a thin string rewriter is not a big issue for Redbol interop. The larger case, of outside interop, is a bigger question. For that, my plan has been to hash out the design of each type and weigh costs and benefits. Hence my wordy Type-RFC docs, vote tables, etc. which I hope will fade quickly into history and oblivion, leaving only their results. --Gregg

4) _Define common, useful datatypes_

This sounds unclear and subjective to me. I would replace it by "Have a rich set of datatypes with syntax closer to the commonly used one in human-to-human communication".

> Yours is too long for a bullet item. ;) Above, you said you didn't like _Ren is a vocabulary for certain kinds of values_ or _Ren is a strongly-typed format_, but here you want to say it has a rich set of datatypes. I'm confused. On the syntax, that only applies to some types, doesn't it? It does not apply to maps, braced strings, INF, NaN, or binary. --Gregg

> I am not against mentioning datatypes in the Ren description, just trying to be careful about it to not lead readers to the source code format idea (interpreting the content data is application-specific, not our concern). On the syntax, yes, some types are not commonly used in human to human communication...yet. ;-) But I'm ok with your remarks, you can keep the sentence, just maybe elaborate more on "common" because it's too broad, so readers can interpret that in different domains. --Nenad

5) _Be easy to parse and generate_

This goal is probably contradictory with having a "rich set of datatypes", so I wouldn't mention it.

> So, you don't think this should be a goal? Certainly people can argue about how well we achieve that goal, but I think it *must* be a goal. The goals may pull against each other. I think that's OK. It's a balancing act. --Gregg

> I can hardly see how Ren can ever be "easy to parse and generate". Richness in lexical forms implies a bigger and more complex set of grammar rules, that's unavoidable. That's why I think this sentence is not helpful. --Nenad

> I think it's critical to say we at least value the concept, and we tried. --Gregg

6) _Data exchange between people and machines_

I would rephrase it as "Simple communication between people and machines".

> I'm OK with that. --Gregg

7) _Document-oriented (schema-free) databases_, _Embedded data storage_

This implies some form of Ren-specific database engine (else it's just a blob of data and putting it in a database has little or no value).

> To me it implies that it's a valid alternative to JSON for that purpose, nothing more. --Gregg

> Ok, maybe I am too nit-picking here. ;-) --Nenad

> :-) This is another marketing item as well. --Gregg

8) _Messaging_

This is a word I am uncomfortable with, as it is used in computing to mean many different things at different levels of abstraction. I would avoid it or split it into more domain-specific usages, listed as examples.

> For this, and most of your other issues, it sounds like you want to be more specific, while I think it's better to be more general. We've said it's a text format for data exchange. How might someone misinterpret _Messaging_ (i.e., what else might it mean) in this context? --Gregg

> How is then "Messaging" different from "Data exchange" (that is already mentioned earlier) in this context? --Nenad

> I think of it like `on` and `off` versus `true` and `false`. "Messaging" feels more dynamic to me. Marketing again. Whatever bullet items we decide on, the Goals and Uses lists should be symmetrical in number for aesthetic reasons. :-) --Gregg