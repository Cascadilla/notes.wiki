# Chapter 1
.Net class to represent the identity of authenticated caller: `ClaimsPrincipal` class in `System.Security.Claims` namespace.

# Chapter 2
## Claims-based identity

Identity providers (IdP): authority

An application that trusts an IdP: relying party

IdP metadata: unique identifier, specific endpoint, X.509 certificate

Token: a satisfying representation of the successful outcome of an authentication operationa, which can be verified simply by knowing the IdP's coordinates (identifier, singature-verification key) without requiring any special network sauce.

User's identity is the collection of attributes that are relevant for the application's context.

After an attribute is serialized into a signed token, it becomes a claim.

Token format examples: SAML, JWT.

## Round-trip web apps, first-generation protocols
Session-cookie approach works well for single domain: browsers save cookies per domain and automatically include them whenever a request to the corresponding domain is made.

SAML: Security Assertion Markup Language, solves cross-domain SSO problem.

WS-Federation: another web sign-on protocol.




