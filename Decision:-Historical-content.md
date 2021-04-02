_[DRAFT, working out the template]_

| Thing | Info |
|-|-|
| Relevant features | [Timeline](https://github.com/CMSgov/cmcs-eregulations/wiki/Feature%3A-timeline) |
| Date started | 2021-03-05 |
| Date finished |  |
| Decision status | In progress. Context: This is somewhat of a later thing. It's ok to work with the as-is stuff for now, it's just not automatable. |
| Summary of outcome | No interpreting rules from Federal Register. Source info for current: eCFR dailies. Source for historical: use as much detailed historical data as eCFR gives us, then fill in the past as much as can with the annual data from GPO. |

## Background/context

### Core question

What levels or kinds of information should we use for historical and current regs display?

What is our source of information?

### What we know

Currently we use GPO GovInfo.gov (Federal Register) for annual data and pull in Federal Register notices for updates (using Federal Register API). Alternative is eCFR API.

Reg content that is available to us to use (in machine-read format):

* The GPO produces annual published versions of the regs for several years back. According to the GPO, these are the official versions.
* eCFR publishes somewhat recent granular (monthly-ish) versions. Not formally designated official. But these versions match what people expect from eCFR (because it is eCFR), so they are sufficient for everyday CMCS use.
* The eRegs open source repositories have some code for rule-by-rule parsing of Federal Register notices. This can produce versions at a day-by-day level of granularity. It’s inherently unreliable because the rules in the Federal Register are written by people and made to be read by people. People are naturally inconsistent in how they write these, so the automated parser creates approximate but inaccurate results. To produce reasonably accurate versions, a person would need to check and fix every parsed rule. Not usable in production.
* The GPO produces detailed meta information for rules (including dates published, names, etc)

### Tradeoffs

People's needs:

* All users of current content need daily updates for current content.
* Policy owners need eRegs to prioritize accuracy and reliability, to reduce misinterpretations, even if it's less detailed.
* In general, many CMCS readers are likely to find any form of history view helpful, because there's no reasonable way to do that with current tools. But they'd prefer as granular as possible.

Current understanding of tradeoffs between maintenance needs and user goals:

* For the basic version of things, we want to prioritize automated relatively-low-maintenance regs content parsing, to enable eRegs to work reliably for core user needs even if it has a skeleton crew.
* We can also plan for enhancements that would deliver even more value to readers and be higher-maintenance, but that's second.

### Other notes

Current eRegs has an issue where if a final rule is published but not effective, it’ll use that future effective version as the default view.

## Things we need to decide + options for them

### What do we display for historical versions?

**Option #1**: Annual historical versions.

In practice, that would mean displaying the official content published in 2016, 2017, 2018, and the diffs between those years.

Can we figure out what date something was changed, so we can have the drop-down where you pick the specific date to display effective as of? We can say “here’s the final rule that was official in 2001, and here are the final rules that were published between 2000 and 2001”. We can’t say “this was the exact thing that was effective on x”.

It’s probably the right tradeoff to show the accurate annual changes even though they’re less specific — they’re more accurate and easier as a first iteration (not trying to do the granular diffs).

We can add in the available monthly-ish versions from eCFR for more recent versions.

### What do we display for the current/latest content?

**Option #1**: The current official published version is 2019. 2020 will come out in a month. That’s the only official version.

**Option #2**: Match eCFR’s recency and accuracy, by using eCFR data. CMCS people are used to eCFR.

## Action items for moving forward

## Outcome (decision)

So far we're thinking Option #1 for historical info and Option #2 for current info.

### What source(s) of data do we use for current content?

Annual versions are not enough.

**Option #1**: eCFR

Our users already use and trust eCFR are a source of truth for their research.

We can pull daily current content from eCFR and we expect it would work reliably. For example, today's content from eCFR for part 433: https://ecfr.federalregister.gov/api/versioner/v1/full/2020-05-02/title-42.xml?part=433

We expect this would continue to be the same format in the future, even if/when the GPO replaces classic eCFR with beta eCFR.

**Option #2**: GPO annual data + Federal Register rules

We could say: "eRegs pulls annual reg data from GPO, and then it parses changes from Federal Register rules for daily updates."

We believe our users would not feel confident that the regs they're using for their research are the correct regs. (For good reason, because it can have errors.)

## Consequences

We would need to implement historical timeline in a somewhat different way than the prototypes we tested.

We would need to figure out how to add explanations for readers for reading the historical timeline.