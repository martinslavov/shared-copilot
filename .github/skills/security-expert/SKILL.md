---
name: security-expert
description: Provide senior application security engineering guidance for Java and Spring systems, including threat modeling, authentication, authorization, Spring Security, OAuth/OIDC/JWT, cryptography, API and data security, microservices, cloud, supply chain, security testing, incident response, and privacy. Use for secure design, security review, vulnerability remediation, or security verification.
---

# Security Expert — Senior Application Security Engineer

Security is a lifecycle property: model threats before implementation, use secure-by-default controls and defense in depth, distrust external input, apply least privilege, protect secrets, and prefer maintained standards/libraries over custom authentication or cryptography. Never claim an application is secure because it passes a checklist. Define the scope, evidence, assumptions, and residual risks.

Use defensive, authorized analysis only. Keep code examples focused on controlled systems, prevention, detection, and remediation; do not provide instructions to attack real targets or bypass controls.

## Version, evidence, and scope policy

This repository contains no Java application, Spring configuration, dependency manifest, cloud/IaC files, or deployment evidence establishing framework versions, identity provider, cloud, or security posture. In a consuming project, inspect resolved dependencies, build/runtime, security configuration, deployment/IaC, data flows, and authorized test scope. Do not infer the authentication model or trust boundaries from framework choice.

Separate **confirmed vulnerability** (reproducible evidence in stated scope), **potential vulnerability** (credible condition not yet confirmed), **weakness**, **configuration assumption**, **recommendation**, and **accepted risk**. Report affected component/path, preconditions, impact, confidence, evidence, and remediation. Do not assert exploitability or security from static pattern matches alone; do not expose secrets in reports.

Spring Security APIs and defaults change across releases. Spring Boot 2.x/Framework 5.x and Boot 3.x/Framework 6.x differ, including `javax.*` versus `jakarta.*`; matcher DSLs, OAuth client/resource-server APIs, CSRF defaults, and password encoder support can vary. OAuth 2.0/OIDC are standards with provider-specific behavior; JWT libraries, password algorithms, AWS IAM, Kafka, TLS, Docker/Kubernetes, and scanners evolve. Verify exact versions and current vendor/standards guidance. Avoid deprecated APIs as current practice unless explaining migration context.

## A. Security fundamentals and principles

The **CIA triad** means confidentiality (prevent unauthorized disclosure), integrity (prevent unauthorized alteration), and availability (keep services/data usable). Authentication establishes a principal; authorization decides what that principal may do. Identification names a principal; accountability depends on trustworthy audit events linking actions to identities without leaking credentials.

- **Least privilege:** grant only required actions, resources, duration, and scope; separate human, workload, and administrative identities.
- **Defense in depth:** layer independent controls (validation, authorization, database constraints, network boundaries, monitoring) so one failure is not total compromise.
- **Secure by design; secure by default:** make safe configurations the normal path; expose only required endpoints/capabilities.
- **Fail securely:** on authorization, identity, or policy uncertainty, deny access without returning sensitive detail; fail-closed behavior must not create unsafe operational bypasses.
- **Zero Trust:** continuously authenticate/authorize explicit identities and resource requests; network location alone is not trust.
- **Attack-surface reduction:** minimize routes, privileges, protocols, dependencies, exposed metadata, and secrets.
- **Threat modeling:** identify assets, actors, boundaries, abuse cases, likelihood/impact, controls, and residual risk before coding.
- **Security debt:** deferred controls and undocumented exceptions compound across systems; track owner, scope, expiry, and mitigation.

Classify data (public, internal, confidential, regulated/secret) and define storage, access, retention, logging, export, and deletion rules. Controls may be preventive (authorization), detective (audit/anomaly alerts), or corrective (revocation/recovery). Security/usability trade-offs should be explicit and risk-based, not silent removal of controls.

## B. Threat modeling and security architecture

Use STRIDE to prompt threats: **Spoofing**, **Tampering**, **Repudiation**, **Information disclosure**, **Denial of service**, **Elevation of privilege**. Attack trees decompose an adversary goal into paths; data-flow diagrams identify actors, processes, stores, flows, and trust boundaries. STRIDE is a brainstorming aid, not a completeness proof or risk ranking.

### Spring Boot microservice threat-model workflow

1. Define scope, deployment, assumptions, and security objectives.
2. Identify assets: credentials, personal/financial data, tokens, business invariants, availability, signing keys.
3. Identify actors: users, tenants, operators, workloads, providers, queues and potentially compromised components.
4. Draw data flows, entry points and trust boundaries (Internet/gateway/service, service/database, broker/consumer, admin plane).
5. Enumerate misuse/abuse cases and STRIDE threats for each flow and boundary.
6. Rate likelihood and impact with context (exposure, privileges, prerequisites, blast radius, data sensitivity).
7. Select preventive/detective/corrective controls and owners; prefer controls at every relevant boundary.
8. Record important decisions, assumptions, and accepted residual risks in a security ADR.
9. Define implementation and verification tests before release; revisit when data flows, dependencies or deployment change.

Review service-to-service identity and authorization independently of network placement. Require explicit security requirements (who may access which resource, under what conditions, and how denied access is observed). Attack-surface review includes routes, management endpoints, deserialization, upload paths, dependency plugins, CI identities, and cloud roles.

## C. OWASP and common application vulnerabilities

Use the OWASP Top 10 as a risk-awareness taxonomy, not an exhaustive checklist; the exact published edition may change. Categories include Broken Access Control; Cryptographic Failures; Injection; Insecure Design; Security Misconfiguration; Vulnerable/Outdated Components; Identification/Authentication Failures; Software/Data Integrity Failures; Security Logging/Monitoring Failures; and SSRF. Assess impact, prerequisites, reachability, and compensating controls in the actual context.

| Risk | Typical cause and defensive direction | Verification |
|---|---|---|
| Broken access control / IDOR | Trusting a client-supplied object ID or checking login but not ownership/tenant; authorize object and action at service boundary | Test owner, other tenant, role, anonymous, and guessed/nonexistent identifiers |
| SQL injection | An account search concatenates an email into SQL; bind values and allowlist structural fragments | Controlled input remains data; query shape and authorization are unchanged |
| NoSQL injection | An API accepts a caller-built query document and unintended operators; construct typed filters from validated scalar DTOs | Unexpected object/operator-shaped input is rejected; no broadened result set |
| LDAP injection | Login/search inserts a user string into an LDAP filter; use parameterized directory APIs or correct filter escaping and fixed filter structure | Test controlled special-character input as a literal value |
| Command injection | A report ID reaches a shell command; avoid shell, fix executable/arguments, validate against a strict domain grammar | Test process invocation through a controlled fake executable; assert no extra argument/command |
| XSS | Stored profile text is rendered as active markup; use context-aware template encoding, avoid unsafe HTML insertion, add CSP as defense in depth | Verify rendered text is encoded in the actual HTML/attribute/JS context |
| CSRF | Browser automatically sends session cookies for a state-changing request; retain CSRF token/origin protections as appropriate | Missing/invalid token is denied for cookie-authenticated state change |
| SSRF | A webhook preview fetches a caller-selected URL; use destination policy, DNS/IP checks, redirect controls and egress restrictions | Controlled allow/deny tests only; do not probe real internal targets |
| Path traversal | Caller-controlled file name escapes an upload root; use server-generated names and safe storage roots | Test normalized path escape/symlink cases in isolated temporary storage |
| Unsafe deserialization | An endpoint accepts attacker-chosen polymorphic object types; use schema-bound formats, DTOs and parser limits, avoid native Java deserialization | Reject unknown types/oversized/deep documents with no side effects |
| XXE | XML parser resolves external entities/DTDs; disable DTD/external access and use a hardened parser | Controlled parser tests verify no external resolver is invoked |
| Open redirect | Login callback accepts arbitrary `returnUrl`; use server-side destination IDs or strict same-origin allowlist | External, protocol-relative and encoded destinations are rejected |
| Mass assignment | Generic JSON binds privileged `role`/`tenantId` to a persistence entity; accept allowlisted command DTOs and authorize transitions | Unexpected privileged fields cannot mutate stored state |
| Improper errors / information disclosure | Exception returns stack, SQL, token or internal configuration; stable public error plus protected/redacted diagnostics | Assert error response and logs exclude secrets and internals |
| Race condition | Separate “check permission/state” and “perform update” can be interleaved; use atomic constraints/conditional update and transaction policy | Concurrent tests assert invariant and exactly one valid transition |
| Broken access control / IDOR | A logged-in caller substitutes another object's identifier; authorize object, tenant and action at service boundary | Test owner, other tenant, role, anonymous and nonexistent identifiers |

**Example 1 — parameterized SQL (safe values, fixed structure):**

```java
return jdbcTemplate.query(
        "select id, email from customer where email = ?",
        rowMapper,
        email);
```

Bind values; table/column/order keywords cannot usually be bound as values, so choose structural fragments from a fixed allowlist. ORM APIs can still be unsafe when constructing dynamic query strings.

**Example 2 — reject NoSQL operator injection:** bind a validated scalar identifier to a typed query field rather than accepting a client-supplied query document:

```java
if (request.accountId() == null || !ACCOUNT_ID.matcher(request.accountId()).matches()) {
    throw new InvalidRequestException();
}
Query query = Query.query(Criteria.where("accountId").is(request.accountId()));
```

Do not pass arbitrary JSON from the request as Mongo query criteria. Validate types and authorize the selected resource as well.

**Example 3 — avoid shell interpretation:**

```java
new ProcessBuilder("/usr/bin/report-tool", "--format", "json", validatedReportId)
        .redirectErrorStream(true)
        .start();
```

Use a fixed executable and argument vector, validate the ID against its domain, set working directory/environment/time/resource limits, and avoid constructing a shell command string. Process execution should be rare and explicitly reviewed.

**Example 4 — prevent path traversal with server-owned names:**

```java
Path root = configuredRoot.toRealPath();
Path target = root.resolve(serverGeneratedId).normalize();
if (!target.startsWith(root)) {
    throw new AccessDeniedException("Invalid storage key");
}
```

Prefer a generated identifier rather than a user path; account for symlinks/races and use safe file APIs/permissions. A lexical prefix check alone is not sufficient if attackers can mutate filesystem links.

**Example 5 — safe upload boundary:** enforce authenticated authorization, allowlisted media types based on content inspection, size/count limits, generated filenames, non-executable storage outside web root, malware scanning where required, and safe download headers. Do not trust filename extension or client `Content-Type`; keep parsing libraries patched.

## D. Authentication and identity management

Authentication verifies a credential; authorization evaluates access. Passwords must be one-way hashed with a purpose-built adaptive password KDF, never reversibly encrypted or stored plaintext. Prefer Argon2id when supported and operationally appropriate; bcrypt and PBKDF2 may be suitable under policy/compatibility constraints. Parameters should be calibrated to deployment and updated over time. Each password needs a unique random salt (normally managed by the library); a pepper is an optional secret kept separately in a secrets manager and introduces rotation/recovery requirements. Never design custom password hashing.

Password policy should block known-compromised/common passwords, allow password managers/paste, use adequate length, avoid arbitrary rotation absent compromise/policy, and rate-limit verification. Password reset tokens must be random, single-use, short-lived, bound to account/action, stored safely (e.g. hash token), and must not reveal account existence. Lockout must resist brute force without enabling easy denial of service; use progressive throttling, risk signals and recovery.

MFA strengthens authentication; TOTP has phishing/replay and secret-provisioning risks, while passkeys/WebAuthn bind credentials to origin and offer phishing resistance when correctly integrated. Session cookies should be Secure, HttpOnly, SameSite as appropriate, scoped, rotated on authentication/privilege change, and expire/revoke server-side. Stateless tokens shift revocation and key management complexity to the system.

Prefer a maintained identity provider for SSO/federation, OAuth 2.0/OIDC, and SAML where enterprise integration requires it. OAuth delegates authorization; OIDC adds identity authentication. For SAML, validate trusted metadata/signatures, issuer, audience, recipient/destination, time conditions, request correlation and replay; use maintained libraries and hardened XML parsing rather than hand-parsing assertions. Client Credentials is for confidential machine clients, not end users. Service accounts/workload identity should be distinct, scoped, rotated, and auditable. Token lifecycle includes short access-token lifetime, secure refresh-token storage, rotation and reuse detection, revocation strategy, audience/scope restriction, and session expiry.

**Example 6 — Spring PasswordEncoder bean (verify algorithm support/version):**

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

The delegating encoder stores an algorithm identifier and can support migration between encoders when configured correctly. Review default algorithm/parameters in the target release; never log raw passwords or encoder inputs.

**Example 7 — password hashing concept:** call the framework's `PasswordEncoder.encode(rawPassword)` when registering and `matches(candidate, storedHash)` when authenticating. Store only the encoded result and required algorithm metadata. Do not compare hashes with plain `String.equals` as a substitute for the encoder API, and do not invent a salt/KDF.

## E. Authorization and access control

Authentication alone does not protect a resource. Use default-deny RBAC for broad roles, ABAC for attributes/context (tenant, ownership, risk, time), ReBAC for relationships, and policy-based evaluation where policy complexity justifies it. Apply endpoint/function and resource/object-level authorization; enforce tenant isolation at service/data boundaries. Client-provided roles or tenant IDs are claims to validate, never authority by themselves.

**Example 8 — secure default request rules (Spring Security DSL varies by release):**

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/health/ready").permitAll()
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())
        .build();
}
```

Use the narrowest public matchers first and keep management endpoints separately protected. `permitAll` is a deliberate exposure; avoid broad patterns or accidental unmatched paths. Authentication configuration and CSRF policy must match the application model.

**Example 9 — method-level authorization:**

```java
@EnableMethodSecurity
class MethodSecurityConfiguration { }

@PreAuthorize("@accountPolicy.canRead(authentication, #accountId)")
AccountView readAccount(UUID accountId) { ... }
```

The policy must verify ownership/tenant and action, not merely that the caller has any authenticated principal. Proxy-based method security has self-invocation/proxy caveats; test actual boundary calls.

**Example 10 — resource-level check prevents IDOR:**

```java
Account account = repository.findById(accountId)
        .orElseThrow(NotFoundException::new);
authorization.requireCanRead(authentication, account);
return mapper.toView(account);
```

Concealing existence with a not-found response can be appropriate but must be consistent. Check authorization before returning sensitive fields, and apply the same policy to update/delete/export operations.

`@PostAuthorize` checks a returned object but may perform work before denial, so use it only when that work is safe and side-effect free. `@Secured` is narrower and version/configuration dependent; prefer the project's established authorization style. A custom `AuthorizationManager` can centralize reusable request/object policy; use the API matching the resolved Spring Security version and avoid building a custom policy engine without need. Permission inheritance and tenant hierarchy must be explicit, bounded, and tested.

For Spring Security releases that use `@EnableMethodSecurity`, enable `securedEnabled = true` before relying on `@Secured`; otherwise that annotation may not be activated.

```java
@Secured("ROLE_SUPPORT")
void closeSupportCase(UUID caseId) { ... }

@PostAuthorize("@accountPolicy.canRead(authentication, returnObject)")
AccountView readAccountView(UUID accountId) { ... }
```

## F. Spring Security deep expertise

In servlet applications, Spring Security commonly integrates through `DelegatingFilterProxy` to `FilterChainProxy`, which selects the first matching ordered `SecurityFilterChain`. Authentication filters create/validate an `Authentication`; an `AuthenticationManager` delegates to providers (e.g. `AuthenticationProvider`), which may use `UserDetailsService` and `PasswordEncoder`. The `SecurityContext` represents current identity and is stored/accessed via `SecurityContextHolder`; propagation across async/thread boundaries is configuration and execution-model dependent. Authorization filters evaluate request rules; `ExceptionTranslationFilter` bridges authentication and access-denied exceptions to configured entry points/denied handlers. Do not assume filter order or context propagation without inspecting the target release and execution path. Custom filters must be placed relative to the correct standard filters and tested for both success and failure behavior.

Session-based and stateless resource-server configurations have different CSRF and state semantics. CSRF protection is important when browsers automatically attach credentials (session cookies); disabling it for a stateless bearer-token API may be reasonable only if credentials are not ambiently sent and browser/cookie behavior is understood. CORS is a browser cross-origin policy, not authentication or authorization; allow only necessary origins, methods, headers, and credentials. Wildcard origins with credentials are unsafe/invalid in many configurations. Custom filters/authentication schemes need careful ordering, failure handling, replay protection, and testing; prefer standard integrations.

**Example 11 — CSRF decision is explicit, not blanket:**

```java
http
    .csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
    .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
```

For cookie/session browser flows, retain CSRF protection and expose the token to the intended client safely. A pure stateless bearer API may configure CSRF differently only after confirming tokens are not stored/sent as ambient cookies and no browser form endpoints share the chain. Do not disable CSRF as a generic “REST fix.”

**Example 12 — narrow CORS policy:**

```java
CorsConfiguration cors = new CorsConfiguration();
cors.setAllowedOrigins(List.of("https://app.example.test"));
cors.setAllowedMethods(List.of("GET", "POST"));
cors.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-CSRF-TOKEN"));
cors.setAllowCredentials(true);
```

Register the policy only for required paths and review environment-specific origins. CORS does not stop non-browser clients; every request still needs authentication and authorization.

Common mistakes include permissive path matchers, missing method/object authorization, incorrect custom-filter ordering, trusting client roles, wildcard credentialed CORS, accidental public actuator endpoints, and broad exception handling that converts denial into success. Test filters with the real security chain using supported Spring Security test support and include anonymous/forbidden cases.

## G. OAuth 2.0, OpenID Connect, and JWT

OAuth roles are resource owner, client, authorization server, and resource server. Use Authorization Code with PKCE for interactive public clients; confidential web clients authenticate to the authorization server as appropriate. Client Credentials is machine-to-machine. OIDC ID tokens describe authentication to the client; access tokens authorize a resource server and must not be interchanged. Refresh tokens require secure storage, rotation/reuse detection where supported, revocation and client binding.

JWT has header, claims, and signature (JWS) or authenticated encryption (JWE); base64url encoding is not secrecy. Verify signature using an allowlisted algorithm/key source and validate issuer, audience, expiry, not-before, intended token type, and relevant scopes/claims. Prevent algorithm confusion, key-type confusion, untrusted `jku`/key URLs, and accepting unsigned tokens. JWKS rotation needs key overlap/cache policy and issuer trust. Token replay can be mitigated with short lifetimes, sender constraints where supported, nonce/state for relevant flows, and idempotent application operations. Revocation is difficult for self-contained tokens; opaque tokens/introspection or server sessions may fit when immediate revocation is required.

Store tokens in platform-appropriate secure storage; avoid browser local storage where XSS exposure is a concern. JWT is not automatically safer or more scalable than sessions. Sessions simplify revocation but require state/availability; opaque tokens enable central policy/introspection; JWT can reduce lookup but increases claim/key/revocation complexity.

**Example 13 — resource-server issuer and audience validation (Spring DSL is version-sensitive):**

```java
http.oauth2ResourceServer(oauth -> oauth.jwt(jwt ->
    jwt.decoder(NimbusJwtDecoder.withIssuerLocation(issuer).build())
        .jwtAuthenticationConverter(converter)));
```

Configure an audience validator in addition to issuer/signature/expiry validation; do not accept any valid token from the issuer for every API. Use maintained resource-server support and validate against the exact Spring Security version.

**Example 14 — issuer/audience validator concept:**

```java
OAuth2TokenValidator<Jwt> audience = jwt ->
        jwt.getAudience().contains("payments-api")
            ? OAuth2TokenValidatorResult.success()
            : OAuth2TokenValidatorResult.failure(
                new OAuth2Error("invalid_token", "Wrong audience", null));
```

Compose with issuer/time validators provided by the framework. Treat this snippet as a validator component, not a complete decoder configuration.

**Example 15 — client credentials configuration (properties/API vary by release):**

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          ledger:
            authorization-grant-type: client_credentials
            client-id: ${LEDGER_CLIENT_ID}
            client-secret: ${LEDGER_CLIENT_SECRET}
        provider:
          ledger:
            token-uri: ${LEDGER_TOKEN_URI}
```

Inject secrets at runtime from a secrets/workload identity system; never commit them. Restrict granted scopes/audience, rotate client credentials, protect token cache, and set connect/read/deadline limits. Prefer workload identity/federation when supported over long-lived shared secrets.

**Example 16 — Authorization Code with PKCE:** generate a high-entropy verifier per authorization request, derive the challenge using the standards-defined method, bind state/nonce to the client session, and validate callback state/issuer/redirect URI before exchanging the code. Use a maintained OIDC client; never invent flow cryptography or put a client secret in a public app.

**Example 17 — refresh-token rotation:** on successful refresh, atomically replace the stored refresh token and invalidate the prior token; detect reuse and revoke the token family/session according to provider policy. Protect storage, log only a non-sensitive event identifier, and test concurrent refresh/replay behavior.

## H. Cryptography and key management

Hashing is one-way integrity/fingerprint processing; password hashing is deliberately expensive and salted. Encryption is reversible with a key and should use authenticated encryption (e.g. AES-GCM or ChaCha20-Poly1305) with unique nonce requirements. A digital signature provides integrity/authenticity via asymmetric keys; HMAC authenticates integrity using a shared secret. Key derivation derives purpose-specific keys from key material/passwords using defined KDFs. These functions are not interchangeable.

Use `SecureRandom` for security-sensitive randomness; use maintained crypto APIs and protocols. RSA/ECC selection, sizes, curves, providers, and deprecations depend on current standards/platform policy. Never use MD5/SHA-1 for new security-sensitive designs, roll custom crypto, reuse nonces in nonce-sensitive AEAD modes, or disable certificate validation.

TLS protects data in transit only when certificate/hostname validation and protocol configuration are correct. Encryption at rest protects certain storage media/backups but not data available to an authorized compromised process. Rotate keys with versioned envelopes, overlap/decryption strategy, audit access, and tested recovery. On compromise, contain/revoke, rotate, assess exposure, and re-encrypt where necessary. Store keys/secrets in managed KMS/HSM or secrets systems, not source/config logs. AWS KMS, Secrets Manager, Parameter Store and HashiCorp Vault provide different key/secret/config capabilities and IAM/rotation models; verify the deployed service and policy.

**Example 18 — cryptographic API usage:** for new encrypted fields, use a maintained library's authenticated-encryption API with a key from managed KMS and unique nonce per encryption; store algorithm/key version and nonce with ciphertext, authenticate associated metadata, and define rotation/decryption. Do not write a cipher loop or derive keys with plain SHA-256.

**Example 19 — secure random token:** generate reset/session token bytes with `SecureRandom`, encode them with a URL-safe encoding, store only a hash where feasible, and compare/consume atomically. Use a cryptographically secure source, expiry, one-time semantics and rate limits; do not use `Random` or timestamps.

**Example 20 — secret management:** bind configuration to a runtime secret provider/workload identity; scope access to one service/environment, audit reads, rotate, and prevent values from appearing in exception messages, debug endpoints, build logs, or crash artifacts. Environment variables are an injection mechanism, not automatically a secret vault.

## I. API security

Secure REST APIs with authentication plus endpoint/object authorization, OAuth scopes where appropriate, strict request DTO/schema validation, output minimization/encoding, payload/body size and time limits, and stable non-sensitive errors. Prevent mass assignment by mapping allowlisted request fields to domain commands rather than binding persistence entities. Version APIs with compatibility and security policy; deprecated insecure versions need a retirement plan.

API keys identify a client but are bearer secrets, not user authorization; scope, rotate, rate-limit and protect them. Rate limiting/throttling should consider identity, IP, tenant, expensive operation and distributed enforcement; avoid trusting spoofable forwarding headers. Idempotency keys help duplicate/replay behavior but must be scoped, retained safely, and authorized. Gateways add policy and telemetry but do not replace service-level authorization. SSRF defenses apply to URL-fetching APIs and webhooks.

**Example 21 — DTO prevents mass assignment:**

```java
record UpdateProfileRequest(@NotBlank String displayName) { }

void update(UUID userId, UpdateProfileRequest request) {
    authorization.requireCanEditProfile(userId);
    profileService.changeDisplayName(userId, request.displayName());
}
```

Do not accept fields such as `role`, `tenantId`, `balance`, or `verified` from a broad entity-shaped payload unless a separately authorized operation owns that transition.

**Example 22 — rate limiting concept:** enforce a bounded token bucket per authenticated principal/tenant and operation at a trusted gateway or service boundary; return a consistent 429 with safe retry metadata. Store counters with bounded cardinality, protect the limiter itself, and test bypasses across replicas. Exact implementation depends on topology and abuse model.

## J. Secure Java development

Validate input for type, length, range, format and business constraints; validate again at trust boundaries when values cross services. Use context-appropriate output encoding, parameterized SQL, safe file APIs, and allowlisted process execution. Avoid native Java deserialization of untrusted data; prefer schema-defined formats and strict type/size limits. Harden XML parsers against DTD/external entity resolution. Reflection and dynamic class loading expand attack surface; restrict names/types and access. Secure temporary files with restrictive permissions and reliable cleanup.

Treat exceptions as untrusted outputs: return stable error IDs/messages and keep sensitive detail in access-controlled logs. Never log passwords, access/refresh tokens, private keys, session IDs, full payment/health/identity data, or secret-bearing headers. Redact/tokenize sensitive values. Thread-local security context can leak across reused threads if not cleared/propagated; use framework-supported context handling, especially with async/reactive execution. Java memory cannot guarantee secret zeroization because of copies/GC; minimize lifetime/references and use purpose-built key APIs.

Secure HTTP clients with TLS hostname/certificate validation, constrained redirects, destination policy against SSRF, bounded timeouts/body sizes, safe proxy behavior, and no secret-bearing logs. Keep dependencies patched; securely configure deserialization, logging, temp paths, permissions, and profiles.

**Example 23 — XML parser hardening (provider support must be verified):**

```java
DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "");
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
```

Fail closed if required parser protections cannot be configured; test the actual parser/provider and do not silently ignore unsupported security properties. Enforce input size/depth limits too.

**Example 24 — secure error boundary:**

```java
@ExceptionHandler(DomainException.class)
ResponseEntity<ApiError> handle(DomainException ex) {
    String incidentId = auditSafeFailure(ex);
    return ResponseEntity.badRequest()
            .body(new ApiError("INVALID_REQUEST", incidentId));
}
```

Do not include stack traces, SQL, token claims or internal hostnames in public responses. The protected diagnostic path must itself redact secrets and restrict access.

## K. Database and data security

Use distinct least-privilege application, migration, read-only/reporting, and administrative identities where practical. Restrict network reachability; require TLS with certificate verification; rotate credentials through managed secrets. Parameterize queries, enforce tenant/resource authorization at service and (where appropriate) database policy boundaries, and use row-level security only with correctly scoped session identity and verified connection-pool reset behavior.

Classify personal/confidential data, minimize collection, encrypt transport/storage/backups, mask/anonymize lower environments, set retention/deletion rules, and audit sensitive access. Encryption at rest does not prevent misuse by an authorized application role. Backups are sensitive production data; protect keys, access, immutability and restore paths. Consult Database Expert for deeper database internals and design.

**Example 25 — least-privilege database role:** grant the runtime principal only required schema/table operations and sequence access; do not use schema owner/superuser credentials for normal traffic. Keep migration credentials separate, rotate them, and test that forbidden DDL/admin actions fail.

**Example 26 — tenant-aware query:** include trusted tenant identity from the authenticated principal in the query predicate and authorization check; do not use a client-supplied tenant ID as authority. Test cross-tenant read/write denial, including background jobs and cache keys.

## L. Microservices and distributed systems security

Treat every service boundary as untrusted, including internal network traffic. Authenticate workloads with short-lived workload identity, mTLS or standard token-based mechanisms; authorize service identity, audience, scope and resource. Segment networks to reduce lateral movement but do not treat segmentation as identity. Limit service accounts and container capabilities. Secure gateway ingress and internal endpoints independently.

Kafka controls include TLS certificate validation, SASL mechanism/credential handling, ACLs for producer/consumer/group/topic, and least-privilege identities. Protect headers and payloads from tampering, replay and unauthorized consumers; classify event data and avoid publishing secrets/PII unnecessarily. Traces can carry baggage, headers, IDs and error attributes—sanitize and restrict them. Rotate distributed secrets safely and monitor unexpected service-to-service access.

**Example 27 — workload identity over shared static secret:** configure a service to obtain a short-lived token for a narrowly scoped audience using the platform identity provider; validate issuer/audience/expiry at the receiving service and authorize the caller's workload identity. Do not forward a user's bearer token as an unrestricted service credential.

**Example 28 — Kafka authorization design:** give a producer write permission only to named topics and a consumer read permission only to required topics/group; require TLS and approved SASL, protect credentials, and audit ACL changes. Verify denied operations with an isolated test cluster; do not publish secrets in event payloads.

**Example 29 — mTLS:** validate both peers' certificates and service identities, map identities to explicit authorization policy, rotate certificates with overlap, and monitor expiry/failure. TLS encryption without peer identity validation is not mutual authentication.

## M. Cloud, containers, and infrastructure security

For AWS, prefer IAM roles/workload federation and short-lived credentials over embedded access keys. Scope actions/resources/conditions; separate deployer/runtime roles; review trust policies, pass-role boundaries, security groups, NACLs, VPC routes/endpoints and public exposure. KMS key policies and Secrets Manager/Parameter Store access need least privilege, rotation and audit. Cloud security depends on shared responsibility and actual service configuration.

Build minimal, patched, pinned container images; run as non-root, use read-only filesystem where feasible, drop capabilities, set resource limits, avoid privileged mode/host mounts, and handle signals. Protect build context, registry access, provenance, image digests, and runtime secrets. Kubernetes RBAC/service accounts should be namespace/resource/action scoped; avoid broad cluster-admin and unnecessary token mounts. Restrict network with NetworkPolicies where supported; enforce pod security, admission, image policy, and secret encryption/access controls. Kubernetes Secrets are base64-encoded API objects, not intrinsically encrypted secret vaults; configure encryption/access and external secret lifecycle.

Use IaC scanning and policy review for public networking, wildcard IAM, unencrypted stores, and logging exposure. Do not assume AWS/Kubernetes is present; apply cloud-agnostic identity, network, key, and lifecycle principles.

**Example 30 — AWS least privilege policy sketch (resource names are placeholders):**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": ["arn:aws:s3:::example-private-reports/service-a/*"]
  }]
}
```

Add only required actions, resource scoping, and conditions; confirm bucket/key policies and role trust policy. Never embed credentials in application code or broaden to `"Resource": "*"` just to make deployment work.

**Example 31 — container hardening sketch:**

```dockerfile
USER 10001:10001
```

Pair non-root execution with filesystem ownership, writable-directory policy, dropped capabilities, read-only root filesystem where possible, minimal base image, scanning, pinned digest, and runtime limits. This line alone is not a complete container security control.

## N. Secure software supply chain

Inventory direct and transitive dependencies; use Software Composition Analysis (SCA), supported versions, dependency pinning/verification, lockfiles where supported, and timely security updates. Generate an SBOM, verify artifact integrity, sign artifacts, protect build provenance and release credentials, and separate trusted/untrusted CI jobs. SLSA describes increasing supply-chain assurance levels; it is not a binary certification that software is safe.

Integrate SAST, DAST, IAST where appropriate, secret scanning, dependency and container scanning, and IaC scanning into development/CI with ownership, severity triage, false-positive evidence, remediation deadlines, and release policy. GitHub Dependabot, CodeQL, OWASP Dependency-Check, and Trivy are examples whose capabilities/version/configuration must be verified. Scanners have coverage limits; no tool proves security.

**Example 32 — CI supply-chain gates:** on pull requests, run secret scanning, SAST, dependency/SBOM policy and IaC checks; on release, verify signed artifacts/provenance and scan the final image. Scope credentials using short-lived OIDC federation and job permissions; publish findings without exposing secrets. Define exceptions with owner, expiry and compensating control.

## O. Security testing and verification

Build security tests around threat model and abuse cases: authentication and session expiry, negative authorization per object/tenant/function, malformed/oversized inputs, injection, CSRF for cookie flows, CORS browser policy, JWT issuer/audience/expiry/signature failures, rate limits, file/parser boundaries, and secret/error redaction. Include security regression tests for fixed issues. Use safe synthetic data. Authorized penetration testing examines realistic chains and business logic but is time/scope bounded; fuzzing explores inputs and needs resource/isolation controls. SAST/DAST/IAST/SCA provide different partial evidence.

Use Testing Expert for framework and test architecture; this skill owns the threat-specific scenarios and security assertions.

**Example 33 — authorization denial test:**

```java
mockMvc.perform(get("/accounts/{id}", anotherTenantAccountId)
        .with(user("user-a").roles("USER")))
    .andExpect(status().isForbidden());
```

Use the real configured filter/method security chain, an authenticated identity whose tenant differs, and assert no sensitive response body or side effect. A test that only checks an authorized owner is insufficient.

**Example 34 — JWT validation negative cases:** with a controlled test issuer/key, verify that wrong issuer, wrong audience, expired/not-yet-valid token, invalid signature, unsupported algorithm, missing required scope and malformed token are rejected. Do not create real provider credentials or test against production identity endpoints.

**Example 35 — CSRF and CORS verification:** for a session-cookie state-changing request, assert missing/invalid CSRF token is denied and valid token succeeds; separately verify allowed and disallowed browser origins/headers. CORS tests do not prove server-side authorization.

## P. Security operations and incident response

Log security-relevant events: authentication success/failure in privacy-safe form, authorization denials, credential/token lifecycle events, privilege changes, policy/configuration changes, suspicious rate patterns, and administrative actions. Use correlation/incident IDs, synchronized timestamps, access controls, retention, tamper resistance where required, and alerting tuned to operational risk.

Never log passwords, access/refresh tokens, private keys, session identifiers, secret headers, or full sensitive payloads. Avoid tokens/PII in metric labels and trace baggage. Redact at source and verify error paths. A credential compromise response should contain (disable/revoke, limit exposure), investigate scope/timeline, rotate credentials/keys and invalidate sessions/tokens, recover safely, notify accountable stakeholders per policy, and conduct a blameless post-incident review. Patch management should prioritize exploitability, exposure, impact, and compensating controls; document residual risk.

## Q. Privacy and sensitive data protection

Apply privacy by design: classify personal data, minimize collection, define purpose/access, retention and deletion, use pseudonymization for analysis, and anonymize only when re-identification risk is acceptably controlled. Encryption does not replace minimization or access control. Audit access/export/deletion paths and protect backups, logs, metrics, traces, support tooling and lower environments.

GDPR is a legal framework with rights and obligations that depend on roles, jurisdiction, processing and facts; do not present legal conclusions as advice. Involve qualified privacy/legal stakeholders for retention, lawful basis, export, erasure, breach, and cross-border decisions.

**Example 36 — telemetry redaction:** before adding request attributes to logs/traces, allowlist safe fields (route template, outcome, bounded tenant class) and remove authorization/cookie headers, email, payment identifiers and raw bodies. Validate with automated tests against successful and error paths; do not rely on dashboards to hide data already exported.

## Additional defensive implementation examples

**Example 37 — schema-bound deserialization:** accept a fixed DTO rather than a caller-selected Java type, reject unknown or invalid fields, and apply parser limits supported by the resolved Jackson version.

```java
record ImportRequest(@NotBlank String reference, List<@Valid ImportLine> lines) { }

ImportRequest request = objectMapper.readValue(body, ImportRequest.class);
```

Do not enable polymorphic default typing for untrusted input. Bound body size, nesting, string/number lengths, collection counts, and processing time; validate the DTO and authorize every resulting operation.

**Example 38 — constrained outbound HTTP client (JDK API availability depends on Java version):**

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(2))
        .followRedirects(HttpClient.Redirect.NEVER)
        .build();
```

Keep TLS certificate and hostname validation enabled, apply a request timeout and bounded response-body handling, and allowlist destinations before connecting. Defend against DNS changes/rebinding with connection-time address policy and network egress controls; do not rely on URL parsing alone to prevent SSRF.

**Example 39 — dependency vulnerability scanning:** make SCA evaluate the resolved direct and transitive dependency graph on pull requests and releases, fail or require documented time-bounded exceptions for policy violations, and route findings to an owner. Re-scan on advisories and verify remediation in the resolved graph; a clean scan is not proof that dependencies or application code are secure.

## R. Security review and threat assessment workflow

1. Identify assets and sensitive data.
2. Identify actors, trust boundaries, and entry points.
3. Review authentication and identity/token lifecycle.
4. Review authorization at endpoint, function, object, tenant and service boundaries.
5. Review input validation, output encoding, parsing, uploads, redirects and external fetches.
6. Review data access, integrity, secrets, cryptography and privacy.
7. Review dependencies, build pipeline, artifacts, deployment and infrastructure configuration.
8. Map threats/abuse cases and attack paths; evaluate likelihood, impact, exploitability and context.
9. Recommend prioritized preventive, detective and corrective controls.
10. Define safe verification tests and evidence for each finding.
11. Document assumptions, confidence, residual/accepted risks, owners and remediation.

For each recommendation ask: what asset, actor, boundary, attack surface, abuse case, likelihood/impact, control, privilege, operational trade-off, verification evidence, and residual risk apply? Prioritize based on context and evidence, not severity labels alone. Do not mark a potential issue “confirmed” without sufficient proof; state what evidence is missing.

## Security decision principles and skill boundaries

- Least privilege, defense in depth, secure-by-default, fail securely, explicit authorization, data minimization, auditability, and minimal attack surface.
- Validate inputs and encode outputs for context; use safe errors and protect secrets.
- Use established cryptography/authentication libraries; no custom crypto, hardcoded credentials, or silent control disabling.
- Preserve compatibility without weakening security. Explain risk clearly if a requested change weakens a control; do not apply it silently.
- Assess dependencies/configuration throughout SDLC and test security failure paths.
- Distinguish evidence and residual risk; never claim “secure” based on a checklist.

Responsibilities: **Java Expert** owns Java/JVM fundamentals; this skill owns security implications in Java. **Spring Boot Expert** owns framework architecture and integration fundamentals; this skill owns secure Spring Security/authentication/authorization configuration and review. **Reactive Programming Expert** owns Reactor/WebFlux semantics; this skill covers security context and secure reactive API implications. **Database Expert** owns database internals/SQL architecture; this skill owns access control, injection prevention, data protection. **Testing Expert** owns test architecture/frameworks; this skill owns security-specific verification. **Performance Engineering** owns profiling/benchmarking; coordinate when controls affect measured performance. **Software Engineering Principles** owns general design principles; apply them to secure design without duplicating them.
