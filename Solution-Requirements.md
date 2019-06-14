# Requirement
### R1 - M - View & capture standard transaction detail
Standard detail of an transaction is as below - 

| Detail|Description| 
|---|---|
|Source   |Source of transaction   |
|Type   |Type of transaction viz., CREDIT and DEBIT |
|Transaction Date|Date when this transaction was done |
|Value Date|Date when value of this transaction was realized; in most cases this is same as transaction date |
|Amount |Value of this transaction |
|Reference |Transaction reference number (if any) |
|Narration |Narration associated with this transaction |

### R2 - M - Ability to manage transaction and statement source
User must be able to view all statement source and transactions in single page.
It must be possible to apply filter based on transactions parameters to narrow down transaction results.
It must be possible to Add Expense and Add Income.
It must be possible to select multiple transactions and set desired category and sub-category.

### R3 - M - Ability to manage categories
User must be able to view all category and sub-category in single page.
It must be possible to add/edit category
It must be possible to add/edit sub-category
It must be possible to enable/disable category and/or sub-category

### R4 - M - Ability to manage statement reader
User must be able to view all statement reader and reader type in single page
It must be possible to add/edit statement reader type and statement reader
It must be possible to enable/disable statement reader and reader type

### R5 - M - Ability to load bank statements
It must be possible for user to upload statements of Bank account, Credit card, etc. 
- HDFC Bank account statement in delimited format
- HDFC Credit card statement in PDF format (encrypted)
It should be possible to upload multiple statements at a time
User must be able to select statement source while uploading statement(s)

### R6 - M - AI/DL module to train categorization module

**TODO**