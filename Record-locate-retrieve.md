# Maturity
Initial proposal

# Motivation
Patient information necessary for care may be held on multiple systems e.g. PAS, EHR and ePaCCS. Users can separately access these systems, but this does not provide best UX. It adds additional workload in managing multiple identities and searching separately for patients. It creates clinical risk should users find the wrong patient or if the workload deters them from accessing information that would influence care.

An application can be configured to query another system so that a user knows whether the system holds relevant information about a specific patient.

# Questions
-

# Implementation
A document-centric paradigm will be adopted to provide flexibility and extensibility for implementers.

This flexibility means that additional information is required by the consumer to ensure that information is interpreted in a safe and reliable manner. The server capability statement will be used to describe the behaviour of the system.

## CapabilityStatement
Endpoints must support the FHIR REST API [`capabilities`](https://www.hl7.org/fhir/http.html#capabilities) interaction.

## DocumentReference search
Endpoints must implement a FHIR DocumentReference search.

In the initial phases, organisations may propose the data and formats they wish to share based on domain knowledge and complexity of implementation. It is expected that the content provided by each organisation will evolve over time in parallel with user requirements and that there will be harmonisation of structured coded content by adoption of FHIR profiles.

### Search parameters
Name | Type | Description 
-----|------|------------
patient.identifier | [token](https://www.hl7.org/fhir/search.html#token) | The [Identifier](https://www.hl7.org/fhir/datatypes.html#Identifier) for the patient  
status | [token](https://www.hl7.org/fhir/search.html#token) | current | superseded | entered-in-error

Implementations must:
- support `patient.identifier` parameter where system=`https://fhir.nhs.uk/Id/nhs-number`
- support `status` parameter with value `current`
- document the data types expected to be returned. (i.e. within their capability statement)

### Restricted patients
Organisations may choose to restrict sharing of information to respect client wishes and/or legal status and/or court order. In this case the organisation may:
- return all information
- return limited information
- return no information for patient, but signpost
- report that patient does not exist on their system

Implementations must:
- document their behaviour with respect to restricted patients (i.e. within their capability statement)