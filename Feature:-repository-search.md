We need to show three kinds of materials in our blended repository search results (FR docs, supplemental content, and uploaded files). Each kind has slightly different fields, so let's explicitly document how we want this to work.

For context, our fields for FR docs, supplemental content, and uploaded files are shown here (as they look on a subject page):

<img width="403" alt="Screenshot 2023-12-18 at 5 05 43 PM" src="https://github.com/Enterprise-CMCS/cmcs-eregulations/assets/391313/450f7234-d5a9-4b1f-b8dd-377cdcf86f3c">

## Search result display

In search results, we always show the document category/type, date, subjects, and related citations if available.

If the desired keyword(s) exist only in the document metadata (FR doc **name** or **description**, supplemental content **name** or **description**, uploaded file **name** or **summary**, etc.), show the document metadata. This means:

* FR doc: **name** (grey metadata) and **description** (blue link).
* Supplemental content: **name** (grey metadata) and **description** (blue link).
* Uploaded files: **name** (blue link) and **summary** (black text).

If the desired keyword(s) also exist in the extracted document text, show the **name** and **description** (grey metadata and blue link) AND:

* For all types of documents, show the relevant headline (excerpt) from the full-text content, in black text. (For uploaded files, this headline replaces the summary.)

## Search result ranking 

See [this doc for context](https://docs.google.com/document/d/1KIJRrv_7gGNvk5bAcZzTpgp4HB2O7oldGlsXSJGSMS8/edit).

Rank filter should be 0.05 in all environments, for both basic (not quoted) and phrase (quoted) search queries. The rank filter value for each environment is in our parameter store.

Weights:

* (FR doc) name: A
* (Supplemental content) name: A
* (Uploaded file) name: A
* (FR doc) description: A
* (Supplemental content) description: A
* (Uploaded file) summary: B
* (Uploaded file) filename: C
* Date: C
* Subjects (full names, short names, and abbreviations): D
* Content: D

We could add citations to the weighting list if we want to.