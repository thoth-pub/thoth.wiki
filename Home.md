<img src="https://punctumbooks.com/punctum/wp-content/uploads/2020/09/thoth-logo-latin.png" alt="Thoth" height="300" align="right"/>

The [[Thoth User Manual]], for publishers and other creators of metadata records in Thoth, can be found [here](https://github.com/thoth-pub/thoth/wiki/Thoth-User-Manual).

The wiki below provides an overview of Thoth's approach to [Data and Metadata](#data-and-metadata) and its interactions with the [Open Access Book Supply Chain](open-access-book-supply-chain). It also provides an overview of the [[Thoth Archiving Network]](#thoth-archiving-network).

# Data and Metadata

In the digital realm, a [[Work|Thoth_Works]] usually consists of two constituent parts: data and metadata. The data comprise the contents of the publications, the information contained in it targeted at human readers, machine readers, or both. The metadata comprise all the data *about* the publication, such as its author, title, and subject classification. 

Metadata are frequently also part of the Work. For example, the title and author are often mentioned on the opening pages, and the ISBN numbers are usually listed in the colophon. Despite this partial overlap, it is useful to distinguish between data and metadata, as they are handled in distinct manners in the Open Access book supply chain. There are several international [[Metadata Standards]] setting baseline quality criteria for metadata.

There are specific digital [[Data Formats]] and [[Metadata Formats]] that are supported by Thoth. An important subset of metadata is formed by [[Persistent Identifiers]].

# Open Access Book Supply Chain

Thoth operates at several level in the Open Access book supply chain. We employ here the categorization of key stakeholders and intermediaries proposed in Michael Clarke and Laura Ricci's 2021 report *OA Books Supply Chain Mapping* ([Clark & Ricci 2021](https://zenodo.org/records/4681725)).

## Content Funders

### Funders

[[Work|Thoth_Works]] records in Thoth allow Content Creators to add information about [[Funding]] by referencing an [[Institution|Thoth_Institutions]] by means of [[Persistent Identifiers]] as well as further grant program and project information. Content Funders are able to harvest these data through one of the Thoth [[Metadata Formats]] or our [Open API](https://api.thoth.pub/graphiql).

### Libraries

Libraries, both University Libraries and [[National Libraries]], have become increasingly important Content Funders in the OA Book Supply Chain. Thoth is partially funded by library subscriptions through the [Open Book Collective](https://www.openbookcollective.org/view/package/20/summary/) and in return Thoth provides high-quality metadata in a range of [[Metadata Formats]] including [[MARC 21]] that libraries can ingest into their [[Library Management Systems]].

Additionally, Thoth is working with University Libraries in the context of the [[Thoth Archiving Network]](#thoth-archiving-network).

## Content Creators

### Publishers

Thoth is primarily designed as a platform for Content Creators, in particular Open Access Publishers. Thoth provides integrated services for the maintenance, management, and dissemination of metadata records in a wide variety of [[Metadata Formats]] to a large selection of [Content Platforms](#content-platforms), [Ebook Distributors](#ebook-distributors), and [Catalogs and Indices](#catalogs-and-indices).

Publishers may use one of the available commercial [[Title Management Platforms]] or [[Publishing Platforms]], which allow authors, editors, and publishers to collaborate in a digital, in-browser environment. Thoth is currently collaborating collaborating with [[Open Monograph Press]] and [[PubPub]] to improve integration with their in-platform metadata management functionalities.

Whereas this wiki focuses on mainly on the digital OA book supply chain, many OA publishers also publish print books via one of the commercial [[Print Book Distributors]].

### Authors

Individuals authors are not a targeted user group of Thoth. They may manage their private bibliographic metadata on one of the available commercial or open source [[Bibliographic Reference Management Platforms]] and upload their research directly to one of the [[Green OA Repositories]]. Thoth currently supports the export of metadata to all available [[Bibliographic Reference Management Platforms]] via [[BibTeX]].

Authors are also end-users of the metadata provided by Thoth by accessing [[Knowledge Graphs]] and [[Web-Scale Search Engines]] and using any of the [Content Platforms](#content-platforms) to access publications during their research phase.

## Content Platforms

### Ebook Aggregators

[[Ebook Aggregators]] "license and consolidate titles from many publishers into one combined database, [… and] often combine OA and paid-access titles for greater discoverability and convenience" ([Clark & Ricci 2021](https://zenodo.org/records/4681725)). Thoth currently supports the export of metadata to [[Baobab ebooks]], [[EBSCO eBooks]], [[JSTOR]], [[Project MUSE]], and [[ProQuest Ebook Central]].

### OA Platforms and Repositories

[[OA Platforms and Repositories]] "have no underlying infrastructure for the buying and selling of books, and are intended to host exclusively free or OA content" ([Clark & Ricci 2021](https://zenodo.org/records/4681725)). Thoth currently supports the export of metadata to [[OAPEN]].

### Consumer Ebook Platforms

[[Consumer Ebook Platforms]] "offer titles for an individual’s use and access, and do not actively support institutional or library integration" ([Clark & Ricci 2021](https://zenodo.org/records/4681725)). Thoth currently supports the export of metadata to [[Google Play Books]].

### Shadow Libraries

[[Shadow Libraries]] are online databases of readily available content that is normally obscured or otherwise not readily accessible. Such content may be inaccessible for a number of reasons, including the use of paywalls, copyright controls, or other barriers to accessibility placed upon the content by its original owners" ([Wikipedia](https://en.wikipedia.org/wiki/Shadow_library)). Thoth currently does not support export of metadata to any of the shadow libraries.

## Ebook Distributors 

[[Ebook Distributors]] differ from Digital Libraries in the sense that they do not claim to offer a scholarly function, be that to research institutions or to the general public. Distributors repackage and normalize ebook metadata. Most ebook distributors operate some form of monetization scheme, which may not be hospitable to OA books. Thoth currently supports the export of metadata to [[OverDrive]] and [[RNIB Bookshare]].

## Catalogs and Indices

### Third-party Content Indices 

[[Third-party Content Indices]] are more specialized types of products that promote metadata curation and discovery. Thoth currently supports the export of metadata to [[DOAB]].

### Knowledge Bases
[[Knowledge Bases]] are library-agnostic global content indices. Thoth currently supports the export of metadata to [[BDSLive]] and [[EBSCO Knowledge Base]].

### Topic-specific bibliographies

Bibliographies managed by scholarly organizations related to a specific field of inquiry.

* [[MLA Bibliography]]
* [[Database of Medieval Digital Resources]] (Medieval Academy of America)

## Citation Indices

* [[OpenCitations]]


# Thoth Archiving Network

For open archiving there is an Open Archiving Information System ([[OAIS]]) ISO definition.

## Existing Preservation Solutions
See also list: https://coptr.digipres.org/Category:Preservation_System
* [[Archive-It]]
* [[Archivematica]]
* [[Arkivum Perpetua]]
* [[APTrust]]
* [[CINES]]
* [[CLOCKSS]]
* [[Conifer]]
* [[Digital Bedrock]]
* [[Emulation as a Service Infrastructure (EaaSI)]]
* [[Fulcrum]]
* [[GitHub Archive Programme]]
* [[HathiTrust]]
* [[Internet Archive]]
* [[LIBSAFE]]
* [[LOCKSS]]
* [[MetaArchive]]
* [[Perma.cc]]
* [[Portico]]
* [[Preservica]]
* [[ReplayWeb.Page]]
* [[RODA]]
* [[Samvera]]
* [[Wayback Machine]]
* [[WebCite]]
* [[Zenodo]]

## Metadata Schemas

* [[XML]]
  * [[METS]]
  * [[PREMIS]]

## Archiving Formats

* [[SWORD]]

### Web Archiving Formats

* [[ARC]]
* [[BagIt]]
* [[HAR]]
* [[WACZ]]
* [[WARC]]
* [[WBN]]

### General File Archiving Formats

* [[TAR]]
* [[ZIP]]

### Image Compression Formats

* [[G4]]
* [[ITU]] 
* [[JP2 (JPEG 2000 part 1)]]
* [[TIFF]]

### Molecular Data Archiving Formats

* [[CDX]]

### Other Formats

* [[Unicode OCR]] (??)


## Repository Systems

* [[DSpace]]
* [[EPrints]]
* [[Figshare]]
* [[LibreCat]]
* [[Invenio]] (Zenodo)

# Open Educational Resources

Open Educational Resources (OER) focus mainly on textbooks rather than scholarly publications. 

## Digital OER Libraries

| Name                            | Governance    | Membership    | OA | non-OA | Ingest      |
| :---                            | :---          | :---          |:---|:---    |:---         |
| [[BCcampus OpenEd]]             | Public        | N             | Y  | N      | Push |
| [[Merlot]]                      | Public        | Y             | Y  | N      | Push | 
| [[OER Commons]]                 | Non-Profit    | Y             | Y  | N      | Push |
| [[Open Textbook Library]]       | Non-Profit    | N             | Y  | N      | Push | 

## OER Citation Indexes/Discovery Platforms

* [[OASIS]]
* [[Mason OER Metafinder]]
* [[OERWorldmap]]
* [[Pressbooks Directory]]

