# Maturity
Initial proposal

# Motivation
All record access must be audited so that the following purposes can be supported:
-	to enable and support investigations, _e.g._ into system misuse
-	to monitor whether access controls are operating as intended
-	in support of the Care Record Guarantee, to enable fulfilment of requests from patients as to who has accessed or modified their Sensitive Personal Data or Personal Data; when that access or modification occurred and the nature of the information output (that is, displayed or printed).

# Questions
- Is there a requirement for partners to implement a consistent AuditEvent API so that other partners can query their audit trail?
- What are the requirements for traceability as requests cross services?
- Is there a single NHS Audit specification that can be adopted? Propose [Audit Requirements v3.0] (https://developer.nhs.uk/wp-content/uploads/2018/02/SMSP-PDS-Requirements-Pack.zip) as used for SMSP, eRS etc. Are there any other standards in use?

# Implementation
Maintenance of an audit trail is delegated to the individual endpoints sharing data.

 





