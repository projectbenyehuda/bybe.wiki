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






First of all I want to note, I'm not 100% sure if this should be CompositeWork or CompositeExpression. But I assume, that CompositeExpression will allow us to implement minimal required functionality. And if we'll go CompositeWork way, we will need CompositeExpression anyway.

CompositeExpression should present complex works consisting of several independent works, this could be:
- multivolume books, e.g. Lord Of The Rings (consisting of three volumes)
- almanachs, collections, etc. consisting of separate works by different authors
- periodical issues (but it will require additional work later).

Essentially every CompositeExpression must have following attributes:

CompositeExpression
- string Name
- enum Type (we need to come up with possible values, from our discussion I can propose: multivolume, collection, almanac)
- has_many :composite_expression_items

CompositeExpressionItem will be a separate table used to implement many-to-many relation between regular Expressions and CompositeExpression. But it also should have additional columns:

CompositeExpressionItem
- composite_expression_id
- expression_id
- order - order of individual expresion in this CompositeExpression
- type - enum (primary, secondary) used to distinquish 
