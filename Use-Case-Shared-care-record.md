# Context
![UML Use case diagram for SIDeR Shared care record](https://raw.githubusercontent.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/master/Use%20case-Shared%20Care%20Record.png)

# SIDeR interoperability patterns & roles

Organisation     | Contextual launch | Subscription | Record location and retrieval | Resolve local identifier 
-----------------|-------------------|--------------|-------------------------------|-------------------------
BPS | App [eSP] | | Client [eSP], Repository [eSP] |
DD | | |
GP | | | Repository [pyrusConnect] |
SCC | Launcher [Northgate, Liquid Logic] | | Repository [Northgate, Liquid Logic] |
SOMPar | Launcher [Rio, Oceanus, Iaptus] | | Repository [TIE] |
YDH | Launcher [TrakCare] | | Repository [TIE] |
MPH | Launcher [Maxims, ePro] | | Repository [TIE] |
SMH | Launcher [CrossCare] | | Repository [CrossCare] |
SWAS | | | |

# Other interoperability

Organisation | Provider          | Consumer         | Description 
-------------|------------------|------------------|------------
GPs | EMIS Web          | Black Pear eSP   | Pyrusium runs eSP App in context of current EMIS Web session