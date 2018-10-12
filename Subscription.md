# Maturity
Draft Standard for Trial Use

# Motivation
Patient information is held within a number of information systems across the health and care system. These systems fill different roles, but each proactively send relevant information to other systems using a publish-subscribe model.

For example, when a patient record is created within a care plan system (the Publisher), a DocumentReference in JSON format is PUT to the url: `https://sider.nhs.uk/msg/DocumentReference/123`. The receiving system (the Subscriber) acts on the information by adding a flag to a local patient record.

# Questions
- Given that users will occasionally trace patients to the wrong NHS number, is there an additional way to identify the patient other than by NHS number? (Q from UHCW in West Midlands). SIDeR uses verified NHS number
- Where DocumentReference is shared, can we define a standard set of metadata that will be made available? Can we differentiate updates/deletions? Does DocumentReference include an expiry date after which the document is no longer valid?

# Implementation
## Publisher (rest-hook)
Publisher implements a mechanism to send a JSON formatted FHIR resource to a [FHIR REST hook endpoint](https://www.hl7.org/fhir/subscription.html#2.46.6.1)

Publisher must:
- provide a mechanism to re-send the resource in the event of transient failure to send AND a mechanism to notify system administrators in the event of persistent failure to send.
- support multiple Subscriptions applying to the same resource

Publisher may:
- transform resources prior to publishing (_e.g._ to pseudonymise data) 

Publisher does not need to use a FHIR Subscription resource directly within the implementation, though these may be used to specify the Subscription.

## Subscriber (rest-hook)
Subscribers implement a [FHIR REST hook endpoint](https://www.hl7.org/fhir/subscription.html#2.46.6.1) that accepts PUT requests containing a FHIR resource.

Subscriber must:
- meet the requirements of a FHIR [update operation](https://www.hl7.org/fhir/http.html#update)
- be tolerant to receiving the same resource more than once
- respect any versioning information in resource in case changes arrive out of sequence

## Security (rest-hook)
- message will be sent via HTTPS

## Subscriber (secure-email)
Subscribers receive message by secure email (e.g. NHSmail)

# Reference implementation (rest-hook
A [reference implementation](https://github.com/BlackPearSw/fhir-stu3-subscription-resthook) is available to facilitate development.
