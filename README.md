# Awesome-Access-Permission-Management

# Awesome Access & Permission Management [![Awesome](https://awesome.re)](https://awesome.re)

Top Access Permission Management (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source access & permission management software, fine-grained authorization engines (ReBAC, ABAC, RBAC), Identity & Access Management (IAM) platforms, Privileged Access Management (PAM) tools, policy-as-code frameworks, and commercial SaaS platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Fine-Grained Authorization & Policy Engines (ReBAC, ABAC, RBAC)](#fine-grained-authorization--policy-engines-rebac-abac-rbac)
  - [Identity & Access Management (IAM) & SSO Platforms](#identity--access-management-iam--sso-platforms)
  - [Privileged Access Management (PAM) & Infrastructure Access](#privileged-access-management-pam--infrastructure-access)
  - [Authorization Libraries & Language SDKs](#authorization-libraries--language-sdks)
  - [Access Governance, Provisioning & Directory Sync (SCIM / LDAP)](#access-governance-provisioning--directory-sync-scim--ldap)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Fine-Grained Authorization & Policy Engines (ReBAC, ABAC, RBAC)

* [OpenFGA](https://openfga.dev) - High-performance, flexible authorization/permission engine built for developers and inspired by Google Zanzibar (CNCF Sandbox project). ([Source Code](https://github.com))
* [SpiceDB (AuthZed)](https://authzed.com) - Open-source, Google Zanzibar-inspired database system for creating and managing security-critical application permissions. ([Source Code](https://github.com))
* [Cerbos](https://cerbos.dev) - Open-source, stateless, context-aware authorization engine for implementing decoupled, policy-based access control across applications. ([Source Code](https://github.com))
* [Open Policy Agent (OPA)](https://openpolicyagent.org) - General-purpose, policy-based control engine enabling unified, context-aware authorization across the cloud-native stack using Rego. ([Source Code](https://github.com))
* [Ory Keto](https://ory.sh) - Open-source cloud-native permission and access control server implementing Google's Zanzibar relationship-based access control (ReBAC) model. ([Source Code](https://github.com))
* [Permify](https://permify.co) - Open-source Google Zanzibar-inspired authorization service for building scalable, fine-grained access control systems. ([Source Code](https://github.com))
* [Casbin](https://casbin.org) - Powerful and efficient open-source access control library supporting ACL, RBAC, ABAC, and ReBAC models across multiple programming languages. ([Source Code](https://github.com))
* [Cedar](https://cedarpolicy.com) - Open-source policy language and evaluation engine for expressing fine-grained permissions as easy-to-analyze policies, originally created by AWS. ([Source Code](https://github.com))
* [Topaz](https://topaz.io) - Open-source, self-hosted authorization service combining Open Policy Agent (OPA) with a Google Zanzibar-inspired directory model. ([Source Code](https://github.com))
* [OPAL (Open Policy Administration Layer)](https://opal.ac) - Open-source administration layer for Open Policy Agent (OPA) and Cedar that keeps policy engines synchronized with real-time data changes. ([Source Code](https://github.com))
* [Warrant](https://github.com) - Open-source, centralized authorization service providing fine-grained ReBAC, RBAC, and ABAC APIs.

### Identity & Access Management (IAM) & SSO Platforms

* [Keycloak](https://keycloak.org) - Open-source Identity and Access Management solution for modern applications and services supporting OpenID Connect, OAuth 2.0, SAML 2.0, and fine-grained authorization. ([Source Code](https://github.com))
* [Authentik](https://goauthentik.io) - Open-source Identity Provider focused on flexibility and versatility, supporting SSO, RBAC, conditional access policies, and SCIM provisioning. ([Source Code](https://github.com))
* [ZITADEL](https://zitadel.com) - Cloud-native, open-source identity infrastructure combining AuthN, AuthZ, RBAC, multi-tenancy, and audit trails in a single binary. ([Source Code](https://github.com))
* [Ory Kratos & Hydra](https://ory.sh) - Cloud-native, headless open-source identity management and OAuth 2.0 / OpenID Connect provider. ([Source Code](https://github.com))
* [Authelia](https://authelia.com) - Open-source authentication and authorization server providing two-factor authentication and single sign-on (SSO) for reverse proxies. ([Source Code](https://github.com))
* [Logto](https://logto.io) - Open-source Auth0 alternative offering modern identity infrastructure, RBAC, multi-tenant organizations, and pre-built UI components. ([Source Code](https://github.com))
* [Casdoor](https://casdoor.org) - Open-source UI-first Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, and LDAP. ([Source Code](https://github.com))
* [Gluu Server / Janssen Project](https://jans.io) - Linux Foundation open-source cloud-native identity and access management software suite for OAuth, OIDC, UMA, and FIDO. ([Source Code](https://github.com))
* [FusionAuth](https://fusionauth.io) - Developer-centric authentication and authorization platform with a free community edition supporting RBAC, JWTs, and multi-tenancy.

### Privileged Access Management (PAM) & Infrastructure Access

* [Teleport](https://goteleport.com) - Open-source identity-native infrastructure access platform providing certificate-based SSH, Kubernetes, database, and web access with RBAC. ([Source Code](https://github.com))
* [HashiCorp Boundary](https://boundaryproject.io) - Open-source identity-based access management tool for dynamic infrastructure without managing SSH keys or VPN credentials. ([Source Code](https://github.com))
* [Apache Guacamole](https://apache.org) - Clientless remote desktop gateway supporting standard protocols like VNC, RDP, and SSH with centralized user permissions. ([Source Code](https://github.com))
* [JumpServer](https://jumpserver.org) - Open-source Privileged Access Management (PAM) bastion host supporting SSH, RDP, Kubernetes, and database session auditing. ([Source Code](https://github.com))
* [Pritunl Zero](https://pritunl.com) - Open-source Zero Trust beyond-corp system providing secure access to internal web applications and SSH servers without a VPN. ([Source Code](https://github.com))
* [NetBird](https://netbird.io) - Open-source Zero Trust networking platform combining WireGuard-based mesh VPN with centralized access control policies and SSO integration. ([Source Code](https://github.com))
* [Headscale](https://headscale.net) - Open-source, self-hosted implementation of the Tailscale control server for managing peer-to-peer ACLs and device permissions. ([Source Code](https://github.com))

### Authorization Libraries & Language SDKs

* [Oso (Python / Rust / Node / Go)](https://osohq.com) - Open-source batteries-included authorization library for building RBAC, ReBAC, and ABAC directly into applications using the Polar policy language. ([Source Code](https://github.com))
* [CASL](https://js.org) - Isomorphic authorization JavaScript library which restricts what resources a given client is allowed to access in frontend and backend apps. ([Source Code](https://github.com))
* [AccessControl (Node.js)](https://github.com) - Role and Attribute-Based Access Control (RBAC & ABAC) library for Node.js and Express.
* [CanCanCan](https://github.com) - Authorization library for Ruby and Ruby on Rails which restricts what resources a given user is allowed to access.
* [Pundit](https://github.com) - Minimal authorization through OO design and pure Ruby classes for Ruby applications.
* [django-guardian](https://github.com) - Implementation of per-object permissions for Django on top of its native authentication backend.
* [Spring Security](https://spring.io) - Comprehensive authentication and fine-grained method/URL access-control framework for Java and Spring applications. ([Source Code](https://github.com))

### Access Governance, Provisioning & Directory Sync (SCIM / LDAP)

* [MidPoint (Evolveum)](https://evolveum.com) - Comprehensive open-source Identity Governance and Administration (IGA) platform for automated user provisioning, role mining, and access reviews. ([Source Code](https://github.com))
* [Apache Syncope](https://apache.org) - Open-source system for managing digital identities in enterprise environments with provisioning, workflow, and compliance capabilities. ([Source Code](https://github.com))
* [FreeIPA](https://freeipa.org) - Integrated security information management solution combining Linux (Fedora), 389 Directory Server, MIT Kerberos, NTP, DNS, and Dogtag certificate system. ([Source Code](https://github.com))
* [OpenLDAP](https://openldap.org) - Open-source implementation of the Lightweight Directory Access Protocol (LDAP) for centralized directory and group permissions. ([Source Code](https://openldap.org))
