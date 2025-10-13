[Issue 48](https://github.com/thoth-pub/thoth/issues/48) Issue Closed. ONIX output for OAPEN available.

[OAPEN](https://oapen.org/) is an online library and publication platform promoting and supporting the transition to open access for academic books by providing open infrastructure services to stakeholders in scholarly communication. 

* Preferred metadata format: [[ONIX 3.0]], encoded in UTF-8
* Other supported formats: [[DOCX]], [[XLSX]], [[CSV]], [[ONIX 2.1]]
* File transfer: through URL in [[ONIX 3.0]] spec
* Cover file: Extracted from content file
* Content files: [[PDF]], [[EPUB]]
* Chapter support: No

OAPEN provides guidelines for [uploading books and metadata](https://cloud.copim.ac.uk/s/C7KPbNDaLwJcfL5) and a [sample ONIX 3.0 file](https://cloud.copim.ac.uk/s/PjxsDr7TbjxGgPJ).

In March 2024 OAPEN moved to Thema classification codes because of the deprecation of the BIC schema. Uploads must now contain Thema codes rather than BIC codes. [You can download the conversion table here.](https://oapen.fra1.digitaloceanspaces.com/96511135b6034781addc8e9044fad527.xlsx)

OAPEN provides multiple [metadata feeds](https://oapen.org/librarians/15635975-metadata), including [[MARCXML]], [[ONIX 3.0]], and [[CSV]].


## Ingest

OAPEN would prefer to ingest data from Thoth via an [[OAI-PMH]] feed. Upon metadata & file retrieval the book will typically be live on OAPEN within 5 working days.

OA books in the OAPEN repository are automatically indexed in the [[DOAB]] provided they are published under a free to share license.

## Embargo

OAPEN can support embargo periods for books (typically up to 3 months). The book page will be live, including description but the book file(s) cannot be accessed yet. Upon request and for special occasions only OAPEN can manually input a title and its metadata on an exact day to ensure it won't appear in any form online prior to the desired date.

## Publisher Records
The OAPEN catalog can be browsed by publisher [here](https://library.oapen.org/browse?type=publisher).

## Joining OAPEN
Publishers wishing to join OAPEN must submit their peer review process for review. OAPEN require the peer review and license description to be available on the publisher’s website. 

## Usage Reports for Publishers
OAPEN provide a reporting dashboard for publishers based on the COUNTER standard. Further information on what the dashboard provides can be found [here](https://www.oapen.org/article/9629086-reporting), along with this short [OAPEN dashboard demo video](https://youtu.be/gACD9lTl8To?si=gCDXwuRgdBibRevf).

Thoth Plus publishers will be provided with credentials to [access the dashboard](https://dashboard.oapen.org/login) and a PDF user manual (which can also be found on the "about" page within the dashboard website). 

In addition to the OAPEN dashboard, book analytics are also displayed on each item page using the [OPERAS Metrics widget](https://metrics.operas-eu.org/).