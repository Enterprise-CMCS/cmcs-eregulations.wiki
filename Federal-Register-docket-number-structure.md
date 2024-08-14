## Context

See implementation at [[Federal Register link grouping]].

We needed to figure out how to automatically (or semi-automatically) group together Federal Register rules, like this:

<img width="305" alt="Screenshot 2024-07-21 at 11 58 11 AM" src="https://github.com/user-attachments/assets/d166bfd0-f524-4f9f-ace1-b1292915b94c">

RIN numbers ([example](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=201210&RIN=0938-AR18)) seem to be the official way to do this, but docket numbers get pretty close, and it can be hard to find RIN numbers for old rules. So here's what we learned about docket numbers.

## Examples

Examples of docket numbers: [CMS-2244-P](https://www.federalregister.gov/documents/2008/02/22/E8-3211/medicaid-program-premiums-and-cost-sharing) ([XML](https://www.federalregister.gov/documents/full_text/xml/2008/02/22/E8-3211.xml)), [CMS-6150-F](https://www.federalregister.gov/documents/2010/08/11/2010-18582/medicaid-program-and-childrens-health-insurance-program-chip-revisions-to-the-medicaid-eligibility) ([XML](https://www.federalregister.gov/documents/full_text/xml/2010/08/11/2010-18582.xml)), [CMS-2482-CN](https://www.federalregister.gov/documents/2021/12/17/2021-27452/medicaid-program-delay-of-effective-date-for-provision-relating-to-manufacturer-reporting-of) ([XML](https://www.federalregister.gov/documents/full_text/xml/2021/12/17/2021-27452.xml)).

A few documents have two docket numbers, such as ["CMS-2232-F3; CMS-2244-F4"](https://www.federalregister.gov/documents/2009/11/30/E9-28569/medicaid-program-state-flexibility-for-medicaid-benefit-packages-and-premiums-and-cost-sharing) ([XML](https://www.federalregister.gov/documents/full_text/xml/2009/11/30/E9-28569.xml)).

Medicaid rules also include a few documents with a HHS docket number, such as [HHS-OS-2020-0015](https://www.federalregister.gov/documents/2020/12/17/2020-26389/regulatory-clean-up-initiative-correction) ([XML](https://www.federalregister.gov/documents/full_text/xml/2020/12/17/2020-26389.xml)).

## Suffixes

These are docket number suffixes seen in a sample of Federal Register documents associated with Title 42 Part 447, listed with the action statements from the associated documents. We couldn't find public documentation, so here are our notes in case they're helpful.

* CN
  * Correction of final rule with comment period.
  * Correction of proposed rule.
  * Final rule; correction.
  * Proposed rule; correction.
* IFC
  * Interim final rule with comment period.
  * Interim final rule with comment; Further delay of effective date.
* F
  * Final rule.
* F2
  * Final rule.
  * Final rule; delay of effective date.
  * Final rule; delay of effective date and reopening of comment period.
  * Final rule; correcting amendment.
  * Final rule; correction and correcting amendment.
* F3
  * Final rule; delay of effective date and reopening of comment period.
  * Final rule; Further delay of effective date.
* F4
  * Withdrawal of final rule with comment period.
* FC
  * Final rule with comment period.
* N
  * Delay of effective date of a final rule.
  * Proposed rule; reopening of comment period.
* NC
  * Request for information.
* P
  * Proposed rule.
* P2
  * Proposed rule.
* WN
  * Withdrawal of proposed rule.
