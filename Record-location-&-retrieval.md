# Maturity
Initial proposal

# Motivation
Patient information is held within a number of information systems across the health and care system. These systems fill different roles, but can passively share relevant information to peer systems using a pull model.

# Questions
- Do we want to search by DocumentReference.type? Is there a standard list for the NHS?

# Implementation (Document registry)
Server exposes a FHIR [DocumentReference](https://www.hl7.org/fhir/documentreference.html) [search](https://www.hl7.org/fhir/search.html) operation


For example, a request to `https://sider.nhs.uk/docs/DocumentReference?patient.identifier=https://fhir.nhs.uk/Id/nhs-number|4123456789` returns a Bundle of relevant DocumentReferences. These allow the consumer to present a list of relevant information sources and provide the location from which an authenticated and authorised client can retrieve the record.
 
## Search parameters
Name | Type | Description 
-----|------|------------
patient.identifier | [token](https://www.hl7.org/fhir/search.html#token) | The identifier for a patient  

Implementations must:
- reject requests with no valid parameters
- support `patient.identifier` parameter where system=`https://fhir.nhs.uk/Id/nhs-number`

Implementations may support:
- `patient` parameter with other systems, subject to local agreement
- additional parameters as necessary for best UX, subject to local agreement.


## Security
- request via HTTPS
- [Query string encryption](https://github.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/wiki/query-string-encryption)
- [API token](https://github.com/Somerset-SIDeR-Programme/SIDeR-interop-patterns/wiki/api-token)

# Implementation (EHR)
TODO