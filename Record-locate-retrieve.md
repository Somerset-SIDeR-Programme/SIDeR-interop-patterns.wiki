# Maturity
Initial proposal

# Motivation
Patient information necessary for care may be held on multiple systems e.g. PAS, EHR and ePaCCS. Users can separately access these systems, but this does not provide best UX. It adds additional workload in managing multiple identities and searching separately for patients. It creates clinical risk should users find the wrong patient or if the workload deters them from accessing information that would influence care.

An application can be configured to query another system so that a user knows whether the system holds relevant information about a specific patient.

# Questions
-

# Implementation
A document-centric paradigm will be adopted to provide flexibility and extensibility for implementers. Endpoints will implement a FHIR DocumentReference search. In the initial phases, organisations may propose the data and formats they wish to share based on domain knowledge and complexity of implementation. It is expected that the content provided by each organisation will evolve over time in parallel with user requirements and that there will be harmonisation of structured coded content by adoption of FHIR profiles.

## Search parameters
Name | Type | Description 
-----|------|------------
patient.identifier | [token](https://www.hl7.org/fhir/search.html#token) | The [Identifier](https://www.hl7.org/fhir/datatypes.html#Identifier) for the patient  
status | [token](https://www.hl7.org/fhir/search.html#token) | current | superseded | entered-in-error

Audit - data provider is responsible

Implementations must:
- support `patient.identifier` parameter where system=`https://fhir.nhs.uk/Id/nhs-number`
- support `status` parameter with value `current`
