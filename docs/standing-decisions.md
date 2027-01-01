# Standing decisions

This page records product decisions for oidc-auth-server. Rules about how work is planned, reviewed and merged are in [mjs-project-template docs/workflow.md](https://github.com/jwilleke/mjs-project-template/blob/master/docs/workflow.md).

## Scope

- The standalone server ships as a separate npm package in the same repository, as a workspace, while the library stays lean. Decided on 2026-10-09.
- The UI is a small single-page app for sign-in, consent, account and admin. The spec adds single-page-app security guardrails: no tokens in browser storage, a backend-for-frontend session cookie, a strict content security policy, and CSRF protection. Decided on 2026-10-09.
- Client ID metadata documents stay an optional feature. LDAP was dropped entirely. Postgres ([#28](https://github.com/jwilleke/oidc-auth-server/issues/28)) is out of the epic. Decided on 2026-10-09.
