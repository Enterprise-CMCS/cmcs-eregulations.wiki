### Overview
* [[Project context / problem statement|https://github.com/Enterprise-CMCS/cmcs-eregulations/wiki]]
* [[Audiences]]
* [[Use cases]]
* [[Functionality]]
* Archive
  * [[Pilot stage]]
  * [[Potential capabilities]]

### Data
* [[Federal policy structured data options]]
  * [[Contact info for external services]]
* Regulations
  * [[Regulation structure]]
  * [[Parts in scope]]
  * [[Population of regulation citations]]
  * [[New regulation part checklist]]
* Resources
  * [[Resources linking system]]
  * [[Categorizing resources]]
  * [[Federal Register link grouping]]
  * [[Federal Register docket number structure]]
  * [[Resources data cleaning]]
* Statute
  * [[Statute link converter]]
  * [[Statute table data elements]]
  * [[Statute context]]
* [[Citation formats]]
* [[Export data]]

### Features
* [[Site homepage|Feature: site homepage]]
* [[Content authoring|Feature: content authoring]]
  * [[Admin panel structure]]
  * [[Content editor user flows]]
* [[Repository search|Feature: repository search]]
* [[Timeline|Feature: timeline]]
* Not built
  * [[Definitions|Feature: definitions]]

### Decisions
* 2021
  * [[Reg content sources|Decision: Reg content sources]]
  * [[Default content view|Decision: Default content view]]
  * [[System last updated behavior|Decision: System last updated behavior]]
  * [[Paragraph indenting|Decision: Paragraph indenting]]
  * [[Content authoring workflow|Decision: Content authoring workflow]]
  * [[Browser support|Decision: Browser support (desktop)]]
  * [[Focus in left nav submenu|Decision: Focus in left nav submenu]]
  * [[Multiple content views|Decision: Multiple content views]]
  * [[Content review workflow|Decision: Content review workflow]]
  * [[Wayfinding while reading content|Decision: Wayfinding while reading content]]
  * [[Display of rules and NPRMs in sidebar|Decision: Display of rules and NPRMs in sidebar]]
  * [[Empty states for supplemental content|Decision: Empty states for supplemental content]]
* 2022
  * [[Next steps for improving search|Decision: Next steps for improving search]]
  * [[How to display reserved locations|Decision: How to display reserved locations]]
* 2023
  * [[Resources title filtering|Decision: Resources title filtering]]
  * [[How to handle resources search|Decision: How to handle resources search]]
  * [[Repository admin tool|Decision: Repository admin tool]]
  * [[Item design direction|Decision: Item design direction]]
* 2024
  * [[Replace Resources page with Subjects page|Decision: Replace Resources page with Subjects page]]
  * [[Regulation subjects|Decision: Regulation subjects]]
  * [[Impact of filtering on item counts|Decision: Impact of Filtering on Item Counts]]

### User research
* [[Medicaid and CHIP regulations user experience]]
  * [[Fundamental needs and preferences]]
* [[Initial pilot research outline]]
  * [[Research plan]]
* [[Comparative analysis]]
* [[Statute research]]

### Usability studies
* [[Usability study SOP]]
* 2021
  * [[Timeline|Timeline findings and recommendations]]
  * [[Navigation|Navigation findings and recommendations]]
  * [[Supplemental content + crossrefs I|Supplemental content + crossrefs findings and recommendations I]]
  * [[Supplemental content + crossrefs II|Supplemental content + crossrefs findings and recommendations II]]
    * [[Study: Cross references]]
  * [[Site flow|Site flow findings and recommendations]]
  * [[Supplemental resources|Supplemental Resources usability findings and recommendations]]
* 2022
  * [[Multi view|Multi view usability findings and recommendations: Regulation to resource flow]]
  * [[Resources|Async resources feedback]]
* 2023-2024: [[🔒 Dovetail (requires login)|https://macbis.dovetail.com/folders/161ruAJBDsfX9bEaOOfNY2/projects]]

### Design
* [[Design standards and conventions]]
* [[Figma folder links]]
* [[Team terminology]]

### Development
* [[🔒 Overview (requires login)|https://confluenceent.cms.gov/pages/viewpage.action?pageId=98768172]]
* [[Authentication and authorization]]
  * [[Roles and permissions|https://github.com/Enterprise-CMCS/cmcs-eregulations/wiki/Roles-and-permissions]]
  * [[Test users|https://github.com/Enterprise-CMCS/cmcs-eregulations/wiki/Test-users]]
* [[Frontend caching]]
* [[Validation checklist]]
* Search
  * [[Regulations Search|https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/backend/regcore/search/readme.md]]
  * [[Text Extractor|https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/text-extractor/README.md]]
* Security tools
  * [[Gitleaks|https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/SECRETSCANNING.md]]
  * [[Snyk|https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/SnykReadMe.md]]
* Tests and linting
  * [[ESLint (JavaScript)|https://github.com/Enterprise-CMCS/cmcs-eregulations/blob/main/solution/ui/regulations/README.md]]
* Archive
  * [[System structure|000 system structure]]
  * [[Django Lambda|000 django lambda]]
  * [[Certificate Renewal]]