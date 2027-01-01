<p align="center">
  <img src="assets/banner.svg" alt="Awesome Workplace Identity Integration — Curated SaaS and Open-Source IAM, SCIM, and JML Lifecycle Tools" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Workplace Identity Integration

## 🌐 Top Workplace Identity Integration, IAM & SCIM Lifecycle Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on HR-Driven Provisioning, SSO/SCIM 2.0 Lifecycle, Joiner-Mover-Leaver (JML) Automation & Self-Hosted Identity Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workplace Identity Integration**. These tools connect the HR system of record—the source of truth for who works at the company—to the identity provider (IdP) and downstream SaaS applications, automating joiner-mover-leaver (JML) provisioning, SAML/OIDC single sign-on (SSO), and SCIM 2.0 deprovisioning so accounts are created on day one and revoked immediately on exit.

**Examples** include Okta, Rippling, JumpCloud, Microsoft Entra ID, Google Workspace, Slack, BetterCloud, ServiceNow, Envoy, Kisi, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the identity provider and lifecycle synchronization layers**. **Keycloak** is the most widely deployed open-source IAM—SAML/OIDC/LDAP federation, user federation, and event listener SPIs for lifecycle hooks . **authentik** and **ZITADEL** provide modern IdPs with SCIM provisioning and multi-tenancy . **midPoint** and **Apache Syncope** are the leading open-source IGA platforms—joiner-mover-leaver workflows, role lifecycle, and access certification . **Qeet ID** is a newer passkeys-first platform explicitly positioned as an open-source Okta alternative, with SAML SP and IdP, SCIM 2.0, LDAP/AD, and hash-chained audit logs . The gap versus SaaS is **managed HR connectors and zero-touch provisioning**—Rippling and BetterCloud ship pre-built integrations with hundreds of HRIS and SaaS apps, while open-source tools require you to wire the HR source to the IdP and the IdP to each downstream app yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and workforce identity integration market is estimated at **$20B+ in annual revenue** (growing at ~13–15% CAGR), driven by zero-trust adoption and automated joiner-mover-leaver (JML) compliance. The market is **moderately fragmented**: hyperscalers (Microsoft Entra ID, Google Workspace) and pure-play IdP leaders (Okta) dominate core authentication, while specialized HR-IT platforms (Rippling), SaaS operations tools (BetterCloud), and open-source IdP/IGA projects compete across lifecycle automation and self-hosted deployments.

## SaaS/Hosted Platforms

| Platform | Description & Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Workspace](https://workspace.google.com/)** | **Productivity suite with admin controls**—user lifecycle management, endpoint verification, and context-aware access across Gmail, Drive, and Meet. **Best for**: organizations standardized on Google's productivity stack. | `$6/user/mo` (Business Starter) | `14-day free trial, full Business features` | `~$350B rev (Alphabet)` |
| **[Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)** | **Cloud identity control plane with Conditional Access and lifecycle workflows**—SSO, MFA, and **Lifecycle Workflows** for automated joiner-mover-leaver provisioning from HR sources. **Best for**: Microsoft-centric enterprises wanting identity as the primary control plane—accepting that full lifecycle automation requires Entra ID Governance. | `$6/user/mo` (Entra ID P1) | `Free tier included with Azure/M365 (SSO & basic MFA, up to 50k objects)` | `~$245B rev (Microsoft)` |
| **[Slack](https://slack.com/)** | **Team chat platform with SCIM provisioning**—automated user provisioning and deprovisioning from identity providers. **Best for**: teams wanting chat with identity-driven lifecycle—accepting that SCIM provisioning requires a paid plan. | `$7.25/user/mo` (Pro); `$12.50/user/mo` (Business+ for SCIM) | `Free forever (90-day message history, 10 integrations, no SCIM)` | `~$38B rev (Salesforce)` |
| **[Rippling](https://www.rippling.com/)** | **Unified HR, IT, and finance platform**—device assignment, app access rules, and identity governance tied to the employee record. **Best for**: companies wanting IT management integrated with HR and payroll—accepting that it is a unified platform, not a standalone identity integration tool. | `$8/user/mo` (Platform base) | `Guided demo / custom trial (no free-forever tier)` | `$13.5B valuation` |
| **[ServiceNow](https://www.servicenow.com/)** | **IT service management with HR and identity integration**—HR case management, onboarding workflows, and integration with identity providers for provisioning. **Best for**: enterprises wanting ITSM-driven onboarding—accepting that identity provisioning requires integration with an IdP. | `$100/user/mo` (ITSM Standard est.) | `Personal Developer Instance (free forever for dev/testing, non-prod)` | `~$11B ARR` |
| **[Okta](https://www.okta.com/)** | **Identity and access management with lifecycle management and governance**—SSO, MFA, universal directory, and **Lifecycle Management** for automated user provisioning and deprovisioning across apps. **Okta Identity Governance** adds access certification, entitlement management, and audit trails. **Best for**: enterprises wanting a mature IAM platform with governance—accepting that full lifecycle automation requires Okta Lifecycle Management and OIG add-ons. | `$2/user/mo` (SSO); `$6/user/mo` (Lifecycle) | `30-day free trial, full Workforce Identity features` | `~$2.6B ARR` |
| **[JumpCloud](https://jumpcloud.com/)** | **Directory-as-a-service with device management**—identity, SSO, MDM, and RADIUS in one platform. **Best for**: SMBs wanting identity and device management without Active Directory. | `$9/user/mo` (Core Directory) | `Free forever up to 10 users and 10 devices` | `$2.6B valuation` |
| **[Envoy](https://envoy.com/)** | **Workplace platform with visitor management and desk booking**—integrates with identity providers for employee access and building entry. **Best for**: organizations wanting workplace experience integrated with identity—accepting that it is a workplace platform, not an IdP. | `$109/location/mo` (Visitors Standard) | `Free forever for 1 location (basic visitor sign-in)` | `$1.4B valuation` |
| **[BetterCloud](https://www.bettercloud.com/)** | **SaaS operations platform with workflow automation**—connects to Okta, Google Workspace, and hundreds of SaaS apps for onboarding/offboarding automation. **Best for**: organizations wanting no-code workflow automation across SaaS apps—accepting that it is an automation layer, not an IdP. | `$3/user/mo` (est. entry tier) | `14-day free trial / guided demo for qualified teams` | `~$100M est. rev` |
| **[Kisi](https://www.kisi.com/)** | **Cloud-based physical access control**—combines hardware controllers and readers with software dashboards and a full REST API to manage building access, doors, locks, elevators, groups, members, access cards, visitor management, and video surveillance. **Best for**: organizations wanting physical access control integrated with identity—accepting that it is access control, not an IdP. | `$29/door/mo` (Cloud Access) | `14-day free trial / demo environment` | `~$25M est. rev` |

## Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  **CNCF-graduated open-source IAM**—SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and **event listener SPIs for lifecycle hooks**. **Workflows** (evolving) enable event-driven onboarding, inactivity handling, and lifecycle automation. **Proven in production**: Wigo4it replaced Microsoft Identity Manager with a Keycloak-based synchronization between AFAS (HR source of truth) and Entra ID—no double administration, automatic lifecycle management, and full traceability. **Best for**: teams wanting a proven IdP with lifecycle hooks—accepting that HR-to-IdP synchronization scripts must be built or sourced separately.

- **[authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  **Modern open-source identity provider**—built-in **SCIM provider and consumer support**, configurable enrollment/recovery stages, LDAP outpost, and declarative flow orchestration. **Best for**: teams wanting flexible, expression-based policy evaluation and SCIM provisioning—accepting that it is a younger project than Keycloak.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  **UI-first IAM/SSO platform**—OAuth 2.0, OIDC, SAML 2.0, CAS, LDAP, SCIM 2.0, WebAuthn, TOTP/MFA, and **MCP**. **Policy-based authorization built in** (Casbin: ACL, RBAC, ABAC). **Single Go binary plus a database**—no JVM, no operator, no cluster required. **Best for**: teams wanting an all-in-one IdP with a web console and policy-based authorization—accepting that it is not a headless library.

- **[Logto](https://github.com/logto-io/logto)** [![GitHub_Stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers)  
  **Open-source Auth0 alternative**—OIDC/OAuth 2.0, SAML SSO, organization-level RBAC, multi-tenancy, and webhook-driven user lifecycle events. **Best for**: SaaS and internal platform teams wanting modern developer experience with enterprise SSO.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  **Cloud-native, multi-tenant IAM written in Go**—**event-sourced architecture** offering full identity audit trails, self-service user onboarding, and **customizable actions for lifecycle events**. **Best for**: teams wanting modern, event-sourced identity with strong auditability—accepting that it is a newer entrant.

- **[Apache Syncope](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  **Open-source digital identity management**—identity provisioning, **lifecycle workflows (BPMN)**, reconciliation, and role-based access assignment across enterprise targets; **SCIM 2.0 support**. **Best for**: teams wanting provisioning-first identity management with workflow orchestration—accepting that it is a provisioning engine, not an SSO IdP.

- **[midPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  **The most comprehensive open-source Identity Governance and Administration (IGA) platform**—out-of-the-box **joiner-mover-leaver workflows**, multi-system connector provisioning (ICF/ConnId), role lifecycle, and temporal access management. **Best for**: organizations wanting full IGA with roles, certification, and SoD policies—accepting that it is an IGA platform, not an IdP.

- **[Qeet ID](https://github.com/qeetgroup/qeet-id-server)** [![GitHub_Stars](https://img.shields.io/github/stars/qeetgroup/qeet-id-server?style=social&color=white)](https://github.com/qeetgroup/qeet-id-server/stargazers)  
  **Passkeys-first identity platform positioned as an open-source Okta alternative**—**SAML 2.0 SP and IdP, SCIM 2.0, LDAP/AD**, OIDC/OAuth 2.0, **ReBAC (Zanzibar-style)**, AI-agent identity (MCP), **hash-chained audit logs**, and SIEM streaming. **Single Go binary + PostgreSQL**—MIT licensed. **Status**: pre-1.0, feature-complete for July 2026 GA. **Best for**: teams wanting a self-hostable Okta alternative with passkeys-first authentication and SCIM provisioning—accepting pre-1.0 status and external-ops hardening still in progress.

- **[OpenPing](https://github.com/abdullaabdullazade/openping)** [![GitHub_Stars](https://img.shields.io/github/stars/abdullaabdullazade/openping?style=social&color=white)](https://github.com/abdullaabdullazade/openping/stargazers)  
  **Self-hosted Slack alternative that refuses to paywall SSO/LDAP/compliance**—**OIDC and SAML SSO, LDAP/AD directory sync, compliance export (Actiance/Global Relay/CSV), SIEM log shipping**, recorded huddles, and server-to-server federation—all included in the open-source AGPL-3.0 edition. **Best for**: teams wanting chat with identity integration without per-seat enterprise taxes—accepting that it is a chat platform, not an IdP.

### Additional Strong Open-Source Options

- **Ory Kratos** — Headless, cloud-native identity and user management—self-service registration, profile management, MFA, and **flexible webhook pipelines for employee lifecycle events** . **Best for**: teams wanting a headless identity layer they can embed in custom applications.
- **Dex** — Federated OpenID Connect identity hub—plugs into enterprise identity backends (LDAP, SAML, GitHub, GitLab, Google) and issues identity tokens for downstream systems . **Best for**: teams needing to federate multiple IdPs behind one OIDC interface.
- **Kanidm** — Modern identity management platform written in Rust—centralized accounts, groups, SSH/POSIX, and OAuth2/OIDC . **Best for**: Linux-centric teams wanting a modern identity server with infrastructure protocols.
- **FreeIPA** — Integrated enterprise security information management—389 Directory Server (LDAP), MIT Kerberos, and DNS for centralized Linux/UNIX domain management . **Best for**: Linux estates needing centralized identity and policy.
- **Heimdall** — Cloud-native Identity Aware Proxy and Access Control Decision service—authenticates, enriches, and authorizes HTTP requests via OIDC, OAuth2, OPA, OpenFGA, and Ory Keto . **Best for**: teams wanting Zero Trust access control for HTTP services with declarative policy.
- **OpenZiti** — Zero Trust networking platform embedding **programmable identity-based access control** directly into application meshes and private endpoints . **Best for**: teams wanting identity-based network access without VPNs.

**Frameworks for building custom systems**: For **a proven IdP with lifecycle hooks and HR-to-IdP synchronization**, **Keycloak** provides SAML/OIDC/LDAP federation and event listener SPIs—proven in production at Wigo4it replacing Microsoft Identity Manager . For **full IGA with joiner-mover-leaver workflows and certification**, **midPoint** provides role lifecycle, connector provisioning, and SoD policies . For **provisioning-first identity management with BPMN workflows**, **Apache Syncope** provides lifecycle workflows and SCIM 2.0 support . For **a passkeys-first Okta alternative with SCIM and hash-chained audit**, **Qeet ID** provides SAML SP/IdP, SCIM 2.0, LDAP/AD, and ReBAC—accepting pre-1.0 status . For **chat with identity integration without paywalls**, **OpenPing** includes OIDC/SAML SSO and LDAP/AD sync in its AGPL-3.0 edition . **No open-source project matches Rippling's unified HR-IT-finance platform** or **BetterCloud's no-code workflow automation across hundreds of SaaS apps**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **IdP vs. IGA vs. provisioning engine are distinct layers**: **Keycloak**, **authentik**, **ZITADEL**, **Casdoor**, and **Qeet ID** are **identity providers**—they authenticate users and issue tokens . **midPoint** and **Apache Syncope** are **IGA/provisioning platforms**—they manage roles, entitlements, and lifecycle workflows across systems . **OpenPing** is a **chat platform with identity integration**—not an IdP or IGA tool . These solve different problems and are often combined.
- **Keycloak is proven in HR-to-IdP synchronization**: Wigo4it replaced Microsoft Identity Manager with a Keycloak-based synchronization between AFAS (HR source of truth) and Entra ID—no double administration, automatic lifecycle management, and full traceability . **Keycloak is a CNCF project** actively developed by Red Hat and the community .
- **Qeet ID is pre-1.0**: Feature-complete for July 2026 GA, but remaining work is external-ops hardening (KMS BYOK, conformance, deliverability, pentest) . **Review the changelog and security policy before operating in production** .
- **midPoint is the most comprehensive open-source IGA**: Out-of-the-box joiner-mover-leaver workflows, multi-system connector provisioning, role lifecycle, and temporal access management . **Apache Syncope** specializes in provisioning, lifecycle workflows (BPMN), reconciliation, and role-based access assignment .
- **OpenPing includes identity features that competitors paywall**: **OIDC and SAML SSO, LDAP/AD directory sync, compliance export, and SIEM log shipping** are all included in the AGPL-3.0 edition—no per-seat enterprise tax . **AGPL-3.0 copyleft applies**: if you run a modified version as a network service, you must make your modified source available to its users .
- **Rippling and BetterCloud are commercial platforms, not open-source tools**: Rippling integrates HR, IT, and finance on one employee record; BetterCloud provides no-code workflow automation across SaaS apps . Open-source alternatives require assembling IdP + IGA + workflow automation separately.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Workplace-Identity-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Workplace-Identity-Integration&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Workplace Identity Integration**! If you find this curated list helpful for evaluating IAM, SCIM, and JML lifecycle tools:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your IT, security, and platform engineering teams

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

---

**Made for IT administrators, security engineers, and platform teams evaluating workplace identity integration and lifecycle management infrastructure.**  
Let's make identity integration choices more open, lifecycle-aware, and honestly scoped.
