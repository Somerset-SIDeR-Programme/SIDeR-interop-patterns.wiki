# Maturity
Initial proposal

# Motivation
A Master Patient Index is a patient database used by healthcare organisations to maintain accurate patient information across multiple systems.

# Questions
- Initial proposal was to use NHS number to derive patient demographics from PDS using SMSP. Some SIDeR partners concerned about use of SMSP. Need to clarify this and consider alternatives.

# Implementation
SIDeR does not use a project-specific MPI.

NHS Number is used as a consistent identifier when sharing data and therefore NHS PDS provides the _de facto_ MPI. The subset of PDS patients managed by SIDeR is the set of all patients whose data is available from at least one SIDeR partner using the [record location and retrieval](https://github.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/wiki/record-locate-retrieve) pattern.
