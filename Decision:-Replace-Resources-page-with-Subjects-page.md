| Thing | Info |
|-|-|
| Relevant features | Resources page, internal documents, combined search |
| Date started | 2024-01-26 |
| Date finished | 2024-02-13, although still refining the order of stories |
| Decision status | Complete |
| Summary of outcome | We'll replace the resources page with the "Find by Subject" page and upgrade our combined search page to use our better search index. Then we'll build the minimum viable filter/sort options on the search page to enable removing the duplicate search feature from "Find by Subject". |

## Context

We have a page at /resources/ with the following features for policy research in public resources (supplemental content and Federal Register documents):

* Text that explains what we mean by "resources"
* View all public items
* Keyword search (metadata only)
* Filter by related title, part, subpart, or section
* Filter by category or subcategory
* Download CSV of results (all items or filtered results)
* Sort by newest or oldest (or relevance for keyword searches)
* Apply multiple filters, such as searching by keyword within a category

[Summary of user research about the Resources page from June 2023](https://macbis.dovetail.com/insights/Research-findings-on-the-Resources-Page-2702dl8ygcZuGdGO5LAmhm) (requires login).

## Core questions

We want to remove this Resources page and replace it with our "Find Policy Documents" page (aka our subjects page), while providing improved relevance and filters in our site-wide search ("combined search"). What do we need to do before we can remove the Resources page?

## What we know

According to our analytics, our users rarely search using the resources page. Instead, they use our "combined search" page (available from the top-right search box). This lack of use may be partly because the resources page has a vague name.

We believe that offering a way to navigate by subject ("Find Policy Documents" page) and a better search experience (in the existing "combined search" page) will be more helpful than continuing to offer this page.

We know we need to offer a "Find Policy Documents" page that does not require logging in, and we need to link it from the navigation header.

### Value of features and whether we're replacing them

#### Text that explains what we mean by "resources"

We may want to offer a context statement on the "Find Policy Documents" page.

#### View all public items

This is probably not important. When we did some [user research about our homepage](https://macbis.dovetail.com/insights/People-preferred-the-new-homepage-design-over-the-current-design-5hkD9UwIBG0oH3DISEiFmc), people tended to not find the "recent" sections very helpful (although they didn't mind them).

#### Keyword search (metadata only)

We will offer much better keyword search via the revised "combined search" page.

#### Filter by related title, part, subpart, or section

This is not as useful as we expected it to be. We'd like to offer a way to filter by title and part in our revised "combined search" page, although lower priority than other filters.

Rebecca said: "Every once in a while I use the part filter because, for example, something like 'application' could span a lot of areas, and I was looking for it specifically for eligibility, so I wanted to narrow it down. I rarely use subpart or section."

The "search these resources" button (on regulation subpart sidebars) relies on this feature (including the subpart and section filters), but we're removing that button.

#### Filter by category or subcategory

We are planning to offer filter by category on the revised "combined search" page. We can include filter by subcategory if needed.

#### Download CSV of results (all items or filtered results)

Britta uses it (see [[Export data in JSON, RSS, CSV]]) but is okay with rebuilding it later.

#### Sort by newest or oldest (or relevance for keyword searches)

We are planning to offer this on the revised "combined search" page.

#### Apply multiple filters, such as searching by keyword within a category

We are planning to offer this on the revised "combined search" page.

### What we don't know

We haven't asked our users (for example, using our CMS Slack channel) if any of them use the resources page for a particular reason.

We don't have an analytics report that could easily tell us whether people use the filters without searching, although we might be able to make one.

## Decision

**To remove the resources page, the minimum steps are:**

1. Remove "Search These Resources" button - [EREGCSC-2506](https://jiraent.cms.gov/browse/EREGCSC-2506)
1. Remove the "View More Changes" buttons on the homepage (under the "Recent Subregulatory Guidance" and "Recent Rules" tabs) - [EREGCSC-2519](https://jiraent.cms.gov/browse/EREGCSC-2519)
1. Make the "Find Policy Documents" page available while logged out - [EREGCSC-2499](https://jiraent.cms.gov/browse/EREGCSC-2499)
1. Update the navigation header to link to the "Find Policy Documents" page - [EREGCSC-2520](https://jiraent.cms.gov/browse/EREGCSC-2520)
1. If needed, update the path for the "Find Policy Documents" page - [EREGCSC-2536](https://jiraent.cms.gov/browse/EREGCSC-2536)
1. Redirect the resources page path (/resources/) to the new path - [TBD]
1. Remove the resources page code - [TBD]

We expect removing the resources page to:

* Ease the path to upgrading from Vue 2 to Vue 3 - [EREGCSC-1765](https://jiraent.cms.gov/browse/EREGCSC-1765)
* Make it easier to refactor our resource models, after we get LocalStack in place - [EREGCSC-1943](https://jiraent.cms.gov/browse/EREGCSC-1943)

**To build a basic "combined search" experience, we need these steps (some can be done in parallel with each other):**

1. Complete our indexing of all public items (other than very large PDFs and anything that refuses to be scraped) - [EREGCSC-2445](https://jiraent.cms.gov/browse/EREGCSC-2445)
1. [Spike] Identify whether `content-search` API is missing any features provided by `resources` API [underlying decision required about how to structure public resources vs internal resources]
1. Decide whether we're sticking with two columns or going to one column on "combined search" - [EREGCSC-2446](https://jiraent.cms.gov/browse/EREGCSC-2446)
1. On the current two-column "combined search" page, show full-text results from our Postgres index for supplemental content and FR docs (remove the search.gov results) - [EREGCSC-2538](https://jiraent.cms.gov/browse/EREGCSC-2538)
1. Refactor our resource models (or at least make decisions about what we want to do) - [EREGCSC-1943](https://jiraent.cms.gov/browse/EREGCSC-1943)
1. On the current two-column "combined search" page, condense display of citations - [EREGCSC-2405](https://jiraent.cms.gov/browse/EREGCSC-2405)
1. On the current two-column "combined search" page, enable showing internal results in "resources" column if logged in - [TBD]
1. Convert existing two-column "combined search" page to one column [TBD]
1. On the current two-column "combined search" page, enable showing subject tags on items in results (after we make the "Find Policy Documents" page available while logged out) - [TBD]
1. Add filter by subject to "combined search" page - [TBD]
1. Update "Find Policy Documents" pages to lead to "combined search" experience for search results - [TBD]
    * Remove search from sidebar
    * Add search to subject pages
1. Retire search.gov integration code and parameters [TBD]

**Can be delayed, but will be needed for sustainability:**

1. Auto-index new public items - [TBD]
1. Auto-index new internal items - [EREGCSC-2255](https://jiraent.cms.gov/browse/EREGCSC-2255)

**To replace useful functionality from the resources page, we should:**

1. Make "find by subject" consistent with combined search [EREGCSC-2305](https://jiraent.cms.gov/browse/EREGCSC-2305)
1. On "Find Policy Documents" pages, build filter-by-category for both internal and public categories - [EREGCSC-2352](https://jiraent.cms.gov/browse/EREGCSC-2352)
1. Add filter by category to "combined search" page - [TBD]
1. Enable pagination for results in "Find Policy Documents" pages - [EREGCSC-2403](https://jiraent.cms.gov/browse/EREGCSC-2403)
1. Consider adding explanatory text to the "Find Policy Documents" homepage - [TBD]
1. Add "sort by" newest/oldest/relevance in "combined search" page - [TBD]

**Probably important:**
1. Filter by group/division on subject pages - [Design story is EREGCSC-2515](https://jiraent.cms.gov/browse/EREGCSC-2515)
1. Filter by group/division on combined search results

**Nice to have:**

1. Plan how we'd incorporate filter by title/part into "combined search" (this could cover regulations, internal resources, and public resources) - [TBD]
1. Figure out what a revised "Download CSV" button would do if we built it for the "combined search" page (would it include metadata from regulation and internal resource results?) - [TBD]

## Consequences

The current resource page allows displaying a list of all items in X category (or all items sorted by newest), without providing a query term. Our new designs don't have this. We don't think we need this. We feel confident we can design and build this if we need it.