# Context

## HL7 ADT Messaging Capabilities
Segment ID|Value|YDH|MPH|SomPar
----------|-----|---|---|------
A01|Admit/visit notification|X|X|X
A02|Transfer a patient|X|X|X
A03|Discharge/end visit|X|X|X
A04|Register a patient|<sup id="a1">[1](#f1)</sup>||X
A05|Pre-admit a patient|X||
A06|Change an outpatient to an inpatient|||
A07|Change an inpatient to an outpatient|||
A08|Update patient information|X|X|X
A09|Patient departing - tracking|||
A10|Patient arriving - tracking|||
A11|Cancel admit/visit notification|X<sup id="a2">[2](#f2)</sup>|X|X
A12|Cancel transfer|X|X|X
A13|Cancel discharge/end visit|X|X|X
A14|Pending admit|||
A15|Pending transfer||X|
A16|Pending discharge||X|
A17|Swap patients|||
A18|Merge patient information|||
A19|QRY/ADR - Patient query|||
A20|Bed status update|||
A21|Patient goes on a “leave of absence”||X|X
A22|Patient returns from a “leave of absence”||X|X
A23|Delete a patient record|||
A24|Link patient information|||
A25|Cancel pending discharge||X|
A26|Cancel pending transfer||X|
A27|Cancel pending admit|||
A28|Add person information|X||X
A29|Delete person information|||
A30|Merge person information|||
A31|Update person information|X|X|X
A32|Cancel patient arriving - tracking|||
A33|Cancel patient departing - tracking|||
A34|Merge patient information - patient ID  only|||
A35|Merge patient information - account only|||
A36|Merge patient information - patient ID and account number|||
A37|Unlink patient information|||
A38|Cancel pre-admit|X||
A39|Merge person - patient ID|||
A40|Merge patient - patient identifier list|X||X
A41|Merge account - patient account num|||
A42|Merge visit - visit number|||
A43|Move patient information - patient identifier list|||
A44|Move account information - patient account number|||
A45|Move visit information - visit number|||
A46|Change patient ID|||
A47|Change patient identifier list|||
A48|Change alternate patient ID|||
A49|Change patient account number|||
A50|Change visit number|||
A51|Change alternate visit ID|||
A52|Cancel Leave of Absence for a Patient||X|
A53|Cancel Patient Returns from a Leave of Absence||X|
A54|Change Attending Doctor|||
A55|Cancel Change Attending Doctor|||
A60|Update Adverse Reaction Information|||
A61|Change Consulting Doctor|||
A62|Cancel Change Consulting Doctor|||

Ensemble, used by YDH, outputs HL7 messages that adhere to the v2.4 specification.



# Implementation proposal
- SIDeR wide agreement on which messages to send
- SIDeR wide status repository is not in phase 1
- Organisations publish these messages to `firehose` (YDH, TST, SomPAR)
- Subscribers receive these messages from `firehose`
- Each org filters and uses data as needed

# Questions
- HLv2 or FHIR?
- How is Death notified? A31 where patient is deceased. NB: This is not formal notification of death but is sufficient to provide an indication that patient is probably deceased.

# SIDeR interoperability patterns & roles
 
System           | Contextual launch | Subscription | Record location and retrieval | Resolve local identifier 
-----------------|-------------------|--------------|-------------------------------|-------------------------
Black Pear eSP   | | | |
Advanced Adastra | | | |
EMIS Web         | | | |
Northgate AIS    | | | |
Liquid Logic LCS | | | |
Servelec Rio     | | | |
Servelec Oceano  | | | |
Iaptus           | | | |
Intersystems TIE | | | |

# Other interoperability

Provider          | Consumer         | Description 
------------------|------------------|------------

 
<b id="f1">1</b> Trakcare generates an A01, A08, A31, and S14 when arriving a patient, not an A04 [↩](#a1)

<b id="f2">2</b> Trakcare generates A11s only when inpatient arrivals are cancelled, not outpatients [↩](#a1)
 