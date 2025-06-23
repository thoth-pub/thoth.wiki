<img src="https://cdn.thoth.pub/THOTH_Head_ca1a683108.png" alt="Thoth" height="300" align="right"/>

The [[Thoth User Manual]], for publishers and other creators of metadata records in Thoth, can be found [here](https://github.com/thoth-pub/thoth/wiki/Thoth-User-Manual).

The wiki below provides an overview of Thoth's approach to [Data and Metadata](#data-and-metadata) and its interactions with the [Open Access Book Supply Chain](#open-access-book-supply-chain). It also provides an overview of the [Thoth Open Archiving Network](#thoth-open-archiving-network).

# Data and Metadata

In the digital realm, a [[Work|Thoth_Works]] usually consists of two constituent parts: data and metadata. The data comprise the contents of the publications, the information contained in it targeted at human readers, machine readers, or both. The metadata comprise all the data *about* the publication, such as its author, title, and subject classification. 

Metadata are frequently also part of the Work. For example, the title and author are often mentioned on the opening pages, and the ISBN numbers are usually listed in the colophon. Despite this partial overlap, it is useful to distinguish between data and metadata, as they are handled in distinct manners in the Open Access book supply chain. There are several international [[Metadata Standards]] setting baseline quality criteria for metadata.

There are specific digital [[Data Formats]] and [[Metadata Formats]] that are supported by Thoth. An important subset of metadata is formed by [[Persistent Identifiers]].

# Open Access Book Supply Chain

Thoth operates at several level in the Open Access book supply chain. We employ here the categorization of key stakeholders and intermediaries proposed in Michael Clarke and Laura Ricci's 2021 report *OA Books Supply Chain Mapping* ([Clarke & Ricci 2021](https://doi.org/10.5281/zenodo.4681725)).

## Content Funders

### Funders

[[Work|Thoth_Works]] records in Thoth allow Content Creators to add information about [[Funding]] by referencing an [[Institution|Thoth_Institutions]] by means of [[Persistent Identifiers]] as well as further grant program and project information. Content Funders are able to harvest these data through one of the Thoth [[Metadata Formats]] or our [Open API](https://api.thoth.pub/graphiql).

### Libraries

Libraries, both University Libraries and [[National Libraries]], have become increasingly important Content Funders in the OA Book Supply Chain. Thoth is partially funded by library subscriptions through the [Open Book Collective](https://www.openbookcollective.org/view/package/20/summary/) and in return Thoth provides high-quality metadata in a range of [[Metadata Formats]] including [[MARC 21]] that libraries can ingest into their [[Library Management Systems]].

Additionally, Thoth is working with University Libraries in the context of the [Thoth Open Archiving Network](#thoth-open-archiving-network).

## Content Creators

### Publishers

Thoth is primarily designed as a platform for Content Creators, in particular Open Access and Hybrid-Model Publishers. Thoth provides integrated services for the maintenance, management, and dissemination of metadata records in a wide variety of [[Metadata Formats]] to a large selection of [Content Platforms](#content-platforms) and [Catalogs and Indices](#catalogs-and-indices).

Publishers may use one of the available commercial [[Title Management Platforms]] or [[Publishing Platforms]], which allow authors, editors, and publishers to collaborate in a digital, in-browser environment. Thoth is currently collaborating collaborating with [[Open Monograph Press]] and [[Janeway]] to improve integration with their in-platform metadata management functionalities.

OA ebook publishers may also find here a list of [[Useful Tools for Publishers]] developed by Thoth users.

Whereas this wiki focuses on mainly on the digital OA book supply chain, many OA publishers also publish print books via one of the commercial [[Print Book Distributors]].

### Authors

Individuals authors are not a targeted user group of Thoth. They may manage their private bibliographic metadata on one of the available commercial or open source [[Bibliographic Reference Management Platforms]] and upload their research directly to one of the [[Green OA Repositories]]. Thoth currently supports the export of metadata to all available [[Bibliographic Reference Management Platforms]] via [[BibTeX]].

Authors are also end-users of the metadata provided by Thoth by accessing [[Knowledge Graphs]] and [[Web-Scale Search Engines]] and using any of the [Content Platforms](#content-platforms) to access publications during their research phase.

## Content Consumers

### Human Readers

Thoth is not directly oriented toward human readers. However, the data and much of the metadata stored in it is. We are constantly working with our clients to improve the quality of both, also with regards to the evolving [[Accessibility]] standards of digital objects.

### Nonhuman Readers

With the development of Large Language Models and associated AI technologies, an increasing amount of internet traffic to ebooks is handled by nonhuman readers, also referred to as "bots." As of April 2024, [nearly 50% of internet traffic was caused by bots](https://www.imperva.com/company/press_releases/bots-make-up-half-of-all-internet-traffic-globally/). XML-based data formats such as [[ePub]] are friendlier to nonhuman readers than print-legacy formats such as [[PDF]]. As the database of Thoth is publicly exposed and contains well-structured data in a native [[JSON]] format, it most likely has many nonhuman readers.

## Content Platforms

Content Platforms usually host both metadata and data (ebook files, and often also cover files). Thoth clients who opt for either of the Thoth Plus packages are able to distribute, besides their metadata, their data to select Content Platforms.

### OA Platforms and Repositories

[[OA Platforms and Repositories]] "have no underlying infrastructure for the buying and selling of books, and are intended to host exclusively free or OA content" ([Clarke & Ricci 2021](https://doi.org/10.5281/zenodo.4681725)). Thoth currently supports the export of metadata to [[OAPEN]].

### Ebook Aggregators

[[Ebook Aggregators]] "license and consolidate titles from many publishers into one combined database, [… and] often combine OA and paid-access titles for greater discoverability and convenience" ([Clarke & Ricci 2021](https://doi.org/10.5281/zenodo.4681725)). Thoth currently supports the export of metadata to [[Baobab ebooks]], [[EBSCO eBooks]], [[JSTOR]], [[Project MUSE]], and [[ProQuest Ebook Central]].

### Shadow Libraries

[[Shadow Libraries]] are online databases of readily available content that is normally obscured or otherwise not readily accessible. Such content may be inaccessible for a number of reasons, including the use of paywalls, copyright controls, or other barriers to accessibility placed upon the content by its original owners" ([Wikipedia](https://en.wikipedia.org/wiki/Shadow_library)). Thoth currently does not support export of metadata to any of the shadow libraries, as they don't support automated ingest.

### Consumer Ebook Platforms

[[Consumer Ebook Platforms]] "offer titles for an individual’s use and access, and do not actively support institutional or library integration" ([Clarke & Ricci 2021](https://doi.org/10.5281/zenodo.4681725)). Thoth currently supports the export of metadata to [[Google Play Books]].

### Ebook Distributors 

[[Ebook Distributors]] do not claim to offer a scholarly function, be that to research institutions or to the general public. Distributors repackage and normalize ebook metadata. Most ebook distributors operate some form of monetization scheme, which may not be hospitable to OA books. Thoth currently supports the export of metadata to [[OverDrive]] and [[RNIB Bookshare]].

## Catalogs and Indices

Catalogs and Indices usually only host metadata.

### Third-party Content Indices 

[[Third-party Content Indices]] are more specialized types of products that promote metadata curation and discovery. Thoth currently supports the export of metadata to [[DOAB]]. 

### Knowledge Bases
[[Knowledge Bases]] are library-agnostic global content indices. Thoth currently supports the export of metadata to [[BDSLive]], [[OCLC Knowledge Base]] and [[EBSCO Knowledge Base]].

### Topic-specific bibliographies

[[Topic-specific Bibliographies]] are managed by scholarly organizations related to a specific field of inquiry.

### Citation Indices

Citation Indices, such as [[OpenCitations]], provide specific indexing for citations and references.

## Preservation Repositories

Thoth Plus member additionally have their metadata and data exported to a set of [[Preservation Networks]] under the Thoth Open Archiving Network initiative for long-term preservation purposes. These data and metadata are often preserved in specific [[Data Formats]] and [[Metadata Formats]]. Institutional repositories often operate through one of the available [[Repository Systems]] such as [[DSpace]] or [[Figshare]]. See also our blog posts [here](https://copim.pubpub.org/pub/experimenting-with-repository-workflows-for-archiving-automated-ingest/release/1?readingCollection=78821e91) and [here](https://copim.pubpub.org/pub/automated-archiving-a-case-study/release/3?readingCollection=78821e91). 

The following [[Preservation Repositories]] are currently connected to Thoth as part of the Thoth Open Archiving Network:

* [[Internet Archive]]
* [[Zenodo]]
* Cambridge University Library "Apollo" Repostory (via [[DSpace]])
* Loughborough University Library Repository (via [[Figshare]])

# Accessibility

The accessibility of the eBook output of small publishers to print disabled individuals is supported through metadata. This can be in the form of metadata standards including data on the accessibility of the work, or metadata standards used to provide accessibility features. In addition, there are various digital accessibility standards that apply to web sites and the documents available on them, that form part of legal requirements in certain countries. 

Metadata standards that include accessibility tags:
* [EPUB Accessibility](https://github.com/thoth-pub/thoth/wiki/Epub#accessibility)
* [MARC Accessibility](https://github.com/thoth-pub/thoth/wiki/MARC-21#accessibility)
* [ONIX Accessibility](https://github.com/thoth-pub/thoth/wiki/ONIX-3.0#accessibility)
* [BIBFRAME Accessibility](https://github.com/thoth-pub/thoth/wiki/BIBFRAME-2.0#accessibility)

Standards that allow provision of accessibility features and tools:
* [EPUB Accessibility](https://github.com/thoth-pub/thoth/wiki/Epub#accessibility)
* [PDF/UA](https://github.com/thoth-pub/thoth/wiki/PDF#pdf--ua)
* [[WAI-ARIA]]
* [[DAISY]]

Markup languages that allow provision of accessibility features and tools:
* [MathML, also known as ISO/IEC 40314:2016](https://www.iso.org/standard/58439.html)
* [Timed Text Markup Language](https://www.w3.org/TR/2018/REC-ttml1-20181108/)
* [Scalable Vector Graphics](https://www.w3.org/TR/SVG2/)
* [Voice Extensible Markup Language](https://www.w3.org/TR/voicexml20/)
* [DocBook](https://docbook.org/)
* [DTBook](https://www.daisy.org/z3986/2005/Z3986-2005.html)

Digital accessibility standards:
* [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) - Level AA is required by UK law
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Web Content Accessibility Guidelines (WCAG) 2.0](https://www.w3.org/TR/WCAG20/) - Level AA is required by US law
* [EN 301 549](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/02.01.02_60/en_301549v020102p.pdf) Annex A - Similar to WCAG 2.1 and is required by EU law


# Useful tools for publishers

The following tools and manuals have been shared by publishers using Thoth as hands-on solutions to problems they have been facing in parts of their publishing workflow.

_Please note that Thoth is not directly involved in the development of those tools. Please be in touch with each publisher directly if have  questions or feedback_ 
 
* [[Chapter Splitter]] splits PDF books by chapters and writes metadata into the generated files. 
* [[Citex]] extracts citation data from EPUBs and uploads it to a metadata repository.
* [[DOI Extraction via Python Script]] to extract and upload DOI references to Thoth.
* [[epublius]] generates a stylised HTML site from an ePub book.


 
  
  
 



