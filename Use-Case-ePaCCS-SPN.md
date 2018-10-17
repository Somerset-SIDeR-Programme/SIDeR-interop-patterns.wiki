# Context
![UML Use case diagram for ePaCCS & SPN](https://raw.githubusercontent.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/master/Use%20case-ePaCCS%20%26%20SPN.png)

- ePaCCS - electronic Palliative Care Coordination System
- SPN - Special Patient Notes

# SIDeR interoperability patterns & roles
 
Organisation     | Contextual launch | Subscription | Record location and retrieval | Resolve local identifier 
-----------------|-------------------|--------------|-------------------------------|-------------------------
BPS | App [eSP] | Publisher (DocumentReference) [eSP]  | Repository |
DD | | |
GP | | |
SCC | Launcher [Northgate, Liquid Logic] | Subscriber (rest-hook) [?] | |
SOMPar | Launcher [Rio, Oceanus, Iaptus] | Subscriber (rest-hook) [TIE] | |
YDH | Launcher (TrakCare) | Subscriber (rest-hook) [TIE] | |
MPH | Launcher (Maxims, ePro) | Subscriber (rest-hook) [TIE] | |
SMH | | Subscriber (secure-email) [NHSmail] | |
SWAS | | Subscriber (secure-email) [NHSmail] | |

## Sample resources
[DocumentReference.001.json](https://raw.githubusercontent.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/master/Use%20case-ePaCCS%20%26%20SPN.DocumentReference.001.json) Black Pear ePaCCS record


# Other interoperability

Organisation | Provider          | Consumer         | Description 
-------------|------------------|------------------|------------
GPs | EMIS Web          | Black Pear eSP   | Pyrusium runs eSP App in context of current EMIS Web session
GPs | Black Pear eSP          | NHSmail   | eSP sends email notification of changed care plans
Devon Doctors | Black Pear eSP    | Advanced Adastra | Plans are available in Adastra using SPN API 
 
 