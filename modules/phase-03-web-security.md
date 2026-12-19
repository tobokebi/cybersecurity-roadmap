# Phase 3 — Web and Application Security

**Level:** Intermediate | **Duration:** 8 weeks

## Web foundations
Learn HTTP requests and responses, methods, status codes, headers, cookies, sessions, browser storage, TLS, APIs and SQL.

Resources: [MDN](https://developer.mozilla.org/), [HTTP Semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), [PortSwigger Academy](https://portswigger.net/web-security).

## Core security topics
- Access control and server-side authorization.
- Authentication, session lifecycle and MFA.
- Injection prevention and parameterized queries.
- XSS prevention and contextual output encoding.
- CSRF defenses and cookie attributes.
- File upload validation and storage isolation.
- Rate limiting and abuse prevention.
- Secure error handling and audit logging.
- Dependency and secret management.

Standards: [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/), [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/).

## Authorized practice
Use [PortSwigger Academy](https://portswigger.net/web-security) or run [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) locally according to its documentation. Do not transfer lab techniques to real services without explicit authorization.

For each lab, record the objective, scope, observed behavior, root cause, impact within the lab, recommended fix and how the fix was verified.

## Secure-development project
Build or review a small application with server-side authorization, secure password handling, parameterized database access, input validation, output encoding, secure session cookies, rate limits, safe logging and tests.

Checkpoint: explain authentication vs authorization, why client-side checks are insufficient and how parameterized queries reduce injection risk.
