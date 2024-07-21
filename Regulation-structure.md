The following diagram is based on the one at https://eregs.github.io/introduction/ and customized to show structures common in Medicaid regulations.

This is intended to be a helpful reference for developers working with the relationships between chunks of regulations. See also: https://www.ecfr.gov/developers/documentation/api/v1 + https://github.com/usgpo/bulk-data/blob/main/CFR-XML_User-Guide.md#2-schema-description

- **Title:** e.g. 42
  - **Chapter** or **Subtitle**: e.g. IV
    - **Subchapter:** e.g. A, C, D: a set of parts.
      - **Part:** e.g. 433: a set of regulation subparts and sections.
        - **Subpart:** e.g. &quot;Subpart A&quot;: a set of sections.
          - **Subject group:** i.e. &quot;Assignment of Rights to Benefits&quot;: uncommon, not used in citations.
            - **Section:** Usually, but not always underneath a subpart (see 433.1 Definitions).
              - **Paragraph:** 433.1(a) 433.1(a)(2).

(For team members: [the following diagram file lives here](https://drive.google.com/file/d/1LqfpFvl38Tdss49KoaDx8UpmOqsjlaGm/view).)

![Structure of regulations drawio](https://github.com/Enterprise-CMCS/cmcs-eregulations/assets/391313/e11554a5-7151-4267-b215-d6c9c598a46b)