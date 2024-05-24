_For reference for the team._

### Federal Register items vs "supplemental content" items

We have two kinds of items in our database:

* **Federal Register documents**
  * Our system automatically pulls in new documents via the FederalRegister.gov API, including automatically populating the "locations" list (associated sections and subparts). New documents are automatically marked "approved", since the parser does a good job at importing accurate info for new documents.
    * By default, we only pull in documents that are marked in the FR doc metadata as associated with our parts in scope. So, for example, if a FR doc is only related to 42 CFR 413, we won't pull it in, since that's not a part in our scope. (See "Configuration of subpart and section info" below for more details.)
  * We also use the FR API information to automatically associate new documents with any existing "group" of related documents (such as associating a Final Rule with its NPRM).
    * Our system uses each document's docket number to automatically group related items together, although the RIN could serve this function as well.
    * Our admin panel allows us to customize the grouping, because sometimes the FR has clerical errors that prevent automatic grouping. Older documents are also less consistent about docket numbers - some have no docket number - so we need to manually group those documents.
  * The FR API includes most CMS FR documents from present to 1994. Many of its records for items in the 1990s are incomplete, so we manually corrected them in our database, such as by adding missing locations. We also corrected a lot of the "groups" by hand.
  * We manually entered all the documents in our database dated before 1994, including locations.
* **Supplemental content documents**
  * This includes all documents except FR documents: links to related statutes, subregulatory guidance, technical assistance documents, etc.
  * We enter all of this information by hand. SMEs add the locations by hand, based on their professional judgment, using our [criteria whitepaper](https://docs.google.com/document/d/1G7uEO10pU7IUBudhcroZzi-tS6hsTR5t/edit) as a guide (also linked on the live site for reader review).

### Caching

When you view a regulation page on eRegulations, the website "caches" the supplemental content for that page - in other words, it saves a copy of the list in a tiny file on your computer (as part of a hidden browser storage folder). That tiny cache file expires (gets automatically deleted) when it's 8 hours old, so people should see fresh data at least once a day.

How to bypass the cache:
* You can open an incognito window to see new material: Ctrl-Shift-N (Windows) or Command-Shift-N (mac OS) in Chrome or Edge.
* You can go to our cache-clearing tool (add /cache/ to the end of our URL, like this: `https://example.com/cache/`), scroll to the end, and choose "delete all cache items".

Pros: 

* If you view a page and then refresh it or load it again in a little while, the supplemental content loads instantly. This is intended to be a good experience for users doing research, especially anyone on a slower internet connection.

Cons:

* When a SME views a regulation page, then tags a piece of supplemental content intended to show up in the supplemental content list for that page, and then views the page again a minute later, it'll show the old version from the cache.
* A user doing research may not see brand-new links until their next work day.

It is easy for the devs to adjust the length of time for caching, for example to change it from 8 hours to 1 hour or 1 day.

### Category structure

You can assign an item to a **category**, **subcategory**, or **neither**. If you assign it to neither, it won't show up on the site sidebars.

On the site sidebars, categories can display a list of subcategories **or** a list of items. For example, the category "Subregulatory Guidance" only shows subcategories, while the category "Reports to Congress" only shows items.

If a category contains a mix of items and subcategories, the category will **only show the subcategories**. The items won't show up. For example, if you categorize an item as directly belonging to "Subregulatory Guidance" even though that category contains subcategories, that item won't show up on the site. To get them to show up, put them into a relevant subcategory.

Subcategories contain items. (We have the option to have sub-sub-categories, but we haven't made any so far. If we did, subcategories would have the same pattern: they could only contain sub-sub-categories **or** items.)

### Category hierarchy

The top-level categories and subregulatory guidance subcategories should be arranged in order of authoritativeness.

By default, content items are sorted by most recent first for all items with dates, then items without dates in alphanumeric order. (For an example of alphanumeric order, see [call numbers in a library](https://lib.arizona.edu/call-number-tutorial).) Federal Register documents have a special "grouped" ordering, to help people find related rules.

We add and update categories as we work on the content; the following list is an example.

* Statutes
* Federal Register Documents (groups of documents, sorted in date order by the most-recently-published document that each group contains)
* Related Regulations
* Subregulatory Guidance
  * State Medicaid Director Letter (SMDL)
  * State Health Official Letter (SHO)
  * CMCS Informational Bulletin (CIB)
  * Frequently Asked Questions (FAQs)
  * State Medicaid Manual (SMM)
* Implementation Resources
  * State Plan Amendment Resources
  * Technical Assistance for States
  * Templates
  * Toolkits
  * Waiver Resources
  * Other Resources

### Configuration of categories and subcategories

Our admin panel enables team members to:

* Create, rename, and delete categories and subcategories
* Associate a subcategory with a parent category
* Add text descriptions for categories, to be displayed under the category name (subcategories don't display descriptions)
* Determine the placement of a category or subcategory in the list, by giving it a numerical value for its order (for example, a category with a weight of "1" would show up first in the list, and a category with a weight of "1000" would show up last)

### Creation of subpart and section info

Approximately once a day, our parser fetches data from eCFR. At that time, our system reads the structure of sections and subparts from eCFR, and it makes that information available to the rest of the system in a convenient format (posts it to a supplemental content endpoint).

The system adds all of the subparts to the subpart menu of the admin panel, and it adds all of the sections to the section menu. For all sections that belong to a subpart, it updates each section to be associated with its subpart. Sections that don’t belong to a subpart (such as 42 CFR 431.1 and 42 CFR 433.1) are not tagged with a subpart. If it finds that a section or subpart already exists and is correct, it skips over it.

If there are sections or subparts in the admin panel that didn’t exist in the eCFR data, they remain in the admin panel (they are skipped, not modified). This typically happens if people had added sections with typos, or if there are old sections that aren't in the latest version of the regulations.

#### Configuration of subpart and section info

Under "Parser Configuration", we can add parts from any title and declare whether the parser should do one or more of these things with that part:

* Upload the regulation text (so that the part displays in our Table of Contents, people can read it within eRegulations, etc.)
* Upload "locations" (add the subpart and section info to our admin panel, allowing us to associate documents with those locations)
* Upload FR docs (fetch Federal Register rules related to that part and put them into our resources database)

### Supplemental content item structure

Each item has an item ID and some combination of the following aspects (all are optional):

* Date [can be year, year + month, or year + month + day, such as "2021-10-18"]
* Name [identifier, such as "SHO # 21-005"]
* Description [usually a document title, such as "Re: Medicaid Eligibility for COFA Migrants"]
* Category [such as "State Health Official (SHO) Letter"]
* URL [such as "https://www.medicaid.gov/federal-policy-guidance/downloads/sho21005.pdf"]
* Locations [section or subpart info, such as "42 435.4", "42 435.907", etc.]

We currently allow multiple items to have the same URL. We also allow items to be saved without a URL. We may need to enforce that items have unique URLs.

### Index of documents

We have an index of all resources in RSS feed format, including supplemental content and FR rules. To see it, add /latest/feed/ to the end of our URL, like this: `https://example.com/latest/feed/`). This is a machine-readable format that we use in our search system.

### Data cleanup

Data is easier to process and search if it's tidy.

Manual QA:

* Download as spreadsheet, sort A-Z and Z-A by each of the various columns, see if anything is missing or inconsistent.
* Are there any "null"s that shouldn't be nulls?
* Run it through a broken link checker - are there any broken links?
* Are there any HTTP links? All links should be HTTPS.
* Check for links to non-.gov websites. Is it a legitimate government website or publication? For example, is it an official CMS sites that are run by contractors, such as [PASRR Technical Assistance Center](https://www.pasrrassist.org/) or [ResDAC](https://resdac.org/)?

We've manually removed:

* Duplicate items (multiple items with the same URL)
* Hidden Unicode control characters
* Newlines
* Double spaces

We may still need to systematically re-process:

* Curly quotes
* Curly apostrophes `’`
* Em dashes and en dashes `—` (may also need to make sure they have spaces around them, to ensure searchability)
* Copyright and registered trademark symbols `®`
* Section symbols