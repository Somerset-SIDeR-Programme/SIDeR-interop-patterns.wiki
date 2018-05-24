# Maturity
Initial proposal

# Motivation
Patient information necessary for care may be held on multiple systems _e.g._ PAS, EHR and ePaCCS. Users can separately access these systems, but this does not provide best UX. It adds additional workload in managing multiple identities and searching separately for patients. It creates clinical risk should users find the wrong patient or if the workload deters them from accessing information that would influence care.

An application can be configured to launch another system within the context of a specific patient so that relevant information is displayed to the user without searching. Authn/authz credentials can be passed so that users are not forced to manage an additional identity.

For example, a browser launched to the url:

   `https://sider.nhs.uk/app/Patient?identifier=https://fhir.nhs.uk/Id/nhs-number|4123456789`

would open on a screen displaying information for the patient with NHS number `4123456789`.

# Questions

## Encryption algorithm
Which algorithm? RSA?

# Implementation

## Search parameters
Name | Type | Description 
-----|------|------------
patient | [token](https://www.hl7.org/fhir/search.html#token) | The identifier for a patient  
location | [token](https://www.hl7.org/fhir/search.html#token) | The organisation or site of the practitioner launching the  app 
practitioner | [token](https://www.hl7.org/fhir/search.html#token) | The identity of the practitioner launching the app 

Implementations must support:
- `patient` parameter where system=`https://fhir.nhs.uk/Id/nhs-number`
- `location` parameter where system=`https://fhir.nhs.uk/Id/ods-organization-code`

Implementations may support:
- `patient` parameter with other systems, subject to local agreement
- `location` parameter where system=`https://fhir.nhs.uk/Id/ods-site-code`
- `location` parameter with other systems, subject to local agreement
- additional parameters as necessary for best UX, subject to local agreement