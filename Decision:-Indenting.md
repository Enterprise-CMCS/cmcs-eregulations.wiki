DRAFT

| Thing | Info |
|-|-|
| Relevant features | Content view |
| Date started | 2021-04-12 |
| Date finished |  |
| Decision status | Done, unless we get new info in user research that makes us want to revisit this |
| Summary of outcome | Match the lack of nested paragraph indents in classic eCFR and book |

## Background/context

Reg text is structured into citable paragraphs that contain sub-paragraphs. For example, paragraph (a) can contain paragraphs 1-5, and paragraph 5 can include paragraphs i-iii.

***

Classic eCFR does not nest indents for paragraphs (every paragraph has the same hanging indent), which matches the paper books:

[[https://github.com/CMSgov/cmcs-eregulations/wiki/screenshots/paragraphs-eCFR.png]]

***

Beta eCFR has large indents:

[[https://github.com/CMSgov/cmcs-eregulations/wiki/screenshots/paragraphs-beta-eCFR.png]]

***

Cornell LII has small indents:

[[https://github.com/CMSgov/cmcs-eregulations/wiki/screenshots/paragraphs-Cornell.png]]

***

### Core questions

What kind of indenting do we want to provide?

What's the right balance between readability and accuracy?

### What we know

#### Technical info

The reg text XML does not provide specific information about how to indent - it just provides what you see on classic eCFR (lists of paragraphs).

Tools that provide indents need to interpret them and display their interpretations.

Any automated interpretation can have errors and inconsistencies.

#### User needs

Experienced reg readers are likely to be accustomed to reading the formatting on classic eCFR and the book. For example, our domain SME does not like the large indents in beta eCFR.

Newer reg readers can find it confusing to read the nested paragraphs without the indents as a hint about structure.

People can arrive at interpretation errors if they don't understand the nesting, especially when skimming the text.

A lot of CMCS staff use classic eCFR, and some use Cornell LII. So far, nobody has mentioned using beta eCFR.

## Things we need to decide + options for them

What kind of indenting do we want to provide? None, small, large, or something else?

Currently we are matching eCFR and the book (no indents). This reduces our risk of errors and is likely to increase trust with key users (experienced reg readers). We may later try to figure out how to provide some assistance to reg learners as well.

## Consequences

Newer reg readers may get confused more often.