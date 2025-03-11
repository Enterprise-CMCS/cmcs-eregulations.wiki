What are options for APIs, XML downloads, and structured permalinks for US federal policy documents, available from official government websites?

See also: 

* https://usgpo.github.io/innovation/resources/ + [Legislative Data Sources
](https://docs.google.com/document/d/1paaZWIvupsK7OdqIwcdbah63AdU5U_RcuqXqFv9CcQ0/edit?tab=t.0) (linked from that page).
* https://www.govinfo.gov/features/release-notes
* https://www.fdlp.gov/training/inside-look-united-states-code

## Citation tools

Put in a citation, get a set of links: https://www.law.cornell.edu/rio/

Put in a citation, get a set of links: https://github.com/unitedstates/uslaw.link - https://uslaw.link/

Citation extractor: https://github.com/unitedstates/citation

## Bills

* [API for bills, summaries of bills, etc](https://api.congress.gov/) - Congress.gov
* Bulk data sets for bill text, status, summaries - https://www.govinfo.gov/developers
* GovInfo Link Service for bills - https://www.govinfo.gov/link-docs

## Statute

Documentation:

* [Document Type Definition files](https://xml.house.gov/) - House of Representatives

### Individual statute

* StatViewer, unique links to public law pages (PDFs embedded in page) - example: https://uscode.house.gov/statviewer.htm?volume=95&page=788 - House of Representatives - not sure if documented
* GovInfo [Statute Compilations](https://www.govinfo.gov/app/collection/comps) API - also in [GovInfo Link Service](https://www.govinfo.gov/link-docs/)
* GovInfo [Public and Private Laws](https://www.govinfo.gov/app/collection/plaw) API - also in [GovInfo Link Service](https://www.govinfo.gov/link-docs/)
* GovInfo [Statutes at Large](https://www.govinfo.gov/app/collection/statute) API - also in [GovInfo Link Service](https://www.govinfo.gov/link-docs/)

### Codified (US Code)

* [Bulk XML downloads of public law](https://uscode.house.gov/download/download.shtml) - House of Representatives
* Pages at uscode.house.gov have permalinks to individual paragraphs - example: https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title42-section1320b-7&num=0&edition=prelim#substructure-location_d - documented on FAQ page
* US Code titles and sections - [GovInfo API](https://www.govinfo.gov/developers) & [GovInfo Link Service](https://www.govinfo.gov/link-docs/)

## Regulations (CFR)

* [JSON & XML API - Current and past text](https://www.ecfr.gov/reader-aids/ecfr-developer-resources/rest-api-interactive-documentation) - individual changes back to ~2017 - eCFR.gov
* GovInfo API and Link Service - https://www.govinfo.gov/link-docs/ - [Annual editions](https://www.govinfo.gov/app/collection/cfr) back to 1996

## Rules

### Individual Federal Register documents

* [JSON API - Documents, metadata, search](https://www.federalregister.gov/reader-aids/developer-resources/rest-api) - back to ~1994 - FederalRegister.gov
* Unique links (not sure if documented) - https://www.federalregister.gov/citation/##-FR-##### - FederalRegister.gov - partial info for documents, some back before 1994

### Federal Register issues
* [Library of Congress collection of scans from 1936 to 1993](https://www.loc.gov/collections/federal-register/) is probably available via [LoC APIs](https://www.loc.gov/apis/).
* GovInfo Link Service - https://www.govinfo.gov/link-docs/

### Histories of Federal Register document "families"

* RIN data in XML - RegInfo.gov - not sure if documented - example: https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=201210&RIN=0938-AR18&operation=OPERATION_EXPORT_XML ([page where that's linked](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=201210&RIN=0938-AR18)). Resources: [XML reports for rules under review](https://www.reginfo.gov/public/do/XMLReportList) + [Unified Agendas](https://www.reginfo.gov/public/do/eAgendaXmlReport).

### Comments on documents

* [Individual document API](https://open.gsa.gov/api/regulationsgov/) - Regulations.gov
* [Bulk data download](https://www.regulations.gov/bulkdownload) - Regulations.gov

## Subregulatory guidance

I don't know of any APIs for this other than ours.

## CRS reports

* [Available from Congress.gov API](https://blogs.loc.gov/law/2025/03/improved-public-access-to-crs-reports-on-congress-gov/)