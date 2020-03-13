# Maturity
Standard

# Motivation
[Cross-Origin Resource Sharing](https://www.w3.org/TR/cors/) allows browser to make complex HTTP requests to servers located on a different domain (e.g. from the pyrusapps.blackpear.com domain to a fhir endpoint's).

# Implementation
When the application makes a request to the FHIR endpoint, a [preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) will be made. This will happen for every call made to the FHIR endpoint, so requests to a FHIR endpoint would, for example, look like:
```