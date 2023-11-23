
A Persistent Identifier allows for the unique identification of a categories such as a book or chapter, institution, project, or maker. The aim of a persistent identifier is to provide a single, unambiguous, machine-readable reference to a physical or digital object. This has proved to be impossible without strict top-down human data management, but we're trying.

# Maker Identifiers

Thoth supports the inclusion of [[ORCiD]] identifiers to a [[Contributor|Thoth_Contributors]].

## Other Maker Identifiers

* [[ISNI]]

# Institution Identifiers

There are several databases of institution identifiers. [[Funder Registry]] is run by [[CrossRef]], which provides Crossref funder IDs. An open and community-led option is [[ROR]] (which has superseded [[GRID]], whose database is correlated with [[Wikidata]], and [[ISNI]].

Thoth supports the inclusion of [[Funder Registry]] DOIs and [[ROR]] identifiers to an [[Institution|Thoth_Institutions]].

# Object Identifiers

Thoth currently supports a number of object identifiers, depending on the type of object that needs to be identified:

* [[Work|Thoth_Works]]
   * [[DOI]] (for [[Book Chapter]], [[Monograph]], and [[Edited Book]])
   * [[LCCN]] (for [[Monograph]] and [[Edited Book]])
   * [[OCLC Number]] (for [[Monograph]] and [[Edited Book]])
* [[Publication|Thoth_Publications]]
   * [[ISBN]]
* [[Series|Thoth_Series]]
   * [[ISSN]]

## Other Object Identifiers

* [[OAI Identifier]]
* [[ARK]]
* [[URN]]
* [[PURL]]
* [[Handle]]

# Subject Identifiers
Subject identifiers provide a standardized schema of classifying thematic subjects. Most subject identifiers are copyrighted schemata with limited reach, especially the schemes of [[Bowker]] and [[Kindle Digital Publishing]]. The only open standard is [[Thema]].

Thoth currently supports the following subject identifiers to be included in a [[Work|Thoth_Works]]:

* [[BIC]] (superseded by [[Thema]])
* [[BISAC]]
* [[Thema]]
* [[LCC]]

## Other Subject Identifiers

* [[Bowker]]
* [[FAST]]
* [[Kindle Digital Publishing]] (degenerate variant of [[BISAC]])

# Project Identifiers

Project Identifiers such as [[RAiD]] provide a standardized way of referring to research projects. Thoth currently doesn't support these.
