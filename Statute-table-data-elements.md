See the [statute table element description](https://jiraent.cms.gov/browse/EREGCSC-1887) ticket.

## Data elements

This section describes the data elements we need to gather for the statute table.

### Text values

The values in this section exist for each cell in the table. Each individual value is not necessarily unique (Title XIX is used repeatedly, for example) but the combination of cells in each row is always unique. There's no need to validate the uniqueness; this is just to describe how the table works.

- **SSA section number** (ex SSA Section 1900, SSA Section 1901, SSA Section 1902) - this is 
- **US Code section number** (ex 42 U.S.C. 1396, 42 U.S.C. 1396-1, 42 U.S.C. 1396a, 42 U.S.C. 1396b)
- **Name of the section** (ex Medicaid and CHIP Payment and Access Commission, Appropriations, State plans for medical assistance, Payments to States)
- **Name of the Title** as it is used in the Statute Compilation (ex Title XIX)

### URLs

Values in this section exist as the hyperlink for each cell in the table. The same rules apply as above. Additionally, we'll need rules to generate the URLs.

- **House.gov web URL** There's no evidence that any of these links will break and we think the parser is robust enough.
- **Statute compilation PDF URL** This is a GovInfo.gov destination; the link service seems reliable enough.
- **US Code Annual PDF URL** This is a GovInfo.gov destination; the link service seems reliable enough.
- **SSA.gov web URL** This may need some further testing, but we think the URLs are predictable.

### Table headings

Values in this section will only exist once in the table, in the top row, and it's probably okay if they are hardcoded.

- Statute Citation
- House.gov
- Statute Compilation
- US Code Annual
- SSA.gov

### Meta elements

Values in this section will only exist once in the table, in the top row. It's probably okay for most of them to be hardcoded, although the "last updated" column should be a singleton that gets configured in the Django admin panel.

- Content type of each column's destination (Web page or PDF, currently)
- Last updated date for each data column
- External link icon for web links
- PDF icon for PDF links

## Data sources

The XML files we're parsing for this would be the same ones we're parsing for the statute link converters – for example:

- ACA
- SSA 11
- SSA 18
- SSA 19
- SSA 21

We can have a 1:1 relationship between XML files in the Statute Link Conversion feature and XML files used for the table view.