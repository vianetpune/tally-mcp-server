# Release History

### Vianet changes [26-Dec-2026]

Added:
* Tool **godown-stock** to pull closing stock (quantity and value) item wise for one or more godowns, as on one or more dates (e.g. month ends), optionally for one stock group and its sub-groups. An unknown godown or stock group gives an error with the available names, instead of looking like zero stock

Fixed:
* Dates in cached tables (voucher date, bill date) were stored one day early when the server runs in a timezone ahead of UTC, such as India. A voucher of 1-Apr was showing as 31-Mar in *query-database* results. Amounts, balances and overdue days were not affected

### Vianet changes [29-Oct-2026]

Added:
* `ALLOWED_COMPANIES` and `ALLOWED_TOOLS` limits for staff machines

Fixed:
* *query-database* can no longer read or write files on the computer, reach the network or install DuckDB extensions; it only sees the cached report tables, and the setting is locked so a query can't turn it back on
* When Tally can't be reached, tools now return a clear error (with the host and port) instead of an empty result that looked like "no data". A Tally PC that doesn't answer at all (asleep or off the network) now fails after 10 seconds instead of hanging
* A report with genuinely no rows still returns an empty result, not an error
* Values set in the Claude desktop config (e.g. `TALLY_HOST`) are no longer overridden by `.env`. `ALLOWED_COMPANIES` and `ALLOWED_TOOLS` set in `.env` still win, so a user can't loosen them from their own config
* *ledger-account* and *stock-item-account* tool descriptions now name the column `party_ledger`, matching the actual table

### Version: v6 [11-Nov-2025]

Added:
* Introducing of DuckDB based in-memory database caching of tabular output into temporary table (which persists for 15 min), for quick and accurate aggregation, filtering, sorting, calculation (which LLM is not capable of). This feature helps to do away with context size limitation of LLM for MCP output, which often produced error or hallucination. LLM now smartly handles by using SQL query to get this done.

Fixed:
* Renaming of column names for better readability and SQL querying by MCP
* Fixed few prompt description
* Amount was coming as 0 for *ledger-account* tool for few scenario, is now fixed by relevant XML TDL expression changes
* Quantity fetched by *stock-item-balance* tool was in absolute number ignoring negative balance scenario, is fixed by applying changes to XML
* Debit / Credit total in *trial-balance* tool was suppose to be positive for net Debit or net Credit respetively, is now fixed by applying changes on XML

### Version: v5 [06-Nov-2025]

Added:
* Stock Item Account tool

Fixed:
* ledger-account tool was ignoring Debit / Credit sign for opening balance. XML was fixed to prefix Dr / Cr sign


### Version: v4 [30-Oct-2025]

Added:
* Ease of configuration of setting via **.env** file instead of environment variables
* Balance Sheet and Profit Loss tools

Fixed:
* Ability to fetch from specific targetCompany was not working, which is now fixed
* ledger-account tool was skipping vouchers for some scenario. XML was fixed to query it and optimize it further as per Tally Solution TDL blog for best practise
* Unnecessary XML files used during initial development phase were removed


### Version: v3 [09-Oct-2025]

Added:
* Tool **chart-of-accounts** to grab group hierarchy structure
* Tool **stock-summary** to pull summary of all stock items with opening / inward / outward / closing values of quantity and amount

Fixed:
* Revamped MCP code to enhance connectivity with ChatGPT
* Minor fixes in Tally XML handling
* Tool **ledger-account** was skipping opening balance, which is not added into it
* Converted output of all the possible tools to tab separated format for optimization and light-weight response


### Version: v2 [04-Oct-2025]

Added:
* Tool **ledger-account** to grab ledger account
* Support for **ChatGPT** platform remote MCP

Fixed:
* oAuth implementation was revamped to adhere better to specification 2.1. These fixes allowed ChatGPT connectivity.
* Tabular response format was changed from JSON (which is heavy) to tab-separated for optimization. This allowed fitting of more data in response context.
* CLIENT_SECRET term was mistakenly used in entire code base, which was renamed as PASSWORD which is precise description of it.


### Version: v1 [02-Sep-2025]

Added:
* Entire implementation of Local &amp; Remote MCP