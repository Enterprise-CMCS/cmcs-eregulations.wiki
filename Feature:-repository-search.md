We need to show the following materials in our blended search results:

* Regulations
* Public policy documents that we link to:
  * Federal Register rules
  * Supplemental content: subregulatory guidance, technical assistance, etc.
* Uploaded policy document files (internal to CMCS)

The purpose of this page is to document how our search works (at a high level).

## User experience goals

* Return relevant results in less than 5 seconds (ideally much less).
* Return meaningful highlighting of where your query term shows up in the document.
* Provide a bit of interpretation instead of being 100% literal (such as applying stop words, stemming, etc.), but not so much that it prevents relevant results.

Helpful test queries:

* state
   * At rank filter 0.05, this returns 2800+ results
* "state plan"
   * At rank filter 0.05, this returns 1400+ results
* state plan amendment
   * At rank filter 0.05, this returns 2000+ results
   * Should show the stemmed word "amendment" in the headline
* Medicare
   * At rank filter 0.05, this returns 2100+ results
   * Shouldn't just return results for "medical" at the top
* personal care services
   * At rank filter 0.05, this returns 1700+ results
   * Should show the stemmed words "personal" and "services" in highlights

## Background info about technology

In our Postgres database we have:

 * The full text of regulation sections in scope, imported via eCFR API
    * See [regcore search readme](https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/backend/regcore/search/readme.md)
 * Metadata about each document:
    * Imported via Federal Register API for post-1994 rules (and hand-corrected as needed)
        * Our FR API parser includes a special step to enable search indexing because the FR website does not allow scraping their normal URLs: we fetch their text-only URL via [their API](https://www.federalregister.gov/developers/documentation/api/v1) and give that to the Text Extractor Lambda instead of the normal URL.
    * Entered by hand for everything else
 * The full text of most documents, extracted via our [Text Extractor Lambda](https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/text-extractor/README.md). See that page for details. At a high level, it uses:
    * [Python Requests](https://requests.readthedocs.io/en/latest/) to grab content from URLs, respecting robots.txt and providing a custom user agent (`CMCSeRegsTextExtractorBot/1.0`)
    * [Google Magika](https://google.github.io/magika/) to detect file types
    * [AWS Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) to process PDFs, including text detection for scanned documents
    * Several open source libraries to process a lot of file types

We use [Postgres full-text search](https://www.postgresql.org/docs/current/textsearch.html) via [Django's support for Postgres full-text search](https://docs.djangoproject.com/en/5.0/ref/contrib/postgres/search/).

## Context about metadata
[For team members, see "Structure and content of resources" (requires login)](https://docs.google.com/document/d/1RmTsaoFZVSt237BsDrOvBggewsQcFO5yYewfAO7SMWg/edit).

Our metadata fields for FR docs, supplemental content, and uploaded files are shown here as they look on a subject page:

<img width="403" alt="Screenshot 2023-12-18 at 5 05 43 PM" src="https://github.com/Enterprise-CMCS/cmcs-eregulations/assets/391313/450f7234-d5a9-4b1f-b8dd-377cdcf86f3c">

## Resources search result display

Factors for what you can see:
* Supplemental content and FR docs can be marked "approved" or not approved in the admin panel. Items that aren't approved are only visible in the admin panel (which is only available to logged-in users), never shown in search results or elsewhere on the site.
* If you're not logged in, you cannot see internal documents (uploaded files) in search results or elsewhere on the site.

In search results, we always show the following document metadata if available:
* Document category
* Date
* Subjects
* Related citations

If the desired keyword(s) exist only in the document metadata (FR doc **name** or **description**, supplemental content **name** or **description**, uploaded file **name** or **summary**, etc.), show that document metadata. This means:

* FR doc: **name** (grey metadata) and **description** (blue link)
* Supplemental content: **name** (grey metadata) and **description** (blue link)
* Uploaded files: **name** (blue link) and **summary** (black text)

If the desired keyword(s) also exist in the extracted document text, show the **name** and **description** (grey metadata and blue link) AND:

* For all types of documents, show the relevant headline (excerpt) from the full-text content, in black text. (For uploaded files, this headline replaces the summary.)

## Search result ranking

### Rank filtering

For background, see [Ranking Search Results in the Postgres docs](https://www.postgresql.org/docs/current/textsearch-controls.html#TEXTSEARCH-RANKING).

When Django directs Postgres to provide results for a query, each potential result for a query gets a ts_rank score. See the [definition of ts_rank](https://www.postgresql.org/docs/current/functions-textsearch.html): "Computes a score showing how well the vector matches the query."

A high score (0.1) means very relevant, while a low score (0.01) means not very relevant.

We have an environment variable that tells Postgres how to filter the results: should it only show fewer results that are most relevant, or should it show lots of results, including less relevant results at the end? A higher filter (like 0.1) mean show fewer results, and a lower filter (like 0.01) means show lots of results.

The rank filter value for each environment is in our parameter store: `BASIC_SEARCH_FILTER` and `QUOTED_SEARCH_FILTER`.

Rank filter is 0.05 in all environments, for both basic (not quoted) and phrase (quoted) search queries.

### Weights

To make search faster, we create and automatically maintain a "vector_column" with a pre-processed version of each content item. We create the the pre-processed version using "weight" values for various parts of the metadata and content for an item, so that (for example) a word in the title of a document counts more toward relevance than a word in the body of a document.

[Context about decisions we made for weights (login required).](https://docs.google.com/document/d/1KIJRrv_7gGNvk5bAcZzTpgp4HB2O7oldGlsXSJGSMS8/edit)

Weights for documents:

* (FR doc) name: A
* (Supplemental content) name: A
* (Uploaded file) name: A
* (FR doc) description: A
* (Supplemental content) description: A
* (Uploaded file) summary: B
* (Uploaded file) filename: C
* Date: C
* Subjects (full names, short names, and abbreviations): D
* Content: D

We could add citations and FR docket numbers to the weighting list if we want to. We may not need date in that list.

Weights for regulation text sections:

* Section number: A
* Section title: A
* Part title: A
* Content: B

We may be able to add the subpart title to the weighting list if we want to.