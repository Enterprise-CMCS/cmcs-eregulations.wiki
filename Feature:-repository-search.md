_The purpose of this page is to document how our search works (at a high level)._

We need to show the following materials in our blended search results:

* Regulations
* Public policy documents that we link to:
  * Federal Register rules
  * Public links: subregulatory guidance, technical assistance, etc.
* Internal policy documents (internal to CMCS):
  * Internal files: uploaded files that are hosted within eRegulations
  * Internal links: Box, Sharepoint, or other URLs hosted within other CMCS tools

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
   * Should show the stemmed word "amendment" in highlights
* Medicare
   * At rank filter 0.05, this returns 2100+ results
   * Shouldn't just return results for "medical" at the top
* personal care services
   * At rank filter 0.05, this returns 1700+ results
   * Should show the stemmed words "personal" and "services" in highlights

## Background info about technology and data

We use [Postgres full-text search](https://www.postgresql.org/docs/current/textsearch.html) via [Django's support for Postgres full-text search](https://docs.djangoproject.com/en/5.0/ref/contrib/postgres/search/).

In our Postgres database we have:

 * The full text of regulation sections in scope, imported via eCFR API
    * See [regcore search readme](https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/backend/regcore/search/readme.md)
 * Metadata about each document:
    * Imported via Federal Register API for post-1994 rules (and hand-corrected as needed)
    * Entered by hand for everything else
 * The full text of most documents, extracted via our [Text Extractor Lambda](https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/text-extractor/README.md). See that page for details. It uses:
    * [Python Requests](https://requests.readthedocs.io/en/latest/) to grab content from URLs, respecting robots.txt and providing a custom user agent (`CMCSeRegsTextExtractorBot/1.0`)
    * [Google Magika](https://google.github.io/magika/) to detect file types
    * [AWS Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) to process PDFs, including text detection for scanned documents (this is about [$1.50 per 1000 pages](https://aws.amazon.com/textract/pricing/))
    * Several open source libraries to process a lot of file types

Our system only attempts to extract text from documents that are 20 MB or less, to put a bound on using too much resources. We may not really need this limitation, since we have a natural limit in place: our text extraction function is a Lambda, so it times out at 15 minutes.

### Notes about Federal Register documents

Our FR parser includes a special step to enable search indexing because the FR website does not allow scraping their normal URLs: we fetch their text-only URL via [their API](https://www.federalregister.gov/developers/documentation/api/v1) and give that to the Text Extractor Lambda instead of the normal URL.

The raw text content of an indexed FR doc can be 2-3 MB or more.

We don't index pre-1994 FR docs because we link to PDFs that we can't scrape:

 * FederalRegister.gov "issue slice" links (we hand-generate these links by going to a URL like https://www.federalregister.gov/citation/55-FR-33907 and selecting "Document View")
   * Example: https://archives.federalregister.gov/issue_slice/1990/8/20/33905-33909.pdf#page=3
   * The FR site does not allow scraping them
   * They usually include the document we want and several unrelated documents that were published on the same day by other agencies
   * Usually less than 10 MB
 * GovInfo.gov archival issues ([table of contents](https://www.govinfo.gov/app/collection/fr))
   * Example: https://www.govinfo.gov/content/pkg/FR-1976-04-13/pdf/FR-1976-04-13.pdf#page=142 ([details page](https://www.govinfo.gov/app/details/FR-1976-04-13))
   * Too big to scrape
   * They include tons of unrelated documents that were published on the same day by other agencies
   * Can be 50 to 150 MB or more
* LOC.gov archival issues ([collection page](https://www.loc.gov/collections/federal-register/about-this-collection/))
   * Example: https://tile.loc.gov/storage-services/service/ll/fedreg/fr043/fr043151/fr043151.pdf#page=246
   * Similar to GovInfo archival issues

### Notes about internal links

Searching the full text of internal links depends on whether we can programmatically access and index those documents through APIs or other tools, and on whether we've been able to build an integration. Our current infrastructure does not include any such integrations.

### Metadata fields
[For team members, see "Structure and content of resources" (requires login)](https://docs.google.com/document/d/1RmTsaoFZVSt237BsDrOvBggewsQcFO5yYewfAO7SMWg/edit).

Our metadata fields for FR docs, public links, internal links, and internal files are shown here as they look on a subject page:

<img width="403" alt="Screenshot 2023-12-18 at 5 05 43 PM" src="https://github.com/Enterprise-CMCS/cmcs-eregulations/assets/391313/450f7234-d5a9-4b1f-b8dd-377cdcf86f3c">

## Display of resources search results

### Factors for what you can see

* FR docs, public links, internal links, and internal files can be marked "approved" or not approved in the admin panel. Items that aren't approved are only visible in the admin panel (which is only available to logged-in users), never shown in search results or elsewhere on the site.
* If you're not logged in, you cannot see internal documents (internal files or internal links) in search results or elsewhere on the site.

### Display of metadata

In search results, we always show the following document metadata if available:
* Document category
* Date
* Subjects
* Related citations

If the desired keyword(s) exist only in the document metadata (FR doc **Document ID** or **Title**, public link **Document ID** or **Title**, internal file **Title** or **Summary**, etc.), show that document metadata. This means:

* FR doc: **Document ID** (grey metadata) and **Title** (blue link)
* Public Links: **Document ID** (grey metadata) and **Title** (blue link)
* Internal Links: **Document ID** (grey metadata) and **Title** (blue link)
* Internal files: **Title** (blue link) and **Summary** (black text)

If the desired keyword(s) also exist in the extracted document text, show the **Document ID** and **Title** (grey metadata and blue link) AND:

* For all types of documents: if we have a relevant excerpt (headline) from the full-text content, display it in black text. (For internal files, this headline replaces the summary.)
  * The amount of text is configured via the variables `SEARCH_HEADLINE_MAX_WORDS`, `SEARCH_HEADLINE_MIN_WORDS`, and `SEARCH_HEADLINE_MAX_FRAGMENTS`. These correspond to MaxWords, MinWords, and MaxFragments as described in [12.3.4. Highlighting Results](https://www.postgresql.org/docs/current/textsearch-controls.html#TEXTSEARCH-HEADLINE).
  * Note that we show headlines from only the first 50k characters in a document, because otherwise search is really slow. If you imagine a plain document in 12 point font, 50k characters is about 10 pages. (This is configured via the `SEARCH_HEADLINE_TEXT_MAX` variable.)

We highlight matching keywords in bold in the document **Title** and **Summary** or **excerpt**. We could highlight them in the **Document ID** as well.

## Search result ranking

### Rank filtering

For background, see [Ranking Search Results in the Postgres docs](https://www.postgresql.org/docs/current/textsearch-controls.html#TEXTSEARCH-RANKING).

When Django directs Postgres to provide results for a query, each potential result for a query gets a ts_rank score. See the [definition of ts_rank](https://www.postgresql.org/docs/current/functions-textsearch.html): "Computes a score showing how well the vector matches the query."

A high score (0.1) means very relevant, while a low score (0.01) means not very relevant.

We have an environment variable that tells Postgres how to filter the results: should it only show fewer results that are most relevant, or should it show lots of results, including less relevant results at the end? A higher filter (like 0.1) mean show fewer results, and a lower filter (like 0.01) means show lots of results.

The rank filter value for each environment is in our parameter store: `BASIC_SEARCH_FILTER` and `QUOTED_SEARCH_FILTER`.

Rank filter is 0.05 in all environments, for both basic (not quoted) and phrase (quoted) search queries.

### Normalization

We're not yet using any of the Postgres document length normalization options.

### Weights

To make search faster, we create and automatically maintain a "vector_column" with a pre-processed version of each content item. We create the the pre-processed version using "weight" values for various parts of the metadata and content for an item, so that (for example) a word in the title of a document counts more toward relevance than a word in the body of a document.

[Context about decisions we made for weights (login required).](https://docs.google.com/document/d/1KIJRrv_7gGNvk5bAcZzTpgp4HB2O7oldGlsXSJGSMS8/edit)

Weights for documents:

* (FR doc) Document ID: A
* (Public link) Document ID: A
* (Internal file) Document ID: A
* (FR doc) Title: A
* (Public link) Title: A
* (Internal file) summary: B
* (Internal file) filename: C
* Date: C
* Subjects (full names, short names, and abbreviations): D
* Content: D

We may want to:

* Add FR docket numbers to weight A
* Bump subjects up to weight C
* Add related regulation and statute citations to weight C

Weights for regulation text sections:

* Section number: A
* Section title: A
* Part title: A
* Content: B

We may want to:

* Add subpart title to weight B
* Reduce part title to weight B
* Reduce content to weight C