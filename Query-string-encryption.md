# Maturity
Initial proposal

# Motivation
Within an http request, the query string can contain personal identifiable data. If the query string is available to an unauthorised user (_e.g._ within log files, on proxy servers, in browser history) they may be able to identify the patient and hence triangulate further information about the individual. For example, consider:

   `https://sider.nhs.uk/fhir/Patient?family=Smith&birthdate=1971-01-01`

By encrypting the query string, the requestor can ensure that only the intended recipient can view the personal identifiable data. For example:

   `https://sider.nhs.uk/fhir/Patient?enc=LKJHADF8HGL2398ADFJDFKDF456`

# Questions
## Key distribution
Need to securely distribute encryption keys. Can we use asymmetric encryption?

The endpoint is configured with a private-public key pair. The private key (required for decryption) is held securely on the endpoint infrastructure. The public key (required for encryption) is published within the endpoint [CapabilityStatement](https://www.hl7.org/fhir/capabilitystatement.html) in the [$.rest.security](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.rest.security.certificate) section

For example:

   `https://sider.nhs.uk/fhir/`

Would return:
````
  {
    "resourceType": "CapabilityStatement",
    ...
    "rest": [
      {
        "mode": "server",
        "security": {
          "certificate": [
            {
              "type": "text/plain",
              "blob": "ASDFLKYUFDNSDFGJKLASDFIU...LSDAFLJKSDFJ"
            }
          ]
        }
      }
    ]
  }
````

## Encryption algorithm
Which algorithm? RSA?

# Implementation
## All endpoints
The endpoint must only respond to https, with encryption meeting or exceeding NHS cryptographic standards (TLS1.1, TLS1.2, 256bit keys).

The endpoint should handle the request using a query with the `enc` key replaced with the decrypted key|value pairs. For the example above, a request to `https://sider.nhs.uk/fhir/Patient?enc=LKJHADF8HGL2398ADFJDFKDF456` should be handled as if it were a request to `https://sider.nhs.uk/fhir/Patient?family=Smith&birthdate=1971-01-01`.

The endpoint should retain all other keys within the query. For example, `https://sider.nhs.uk/fhir/Patient?enc=LKJHADF8HGL2398ADFJDFKDF456&_count=5` should be handled as `https://sider.nhs.uk/fhir/Patient?family=Smith&birthdate=1971-01-01&_count=5`.

## Service endpoints
If the service cannot expand the `enc` key within the query string, it will return `400 Bad request`.

## App endpoints
If the app cannot expand the `enc` key within the query string, it will display an error message to the user.

 





