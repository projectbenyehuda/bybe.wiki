Initial discussion 

> ==heterogeneous collections design==
> * so far, we've worked on *texts*, not books. The system has no concept of a "book", or a collection of works. (It does have "Anthologies", but those are user-curated, not system-curated, and don't necessraily correspond to any authorial intent.)
> * books with single works (e.g. novels, monographs) had one manifestation
> * books with multiple works by the same author (a book of poems, or articles, or short stories) are just a bunch of manifestations that *don't know about each* and *don't know they are part of a collection*.  The only thing showing their belonging to a particular book and not another is their *listing* (in free markdown, not in DB terms) under a title in the author's TOC.
> * while this was a simplistic data model, we had gotten away with it until now.
> * we want to begin adding more complex kinds of works: anthologies (e.g. "the best articles of 1930", "memoirs of the first settlers of city X"), which are single books with individual works by multiple different authors, sometimes in different genres too.) and periodicals (i.e. publications that have a series of *issues*, each of which is like an anthology, having multiple works by different authors, genres etc.)
> * finally, it is time to distinguish between *primary* and *secondary* texts.  Secondary texts are forewords, introductions, afterwords, notes from the publisher, editor's preface to a magazine issue, etc.  These texts need to be preserved and made accessible when browsing a periodical's issue, for example, but should not appear in the list of texts (/works).  They *should* be included in full-text search, but *not* in facet search without a keyword search.

> ===What is needed===
> A thorough review of the data model, and a proposed design that would accommodate these more complex entities.  Once we come up with and refine a robust data model, we can proceed to an implementation and migration plan.

# Relations refactoring

First proposal I can make here is to convert existing Work-Expression and Expression-Manifestation relations from existing many-to-many to one-to-many. This will simplify existing data model and will allow us to drop two tables:
- expressions_manifestations
- expressions_works

We will add expressions.work_id and manifestation.expression_id columns instead.
This should be relatively simple change, and I believe it will allow reduce load on database as well, as we'll neeed to do fewer joins.

# Splitting Manifestation and Text entities.
As we discussed over phone, Manifestation is a term representing 'actual printed book', while in Bybeconv project it represents actual text.
We can split it in to two tables:
- 'Manifestation' to keep information about actual printed books, related to given Expression.
- 'Text' (or propose other name for it). It should contain actual Markdown.

And in this case we will move publishing info like 'publisher', 'publishing_year', etc. from Expression to Manifestation entity.
In theory we can gather information about all publications, including given manifestation (e.g. this book was issued in 2010 by Publisher 1, and in 2012 by Publisher 2, etc). Not sure if this information is actually required, but anyway... As a sidenote I want to mention, that currently all records in Manifestation table have publisher = 'פרויקט בן-יהודה', and I'm not sure if this makes any sense at all.
We can consider storing actuall publishers and publication_years in this modified Manifestations table instead.

Also, we can consider to avoid adding 'Text' entity, and move markdown to Expression table instead.
My point here is that our markdown is actually 'electronic version' of Expression, not of Manifestation. But we can consider keeping link to actual Manifestation (printed book), this text was grabbed from. And maybe augment it with data about who grabbed it.

# Remove genre from Expression

This is actually something whart puzzles me from the start. Why do we have genre defined both at Work and Expression entities?
I believe we can keep it in Work, and drop column from Expressions table.

# Adding CompositeExpression entity

First of all I want to note, I'm not 100% sure if this should be CompositeWork or CompositeExpression. But I assume, that CompositeExpression will allow us to implement minimal required functionality. And if we'll go CompositeWork way, we will need CompositeExpression anyway.

Initially I wanted to create separate table CompositeExpression for this:

> CompositeExpression should present complex works consisting of several independent works, this could be:
> - multivolume books, e.g. Lord Of The Rings (consisting of three volumes)
> - almanachs, anthologies, collections, etc. consisting of separate works by different authors
> - periodical issues (but it will require additional work later).

> As a minimum, every CompositeExpression must have following attributes:

> CompositeExpression
> - string Name
> - enum Type (we need to come up with possible values, from our discussion I can propose: multivolume, poetry collection, anthology)
> - has_many :composite_expression_items

> CompositeExpressionItem will be a separate table used to implement many-to-many relation between regular Expressions and CompositeExpression. But it also should have additional columns:

> CompositeExpressionItem
> - composite_expression_id
> - expression_id
> - order - order of individual expresion in this CompositeExpression
> - type - enum (primary, secondary) used to distinquish 

But later I realized there could be nested CompositeExpressions, e.g. 'Book of collected works of Author X', and inside this book there could be some collection of short stories, etc.

So, *maybe* better approach will be to add 'composite' boolean flag to Expressions table instead.
If expression is composite, it will not have a 'Text', but may have a 'Manifestation'. Instead of Text, it will have collection of 'CompoiteExpressionItems'. This way we can achive nested compsite expressions functionality.
