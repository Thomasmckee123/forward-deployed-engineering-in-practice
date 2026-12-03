# Data Inventory Md

Source/store: Demurrage Policy(Felixstone)
Owners: Priya, full owner list pending;
Format:PDF
volume:Unknown;
cadence: Periodic, usually quarterly changes;  
access: Needed by sales to answer customer questions
sensitivity:Must not expose legal content
Authority: Felixstone must sign off
Deletions: Previous policies must be deleted
Quality Concerns: Misquoted rates or wrong answers
Use: answering demurrage questions
Validation Status: waiting approval

Source/store: SOP documents
Owners: Tom
Format:PDF
volume:Unknown;
cadence: Periodic, changes 1-3 years;  
access: Needed by sales to answer customer questions
sensitivity:Wrong answers can cause a opertation error
Authority: Tom
Deletions: Previous SOPs
Quality Concerns: Old answers, wrong answers can cause an error
Use: answering customer questions instead of guessing
Validation Status: waiting retrieval

Source/store: Customer Account records
Owners: Developer, Priya
Format:PDF
volume:1 Account;
cadence: mostly static;  
access: Permissions pending
sensitivity:wrong details can cause operational errors
Authority: Priya dev
Deletions: unknown
Quality Concerns: no shipment data
Use: getting good answers without updating shipments
Validation Status: unverified, no tests yet

Source/store: Legal documents and Litigation notes
Owners: Lena
Format:legal records
volume:unknown;
cadence: change when legal matters arise;  
access: Sales must not see
sensitivity:High risk of confidential exposure
Authority: Lawyers/legal authority
Deletions: if no longer necessary
Quality Concerns: legal names/data cannot be leaked in errors
Use: access denial checks
Validation Status: needs approval

Source/store: Shipment and rate
Owners: unknown
Format:Records/table
volume:the unknown;
cadence: when shipping updates, regular;  
access: read only
sensitivity:Misquoting times, can cause an error
Authority: Lawyers/legal authority
Deletions: depends on lenas data flow retention policy(planning assumption)
Quality Concerns: no shipment updates
Use: speeds up shipping answers, and increases accuracy  
Validation Status: unverified

Source/store: Past incidents
Owners: Engineer
Format:Text (assumption)
volume:the unknown (assumption);
cadence: regular, when new incidents occur  
access: internal team (assumption)
sensitivity: Misreading can give wrong answers
Authority: its not a policy its a historical record
Deletions: depends on lenas dataflow policy
Quality concerns: confusing an old incident summary with current policy
Use: good for error avoidance
Validation Status: unverified

Source/store: Owner list, permissions
Owners: Tom, Priya and Lena
Format:role/list/permission mappings (assumption)
volume:the unknown (assumption);
cadence:1 week  
access: restricted to admin/security (assumption)
sensitivity: if this isn't set up right there can be data leaks
Authority: approved owner list
Deletions: depends on lenas data flow
Quality concerns: missing an owner list
Use: enforcing access to legal documents
Validation Status: unverified

Source/store: Parsed chunks and retrieval index
Owners: Tom, engineer because it isn't built yet
Format:test cases
volume:not built yet (assumption);
cadence:depends when access control changes
access: unknown (assumption)
sensitivity: if this isn't set up right there can be data leaks
Authority: unknown
Deletions: have to delete when source docs change
Quality concerns: retrieving unapproved legal text
Use: read only retrieval only
Validation Status: not built

Source/store: Test and boundary evaluation
Owners: Engineering, tom, priya and Lena (assumption)
Format:Test cases(assumption)
volume:not built yet (assumption);
cadence:Updated per boundary check
access: QA team (assumption)
sensitivity: must cover ACME-0042 and Lenas boundary tests
Authority: unknown(assumption)
Deletions: depends on test results
Quality concerns: passing liked answers instead of accurate ones
Use: verifying 100% accuracyee
Validation Status: not built
