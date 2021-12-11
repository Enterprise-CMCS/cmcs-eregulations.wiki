Brief outline of eRegulations functionality as of December 2021.

## Meet fundamental expectations for web applications

* Site meets CMS accessibility requirements
* Site works or gracefully degrades on browsers CMS staff use
* Site is responsive for various sizes of screen CMS staff use
* Site has helpful pages for errors (404, 500, etc)
* There's a way for people using this to give us suggestions, report bugs, request demos, etc.
* There's an "about" page that provides concise explanations of how the information on the site is compiled and updated
* Mobile view works for reading regulation text (not full features)

## Regulation content that people read and trust

* Use content versions directly from eCFR, updated approximately once a day
* Display complete regulation content (including Federal Register citations, Authority, Scope, and Editorial Note information from the CFR)
* Footnotes, formulas, tables, and other pieces of special text are readable
* Nested paragraphs are indented
* Always tells you when the regulation content was last updated
* Always displays appropriate disclaimer about the content

## Usable navigation of parts, subparts, and sections

* Default view of regulation content is by subpart, with full part view as a fallback when needed (such as sections that aren't within a subpart)
* Within a part, you can jump to another section or another part
* In any content view, you can find out where you are by seeing location information (including both the part number and the part name)
* You can get more room to read regulation text by collapsing the table of contents sidebar
* Each paragraph can be independently referenced by an anchor link in the URL
* The regulation part homepage center column has a table of contents for the latest version, marked with the version/date of the content
* There's a way to copy the URL for any subpart, section, or paragraph (that's not just copying the URL bar)
* There's a way to copy the citation
* When you receive a link to a specific section or paragraph, the text you were linked to is highlighted (in an unobtrusive way)

*Working on currently or in next couple months:*
* *Enable reader to decide whether they want to see a section, subpart, or whole part at once*
* *There's a way to copy the text of section or paragraph with a click; when you paste that text into a document or email, it's plain un-styled text*

## Integration of supplemental content in context with regulations

* Display supplemental content (with a link, a title, a description, a category, and one or many section associations) adjacent to relevant regulation text
* Policy SMEs can write content in a structured way that the system can incorporate
* Categories of supplemental content have names, weight, and descriptions (captions)
* Automated lists of related rules and NPRMs for each part

*Working on currently or in next couple months:*
* *Display supplemental content associated with a specific section, not just at the subpart level*
* *Display related rules and NPRMs specific to the subpart*
* *Enable "reverse" path: readers can start their research with a piece of supplemental content, looking up the associated sections or subparts*

## Usable keyword search

* Global search is available from every page
* Literal keyword search returns relevant results
* Searching for a citation, such as 433.112, returns that section as a top result
* Keywords in search results are highlighted

*Working on currently or in next couple months:*
* *Search results include both plural and single versions of the terms entered*
* *Search results include synonyms of terms entered, defined by policy SMEs, including expansions of abbreviations and acronyms*

*Later:*
* *There's a way to filter search results by part*
* *Search box has type-ahead search suggestions*
* *Search results include both regulation text and supplemental content titles/descriptions*

## Helpful site homepage

* The homepage enables the reader to immediately jump to a part or section
* The homepage has customizable content areas (separate from the list of parts)
* The homepage displays a list of parts that are within eRegulations
* The homepage displays an automated list of recent Final Rules and Notices of Proposed Rulemaking affecting the in-scope parts

## Helpful and accurate cross-reference links

* In end-of-section citations, Federal Register citations link you to the Federal Register web page for that final rule

*Later:*
* *When regulation text says a reference to a piece of regulation that eRegulations contains, it links you to it within eRegulations (part, section number, and paragraph or subparagraph, like (a)(1)) - not considering ranges*
* *When regulation text says a reference to a piece of regulation that eRegulations does not contain, it links you to that piece of regulation in eCFR (just part and section number)*
* *There is a way to author arbitrary cross-reference data: a specific phrase in the reg content always matches to a specific link (for example, [Part B of title XI of the Act](https://uscode.house.gov/view.xhtml?path=/prelim@title42/chapter7/subchapter11/partB&edition=prelim), [section 1104 of the Affordable Care Act](https://www.hhs.gov/sites/default/files/ppacacon.pdf#page=56), [Office of the National Coordinator for Health IT](https://www.healthit.gov/topic/about-onc))*
* *There is a way to define custom cross-reference links to link key terms to the relevant definitions within the regulation text*

## Usable navigation of regulation lifecycle

* Ability to view a past version of a regulation *[May remove or adjust this if [eCFR's existing regulation history navigation and comparison functionality](https://www.ecfr.gov/reader-aids/using-ecfr/ecfr-changes-through-time) proves to be usable and effective for CMCS staff use]*

*Later:*
* *We tell the user when there is a final rule that has content that will become effective in the future for the part they're looking at*
* *We tell the user when there is a proposed change that would affect the part they're looking at (including a link to the NPRM)*
