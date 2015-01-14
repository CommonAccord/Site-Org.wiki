In order for legal docs to be re-usable, it helps if we develop a common set of parameters that are called in various template documents. From the codification work done here is below what came out so far. Note the following naming convention: while files use underscore (Distribution_Core doc), parameters use dot.

**Company**

Company=Name of company

Co.Legalform=Inc. or LTD or however the legal structure is described

Co.Description=typical description that comes after the name in a legal doc, for example "a company registered in Delaware"

Co.FullAddress=

Co.Telephone=

Co.Fax=

Whithin the company itself there are people:

Co.Rep.Name=

Co.Rep.Title=

**Other parties**

Legal docs are between a company or a person and something (or somebody else). For example a partner or a Customer

Partner=
Partner.Legalform=
Partner.Description=

Partner.Rep.Name=
Partner.Rep.Title=

Customer=
Cust.Legalform=
Cust.Description=

Cust.Rep.Name=
Cust.Rep.Title=

**Typical parameters within a contract**

Effective.Date=
