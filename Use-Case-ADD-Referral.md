# Context

## Capabilities
Message|Value|YDH|TST
-------|-----|---|---
A01|Admit/visit notification|X|X
A02|Transfer a patient|X|X
A03|Discharge/end visit|X|X
A04|Register a patient|X|
A05|Pre-admit a patient|X|
A08|Update patient information|X|X
A11|Cancel admit/visit notification|X|X
A12|Cancel transfer||X
A13|Cancel discharge/end visit|X|X
A15|Pending transfer||X
A16|Pending discharge||X
A21|Patient goes on a Leave of Absence||X
A22|Patient returns from a Leave of Absence||X
A25|Cancel pending discharge||X
A26|Cancel pending transfer||X
A28|Add person information|X|
A31|Update person information|X|X
A38|Cancel pre-admit|X|
A40|Merge patient - patient identifier list|X|
A52|Cancel Leave of Absence for a patient||X
A53|Cancel patient returns from a Leave of Absence||X

# Questions
- Organisations publish to firehose
- Subscription and each org filters and uses data as needed
- HLv2 or FHIR?
- SIDeR wide agreement on which messages to send
- SIDeR wide status repo not in phase 1
- How is Death notified?

TO BE ELABORATED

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

 
 