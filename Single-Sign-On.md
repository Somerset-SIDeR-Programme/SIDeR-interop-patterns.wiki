# Maturity
Initial proposal

# Motivation
Users do not wish to manage and use multiple credentials when navigating data held in disparate systems. At the same time, these systems must only provide access to authenticated and authorised users.

# Questions
Inline
# Implementation
## SSO Service
SIDeR organisations implement SSO server using Keycloak to abstract multiple local solutions e.g. AD.

## Token

## Use
### Client
How does a client get a token?

### Url
The requestor may provide an authentication token within a url:

   `https://sider.nhs.uk/fhir/Patient?auth=<server>|<token_b64>`

Q: Does token tell us the issuing server?

### Service endpoint
The requestor must provide an authentication token in an http header.

- The endpoint must reject any requests without an authentication token.
- The endpoint must reject any requests with an invalid authentication token.
- The endpoint must reject any requests where the authentication token does not provide authorisation to execute the request.