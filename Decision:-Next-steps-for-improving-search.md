| Thing | Info |
|-|-|
| Relevant features | Search |
| Date started | 2022-04-04 |
| Date finished | sometime later |
| Decision status | done |
| Summary of outcome | We're sticking with Postgres |

## Background/context

Our current regulations search feature is very basic, and our users expect a lot more than that to help with their research.

## Core questions

How should we support the more sophisticated types of searches that our users need to do?

## What we know

### Helpful things about current search system

* Results are granular at the level of a regulation section, which makes sense to our audience.
* Search query keywords are highlighted in bold on the results page, which is helpful for quickly deciding which result to click on.
* Searching for a regulation section citation number (like 433.112) reliably brings up that section as the first result, which is what people expect.

### Functionality that we need

For users:

* **Quoted phrases** / phrase matching: when I search for a quoted phrase (such as "State Medicaid Manual"), the results feature sections that match that specific phrase.
* **Plurals** (stemming): when I search for terms that have equivalent meaning to me in singular or plural form (such as "person" and "persons"), search results include sections that have terms in both of those forms.
* **Verb tenses** (stemming): when I search for terms that have equivalent meaning to me in different forms of the verb (such as "assess" and "assessed"), search results include sections that have terms in all of those forms.
* **Search by part**: when I search for a term, I want to be able to restrict my search results to a specific part of the regulations.
* **Search supplemental content** (by keyword and/or citation): I want to be able to search supplemental content by keyword (document name and title) or citation (search for a section number and see the associated content) or both (search for a section number and a keyword, expecting a keyword search that is filtered to items associated with that section). See [Supplemental content search stories](https://dovetailapp.com/stories/eRegulations-supplemental-content-search-stories-5KvLPNlGX6G1uNZHwxzJvv).

For the team:

* Log search terms so that we can analyze them to improve the system

_Note: as of 2022-11-17, we have all those things!_

### Related need: thesaurus

In research, our users have described the frustration of searching for a term they use frequently that does not match the term for that concept in the regulations.

We want to help our users navigate common synonyms and abbreviations. This does not need to happen within the search engine itself. For example, we could compile a thesaurus by hand and use it to suggest alternate search queries.

[[https://github.com/CMSgov/cmcs-eregulations/wiki/screenshots/search-thesaurus.png]]

_Note: as of 2022-11-17, we made this, and it works!_

## Things we need to decide + options for them

What technology should we use? What do we need to do to support these use cases?

Related stories: ["Search Results" Epic in JIRA](https://jiraent.cms.gov/browse/EREGCSC-1138).

### Option: Existing Postgres full text search on AWS RDS

We already have this in place. See [Django full text search documentation](https://docs.djangoproject.com/en/4.1/ref/contrib/postgres/search/) + [PostgreSQL textsearch documentation](https://www.postgresql.org/docs/current/textsearch.html).

In April 2022, we were trying to figure out if Postgres full text search on AWS RDS would be sufficient for our needs, since we believed it would be the most efficient option.

In August 2022, we said:

> We have fully embraced the built-in search functionality that Postgres offers. The [Postgres documentation](https://www.postgresql.org/docs/current/textsearch-controls.html) is good at explaining how the text search works. I would highly recommend reading through it (and even running the queries locally) to understand how search and lexeme parsing works.  When implementing search we did make one kind of unobvious/arbitrary choice to use ts_rank for unquoted queries and ts_rank_cd for quoted queries. The differences are not super clear, but they are described on the documentation page linked above. 

#### Update 2022-11-17

Pros:

* Already have it in place!
* It supports the "functionality that we need" list above.
* We can customize the algorithm, such as applying regular expressions to parse out elements of queries, and weighting various aspects in various ways.

Cons:

* The [custom dictionary and synonym features](https://www.postgresql.org/docs/current/textsearch-dictionaries.html) would be great for us, but AWS RDS doesn't enable using them.
* Algorithm is kind of opaque. We have some [relevancy challenges](https://docs.google.com/document/d/1N9E1ufdsipdE8FybBFzZhQ-VMeDUYccG8io_HxRESV8/edit#), including for queries special to our content: citations (`45 CFR 156`; `447.31(b)`; `447 Subpart C`; `1903(a)`, `76 FR 21949`).

Notes:

* Want to figure out how to get additional boolean options. We have AND and phrase search, but our users have also asked for OR, and NOT would be helpful too.

### Option: Amazon OpenSearch

We did some research into this. [Documentation](https://aws.amazon.com/opensearch-service/).

Pros:

* Fancy

Cons:

* Complicated to set up
* Expensive

### Option: Running database off an EC2 instance

Pros:

* Could maybe work around the constraints of AWS RDS

Cons:

* Annoying to maintain
* More expensive for CMS; when we inquired with our CMS partners about setting this up, they asked if we had investigated search.gov and other less-expensive options

### Option: Search.gov

_Updated 2022-11-17_

Pros:

* We wouldn't have to maintain everything ourselves.
* Our current tech lead is very familiar with this tool.
* Free to CMS.

Cons:

* We've worked with them on this some, but it's been difficult to get it fully working.

Notes:

* It typically relies on the site being indexable by Bing, but we don't want the site to be fully indexable until it's fully public. It also has another non-Bing option that we may be able to use.

[See additional notes here.](https://docs.google.com/document/d/1dMTzw4voZtK_5yBz_GRus0ZKr8bfmO2SL3l8fpsxKyQ/edit#)

## Decision

TBD
