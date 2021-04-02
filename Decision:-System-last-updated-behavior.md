| Thing | Info |
|-|-|
| Relevant features |  |
| Date started |   |
| Date finished |   |
| Decision status |  d |
| Summary of outcome |   |

## Background/context

### Core question

A user wants the ability to discover how recently the regulations in the system have been updated.

 * Does this apply to both regulations and supplementary content?
 ** if both, which supplementary content?
 * Which regulation defines the single date? Some regulations may not be updated at the same time as others due to parser failures or lack of access to data.
 ** In this case is there an updated date per part?
 ** In this case do we prevent any from updating if one of them can't?
 * Where and how is this last updated date stored (needs answers to the above)

### What we know

Types of new content:

* New rules from the Federal Register
* Updates from the eCFR for reg content
* Subreg guidance content

Users want:

* One date for all reg text.
* Is this the latest reg text (incorporating the stuff that is effective), as of yesterday?
* When was the reg text last refreshed from a source that I trust?
* It is much less important to display last updated info for subreg guidance - people want to understand how that updating process happens, but the specific updated date is less important - we can consider this out of scope for this decision.

Technical info:

* eRegs makes an effort to parse new content from the Federal Register every day.
* We plan for eRegs to use eCFR instead.

Things we can do technically:

* Record last successfully-updated date for each part.
* We design something that makes sense, using that information.

### Tradeoffs


## Things we need to decide + options for them


## Consequences
