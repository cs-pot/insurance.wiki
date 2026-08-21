# Spike: Evaluate Authorization & Authentication Approach

### **Goal**

Investigate and recommend an authentication and authorization approach for an enterprise B2B web application with two user roles:

- Company Administrator
- Employee

The solution should be secure, maintainable, scalable, and suitable for future integrations such as SSO, MFA, and social login if required.


## **Options Comparison**

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| **Option** | **Free Plan / Cost** | **Unique Advantage** | **Pros** | **Cons / Risks** | **Complexity** |
| Custom authentication inside the application | No license cost, but high development and maintenance cost | Full control over implementation | Flexible, no vendor dependency, application roles can be fully customized | High security risk; password storage, MFA, token handling, password reset, auditing and brute-force protection must be implemented manually | High |
| Auth0 | Free plan available; paid plans required for advanced/enterprise usage | Fastest implementation and best developer experience | Universal Login, SDKs, social login, SSO, MFA, RBAC support, good documentation, managed infrastructure | Vendor lock-in; advanced B2B/enterprise features may become paid later | Low–Medium |
| Microsoft Entra ID | Free tier exists; advanced enterprise features require paid licenses | Best fit for companies already using Microsoft 365 / Azure | Strong enterprise SSO, MFA, corporate account support, Microsoft ecosystem integration | Less flexible for customers using different identity providers; configuration may be more enterprise-heavy | Medium |
| Amazon Cognito | Free tier available; pricing depends on monthly active users and features | Best fit for AWS-based applications | Scalable, integrates well with AWS services, supports federation and social login | Less friendly developer experience compared to Auth0; most useful inside AWS ecosystem | Medium |
| Keycloak | Free and open-source; infrastructure cost only | Maximum control with no license cost | Supports OIDC, OAuth2, SAML, SSO, MFA, LDAP, RBAC, custom themes and self-hosting | Team is responsible for hosting, updates, monitoring, backups and security maintenance | Medium–High |


## **Role-Based Access Control**

The application requires two roles:

- `COMPANY_ADMIN`
- `EMPLOYEE`

The recommended approach is to use Auth0 mainly for authentication and identity management, while storing application-specific business roles in our own database.

Example:

users

- id

- auth0\_user\_id

- email

- company\_id

- role

- status

- created\_at

Auth0 authenticates the user and provides a secure identity token. The backend then uses the Auth0 user identifier, usually the `sub` claim from the token, to find the user in the application database and apply the correct role-based authorization logic.

This keeps business authorization independent from the identity provider. For example, roles such as `COMPANY_ADMIN` and `EMPLOYEE`, company membership and account status remain controlled by the application.

**Security Considerations**

Custom authentication introduces the highest security risk because the team would need to implement and maintain:

- password hashing and storage;
- password reset flows;
- MFA;
- session management;
- token generation and validation;
- brute-force protection;
- email verification;
- audit logging;
- account recovery;
- secure logout and refresh token handling.

Using Auth0 reduces these risks because authentication is handled by a specialized managed identity provider.

Authorization must still be enforced on the backend. UI-level checks are not enough. Every protected API endpoint should validate the access token and check the user's role before allowing access.






## **Recommendation**

The recommended solution is **Auth0**.

Auth0 provides the best balance between development speed, security, maintainability and future scalability for this B2B application.

Key reasons for recommending Auth0:

- It significantly reduces implementation time.
- It provides ready-to-use authentication flows through Universal Login.
- It supports SSO and MFA.
- It supports OAuth 2.0, OpenID Connect and SAML.
- It supports social login and enterprise identity providers.
- It has strong SDK and documentation support.
- It is a managed service, so the team does not need to maintain authentication infrastructure.
- It allows the application to keep business-specific roles in its own database.

Auth0 is especially suitable for this project because the application has a simple initial role model with only two roles, but may later require enterprise features such as SSO, MFA, social login or integration with external identity providers.
