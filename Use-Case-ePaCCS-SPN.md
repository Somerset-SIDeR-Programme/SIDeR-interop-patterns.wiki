# Context
TO BE ELABORATED

- ePaCCS - electronic Palliative Care Coordination System
- SPN - Special Patient Notes

# SIDeR interoperability patterns & roles
 
System           | Contextual launch | Subscription | Record location and retrieval | Resolve local identifier 
-----------------|-------------------|--------------|-------------------------------|-------------------------
Black Pear eSP   | App               | Publisher (DocumentReference)   | (Repository)                  |
Advanced Adastra | | | |
EMIS Web         | | | |
Northgate AIS    | | | |
Liquid Logic LCS | | | |
Servelec Rio     | | | |
Servelec Oceano  | | | |
Iaptus           | | | |
Intersystems TIE |                   | Subscriber (rest-hook) | |

# Other interoperability

Provider          | Consumer         | Description 
------------------|------------------|------------
EMIS Web          | Black Pear eSP   | Pyrusium runs App in context of current EMIS Web session
Black Pear eSP    | Advanced Adastra | Plans are available in Adastra using SPN API 
Black Pear eSP    | (Email)          | TBC. (Expected to be migrated to use Subscription pattern)
 
 