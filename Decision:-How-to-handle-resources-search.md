| Thing | Info |
|-|-|
| Relevant features | [Full-text resources search](https://jiraent.cms.gov/browse/EREGCSC-1768) |
| Date started | 2024-04-11 |
| Date finished | |
| Decision status | Working on it |
| Summary of outcome |  |

## Background/context

Outside of the regulation text itself, CMCS policy staff need to find and reference Medicaid & CHIP policy information in a wide variety of materials that are hosted on many websites, including statute (uscode.house.gov; govinfo.gov; congress.gov), rules (federalregister.gov), subregulatory guidance and implementation resources (medicaid.gov), GAO reports (gao.gov), and other informational materials (cms.gov; hhs.gov). It can take a lot of experience and time to find what you need. People also sometimes use unreliable websites when they don't have experience with better options.

We're trying to reduce their burden by providing a "one stop shop" experience for Medicaid & CHIP policy information. We've already made a curated, annotated, cross-referenced list of about 2600 links to resources.

We need to improve our resources search system, because it is currently only meeting some user needs.

We have two technologies we can use for resources search, and each has significant benefits but significant limitations.

## Core questions

How do we provide a resources search experience that meets most of our user needs?

## What we know

### User needs

When searching guidance, rules, and other subregulatory or supplemental materials, policy researchers need relevant and comprehensive search results.

"Relevant" means: When a user enters a query and looks at the top results, those documents should be substantially related to the topic described in the query. Lower results should be moderately related to the query. In other words: if we have anything in our collection that answers their question or provides what they're looking for, it should be in the top results.

"Comprehensive" means: When a user enters a query, our search system returns results from across our entire collection of resources. Within our entire collection, the system looks for the query words in the entire document text. No documents in our collection are omitted from the search.

We don't have to provide a perfect search system. But before we change our search system, we need to be confident that the change makes it better for most users, most of the time.

Reference materials: [supplemental content search stories on Dovetail](https://macbis.dovetailapp.com/insights/eRegulations-supplemental-content-search-stories-5KvLPNlGX6G1uNZHwxzJvv), [some quotes about related needs](https://macbis.dovetailapp.com/tags/5HvSMfBjwHFGiQqYVJQt9B#v=ewAiAHEAIgA6ACIAIgB9AA), [comparison of results for recent searches](https://docs.google.com/spreadsheets/d/1SgJBPHSVCcPY29UCYztyGOOh7cS5T4muSgTvoP6xu68/edit#gid=941199007).

### In-house metadata search

Using Postgres search, we return results from our collection of document names and descriptions.

Pros:

* It produces highly relevant results for many organic searches.
* It reliably produces results from our complete index of documents.
* We are able to control the metadata that we're searching. For example, we have many links to extremely long PDFs of old Federal Register documents, which were scanned and may not even be OCRed. We hand-copied the descriptions for those documents into our database, and we index that metadata, so our search consistently returns those results when their descriptions match query keywords.

Cons:

* Many organic queries return zero or few results, even when we have documents with contents that contain the query keywords.
* Because search is limited to document metadata, not the text of the documents, this search is not comprehensive.
* This search frequently does not produce the results that our users are looking for.

### Search.gov full-text search

Search.gov tries to index the full text of our complete collection of document links.

Pros:

* It produces relevant results for many organic searches that produce 0 results with metadata search.
* The Search.gov team plans to eventually improve this tool.

Cons:

* Comprehensiveness issues:
   * Many organic queries return incomplete results, missing many documents with descriptions and contents that contain the query keywords.
   * It is not able to consistently index our entire collection of documents. About half of our documents seem to be missing from its results. This is a big problem because our users need comprehensive results.
   * **We don't fully understand why this is happening.** See "What we don't know" below for opportunities to learn more.
* Relevance issues:
   * It has a naive form of stemming that creates some irrelevant matches, such as "communications" for "community".
   * It indexes navigation menus for the Federal Register and other websites, so it produces a lot of irrelevant results if your query word happens to be in the navigation menu.
* The Search.gov team does not plan to do substantial work on this cherry-picked index tool this quarter. This cherry-picked list of URLs (across many websites) is a less-common use case for them than "search all of the pages within this one website".

### Organizational context

If we wanted to do something in-house with full-text search of resources, we would need to estimate the potential AWS costs of that work and review it with DSG before proceeding. DSG is not likely to approve any significant cost increases.

## What we don't know

About Search.gov:
* When search.gov indexes Medicaid.gov pages, why does Medicaid.gov often return a 403 error even for pages that work fine otherwise?
  * We're learning more about this on Wednesday.
* Why does search.gov not index many of the pages in the RSS feed that we send them?
  * We'll try a delete-and-reindex after we learn more about the 403 error issue.
* How long would it take for search.gov to improve the feature that we're using?

Our system:
* What would be the efforts and costs involved in an alternate option?
* What would be the maintenance and technical debt implications of a hybrid option?
  * Would this hybrid option make it harder for us to apply routine updates to Postgres, Django, Vue, or any of our other components?
  * If it doesn't end up working well for us, can we rip it out relatively easily and go back to our metadata-only search?

## Things we need to decide + options for them

How do we best meet our user needs?

These systems have complementary strengths and weaknesses. Theoretically, if you combine the results from both systems, you can get relevant and comprehensive results.

Could we produce an interim hybrid solution that would hold us over until search.gov modernizes its system?

## Decision



## Consequences