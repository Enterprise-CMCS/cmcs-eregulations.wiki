Purpose: Describe how resources work and how they are used on the website, for reference for developers and designers. This document focuses on explaining the structure of resources data and how the data gets into the system.

In eRegs, resources generally represent **a document** and **metadata about that document**.

## Types of resources

### Public links

This includes all public documents except Federal Register documents, such as links to related statutes (typically on house.uscode.gov), subregulatory guidance (such as on medicaid.gov and cms.gov), technical assistance documents, and many other kinds of links, mostly to PDFs and HTML pages on government websites.

SMEs enter all of this information by hand in the admin panel. For determining how to associate related regulation citations, they use our [criteria whitepaper (team link)](https://docs.google.com/document/d/1GF4N12M0J_ijUgSzHra-qy4qAq9MPuUs/edit#heading=h.ytkcpymlr85f) as a guide.

### Federal Register links

#### Documents from 1994 to present

Our system automatically pulls in new documents via the FederalRegister.gov API, including automatically populating the regulation citations list (associated sections and subparts). New documents are automatically marked "approved", since the parser does a good job at importing accurate info for new documents.

By default, we only pull in documents that are marked in the FR doc metadata as associated with our parts in scope. So, for example, if a FR doc is only related to 42 CFR 413, we won't pull it in, since that's not a part in our scope. (See "Configuration of subpart and section info" below for more details.)

Our system groups FR documents as described in [[Federal Register link grouping]].

The FR API includes most Medicaid-and-CHIP-related FR documents from 1994 to the present. Many of its records for items in the 1990s are incomplete, so we manually correct them in our database, such as by adding missing citations. We also correct groups by hand as needed.

#### Documents from before 1994

We manually enter relevant FR documents before 1994, including citations. See the [[new regulation part checklist|New-regulation-part-checklist]] for details on how this data entry process works.

### Internal links

These documents are links to CMCS destinations such as Box and SharePoint. Only logged-in users can see the links, but authentication to see the actual content is managed by those external systems. These links are entered by hand.

### Internal files

These uploaded files are entered by hand in the admin panel. Only logged-in users can see them.

## Structure and content of resources

### Shared fields across all resources

Each resource item can have the following fields:
- **URL or File Upload** – The answer to "how do I see the document?"
    - For public items this is an external URL, such as a page on cms.gov
    - For internal items this can be:
        - An uploaded file
        - An internal URL, such as a page on CMS Sharepoint
- **Document ID** – The answer to "what’s the unique identifier for citing that document, if it has one?" Examples:
    - SMDL number
    - Federal Register citation number
    - State Medicaid Manual section number
    - Sometimes we use this for supplemental info about the document, such as the name of the manual it comes from
- **Title** – The answer to "what’s this document called?"
    - Typically the official title of the document
    - Sometimes the official title is terse and vague, so we may add a brief summary to the description as well
    - A document's official title may be extremely long and rarely used, so the description may be a common name used among CMCS staff
    - Some documents don't have official titles, so the title may be written by the person adding the resource, or it may be the filename if it is an uploaded document
    - *We could add the “Summary” field to FR docs & public links. This would enable us to distinguish between official titles and handwritten information.*
- **Document Date** – The answer to "when is this document from?"
    - This can be:
            - Year (2021)
            - Year + month (2021-10)
            - Year + month + day (2021-10-18)
    - For public documents, this is typically the publication date or last-updated date
    - We leave this blank if unknown or not applicable
    - For internal documents, we expect this to be the created or published date. Examples:
        - Email: date the email was sent (or the send date of the most recent email, if it’s a saved chain of emails)
        - Training: date when the training was given for the first time
        - SOP: date of creation or last major revision
        - Internal memo: date of creation or last major revision
- **Category** (and **Subcategory**) – The answer to "what kind of document is that?" A document category can hold public items or internal items; it cannot contain both kinds of items. An item can only have one category or subcategory. Examples:
    - Public document category: Subregulatory Guidance
        - Public document subcategory: State Medicaid Director Letters
    - Internal document category: OGC Opinions
        - Internal document subcategory: OGC Informal Guidance
    - *Example edge case: Some ARA Memos are public and some are not. We have a public subcategory for “Associate Regional Administrator (ARA) Memo” and an internal category for “Memos/Letters to States”.*
    - See [[Categorizing resources]] for more details.
- **Subjects** – Creates the answer to "if I'm trying to look up information about a subject, what documents should I see?" Hand-curated. You can add as many as you want. Examples:
    - Dentures
    - COVID-19
    - Sufficiency
    - See our [[Categorizing resources]] for more details.
- **Regulation citations** – Creates the answer to "when I’m looking at a regulation section or subpart, what documents should I see for reference?"
    - For Federal Register links, this is automatically generated – it’s the list of sections that the document changed (or proposed to change)
    - For other documents, this information is hand-curated
    - See the [[Population of regulation citations page|Population-of-regulation-citations]] for more details
- **Statute citations** – The answer to "what statute section or paragraph is closely tied to this document, if any?"
    - This is most important for documents not closely tied to any regulations.
    - This is hand-curated.
- **Editor notes** – While the contents of this field are not displayed outside the admin panel, it can be useful to provide information for other editors
- **Document Status** – A checkbox for whether the document is approved for display on eRegulations
- **Extracted text** - Plain text copy of the document

We can automatically detect:
- **File type** – Such as web page, PDF, Word doc, Outlook message, etc.
- **File size**

### Fields we track automatically but don’t share

Django defaults to logging admin panel actions. This data hasn’t been important to us, so we haven’t tried to preserve it, so it’s missing for lots of older documents due to data migrations, restores from backup, etc. We also haven’t expanded the specificity of what is logged when a document changes, but we could.

- **Actions** include:
    - Add (create) item
    - Update item, which can be:
        - Change the information in a field
        - Upload a new version of a file
    - Delete item
- **Date and time of the action**
- **User who did the action**

### Special fields for Federal Register documents

- **Docket Number** – This comes from the document. Automated, corrected by hand as needed. See [[Federal Register docket number structure|Federal-Register-docket-number-structure]] for more details.
- **Document Groups** – We automatically generate the initial piece of information, using the docket number prefixes, to group together documents that impacted each other. We correct, and can expand, this by hand as needed. See our [[Federal Register link grouping]] for more details.
- **Document Number** – This comes from the document. Automated, corrected by hand as needed.
- **Action type**: NPRM, Final, or RFI. Automated, corrected by hand as needed. All of these documents belong to the category “Proposed and Final Rules”, but we use this additional detail as a special kind of subcategory.
    - **Correction or withdrawal** – Checkboxes – not automated, we edit these by hand as needed.

### Special fields for internal documents

- **Summary**, which enables providing additional context because many internal documents have titles that are vague or terse.
    - *We could add “Summary” to FR docs & supplemental content. This would enable us to distinguish between official titles and handwritten information.*
- **Document visibility**, which answers what **Division** a user needs to be associated with to see the document. A Division belongs to a **Group**. *[Not yet active as of August 2024.]*

## Display of resources

### Homepage

The eRegs homepage loads the three most recent Subregulatory Guidance and Federal Register documents and displays them in separate tabs.

Documents in the Recent Subregulatory Guidance section display with their subcategory, date and identifier if present, and title.

![image](https://github.com/user-attachments/assets/bb4b14f5-4caf-4e13-b8ed-d12dea5d0f08)

Recent Rules display with their Action Type, date and citation number, and title.

![image](https://github.com/user-attachments/assets/58c0e4f8-3105-4dd2-a98d-34622c8ceec2)

### Regulation sidebars

Regulation sidebars display each designated category, or category that contains subcategories, set to display with that citation. Usually this means the category or subcategory has a document related to that citation, unless the category is set to show even if it is empty. 

![image](https://github.com/user-attachments/assets/2dec2d17-fdc5-4ce4-a9f1-441f9912af42)

Subcategories display first, followed by items that are not in a subcategory. Federal Register links are displayed in groups, as described in [[Federal Register link grouping]]. Categories and subcategories are collapsed by default, and expand when clicked to show resources in them.

![image](https://github.com/user-attachments/assets/c1d12c2a-4800-4c3d-ad64-44ce8ebe340e)

Individual items display with bold dates and identifiers. This gives a bigger click target to items that don’t have, or don’t display, a title. We haven’t yet displayed file type icons for public resources, but will do that soon. Resources that link to a URL outside of eRegs have an external link icon.

![image](https://github.com/user-attachments/assets/0531143b-3f91-4684-a867-b60bda9b1072)

If a user is signed in to eRegs, the sidebar resources are grouped by Public (resources associated with a citation that anyone on eRegs can access) and Internal (resources that the signed in user can access). Once authentication and document visibility are available to all relevant users, we will make a separate page to document those features.

![image](https://github.com/user-attachments/assets/70d06226-dd32-48dd-9952-c6d6cd2d074b)

### Search results and subject pages

Search result and subject pages display additional metadata about each resource when it is available: whether it is public or internal, a link for each subject associated with a resource, and a link for each regulation citation. Resources that have a summary (currently applies to some internal resources) display that summary on subject pages. 

We haven’t yet displayed file type icons for public resources, but will do that soon. Resources that link to a URL outside of eRegs have an external link icon. We haven’t yet enabled the display of statute citations, but likely will soon.

<img width="403" alt="subject page" src="https://github.com/user-attachments/assets/704ad176-c555-4ab8-89b4-d866d8a981ed">

## Sorting of resources

Resources on **subject pages, regulation sidebars, and homepage recent lists** (with the exception of grouped FR links - see [[Federal Register link grouping]]) are sorted according to this algorithm:

1. All items with dates are sorted in reverse-chronological order (most recent first) by date.
    1. If multiple items have the same date, use the next step to order.
1. Then all items without dates but with document IDs are sorted in order by Document ID. (Alphabetical order and numeric order.)
    1. If multiple items have the same document ID, use the next step to order.
1. Then all items without dates or document IDs are sorted in alphanumeric order by title.
    1. If multiple items have the same title, sort them in any order. Doesn't matter at that point.

**Search result pages** display resources by relevance (refer to our [[search documentation|Feature: repository-search]] for details about relevance and display of search results). *We hope to add the ability to sort by date to search results.*