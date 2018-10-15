# Maturity
Initial proposal

# Motivation
A Master Patient Index is a patient database used by healthcare organisations to maintain accurate patient information across multiple systems.

# Questions
- Initial proposal was to use NHS number to derive patient demographics from PDS using SMSP. Some SIDeR partners concerned about use of SMSP. Need to clarify this and consider alternatives.

# Implementation
SIDeR does not use a project-specific MPI.

NHS Number is used as a consistent identifier when sharing data and therefore NHS PDS provides the _de facto_ MPI. The subset of PDS patients managed by SIDeR is the set of all patients whose data is available from at least one SIDeR partner using the [record location and retrieval](https://github.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/wiki/record-locate-retrieve) pattern.

Where SIDeR partners use NHS [SMSP](https://developer.nhs.uk/apis/smsp) to resolve NHS number, NHS numbers can be used as follows:

Result | SMSP Code | Valid for SIDeR?
-------|-----------|-----------------
Match found | SMSP-0000 | Y
Invalid request | SMSP-0001 | N
No match found | DEMOG-0001 | N
Multiple Matches | DEMOG-0007 | N
NHS Number Superseded | DEMOG-0017 | Superseding **may** be used
NHS Number Invalid | DEMOG-0022 | N
NHS Number Not Verified | DEMOG-0040 | N
Not a new style NHS Number | DEMOG-0042 | N
