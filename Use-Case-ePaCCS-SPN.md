# Context
![UML Use case diagram for ePaCCS & SPN](https://raw.githubusercontent.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/master/Use%20case-ePaCCS%20%26%20SPN.png)

- ePaCCS - electronic Palliative Care Coordination System
- SPN - Special Patient Notes

# SIDeR interoperability patterns & roles
 
System           | Organisation | Contextual launch | Subscription | Record location and retrieval | Resolve local identifier 
-----------------|--------------|-------------------|--------------|-------------------------------|-------------------------
Black Pear eSP   | | App | Publisher (DocumentReference) Black Pear eSP  | (Repository)                  |
Advanced Adastra | Devon Doctors | | | |
EMIS Web         | GPs | | | |
Northgate AIS    | Somerset CC | | | |
Liquid Logic LCS | Somerset CC | | | |
Servelec Rio     | SOMPar | | | |
Servelec Oceano  | SOMPar | | | |
Iaptus           | SOMPar | | | |
Intersystems TIE | SOMPar, YDH, Musgrove| | Subscriber (rest-hook) | |
NHSmail          | | | Subscriber (secure-email) | |

# Other interoperability

Provider          | Consumer         | Description 
------------------|------------------|------------
EMIS Web          | Black Pear eSP   | Pyrusium runs App in context of current EMIS Web session
Black Pear eSP    | Advanced Adastra | Plans are available in Adastra using SPN API 
Black Pear eSP    | (Email)          | TBC. (Expected to be migrated to use Subscription pattern)
 
 