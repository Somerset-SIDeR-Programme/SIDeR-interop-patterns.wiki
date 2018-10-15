# Context

## Capabilities
Message|Value|YDH|TST|SomPAR
-------|-----|---|---|------
A01|Admit/visit notification|X|X|X
A02|Transfer a patient|X|X|X
A03|Discharge/end visit|X|X|X
A04|Register a patient|X||X
A05|Pre-admit a patient|X||
A08|Update patient information|X|X|X
A11|Cancel admit/visit notification|X|X|X
A12|Cancel transfer||X|X
A13|Cancel discharge/end visit|X|X|X
A15|Pending transfer||X|
A16|Pending discharge||X|
A21|Patient goes on a Leave of Absence||X|X
A22|Patient returns from a Leave of Absence||X|X
A25|Cancel pending discharge||X|
A26|Cancel pending transfer||X|
A28|Add person information|X||X
A31|Update person information|X|X|X
A38|Cancel pre-admit|X||
A40|Merge patient - patient identifier list|X||X
A52|Cancel Leave of Absence for a patient||X|
A53|Cancel patient returns from a Leave of Absence||X|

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

 
 