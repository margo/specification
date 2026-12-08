# Enrollment and Renewal

This section automates the round-trip of the [enrolled mode](./credential-provisioning.md#acquisition-modes). With it, a principal obtains and renews its X.509-SVID without manual operator work. It defines the enrollment authorization that permits the [MIS](./identity-framework.md#the-mis-role) to issue an SVID, the enrollment flow and its key rules, renewal, and the [EST binding](#est-binding) that carries these exchanges over the wire. How a verifier learns that a peer's SVID was revoked is defined in [Revocation Status](./revocation-status.md).

In this release, one manual step remains. Before a principal can enroll, the operator delivers its enrollment authorization out of band, usually an Enrollment Token. The operator also supplies the endpoint the principal enrolls against and, in most deployments, the [initial-trust anchors or pins](./credential-provisioning.md#initial-trust-anchors-and-pins) that authenticate the MIS. Everything after that step is automatic. Automating the delivery of these [bootstrap inputs](./credential-provisioning.md#identity-layers-informative) is left to a future device identity profile (see [future work](./identity-framework.md#future-work-informative)).

## Scope and Conformance

A principal that can generate a key pair that meets the [cryptographic requirements](./svids.md#cryptographic-requirements) MUST implement the [enrolled mode](./credential-provisioning.md#acquisition-modes) and automate its round-trip as this section defines, over the [EST binding](#est-binding). A principal that cannot generate such a key pair implements the installed mode instead, and its product documentation MUST state the reason.

The other rules of this section govern automated enrollment and renewal. They apply to a principal while it enrolls or renews automatically, and to an MIS that serves automated enrollment. An MIS is not required to serve it (see [the MIS role](./identity-framework.md#the-mis-role)). The operator decides whether a deployment enrolls automatically or uses the manual round-trip of [issuance by CSR](./credential-provisioning.md#issuance-by-csr). The manual round-trip is not bound by these rules, and remains conformant for testing and as a fallback when the enrollment infrastructure is unavailable.

A product MAY offer enrollment protocols in addition to EST, such as CMP. This specification does not define them, so only the EST binding guarantees interoperability. An MIS that issues SVIDs over another protocol still applies every rule of this section outside the EST binding.

## Enrollment Authorization

An enrollment authorization permits the MIS to issue the SVID for a single SPIFFE ID. It is the second static bootstrap input beside the [initial-trust anchors or pins](./credential-provisioning.md#initial-trust-anchors-and-pins), and the two serve opposite purposes: the anchors or pins prove the MIS to the principal, and the enrollment authorization proves the principal's entitlement to the MIS.

At first enrollment, the enrollment authorization takes one of two forms:

- **Enrollment Token** (the token-form): a short-lived token that the operator delivers out of band. It is the only form that requires no pre-existing credential.
- **Certificate-form enrollment authorization**: a certificate that the principal proves possession of, and that the MIS is configured to trust, for example a certificate that the operator's own PKI issued to the principal.

An MIS MUST accept the Enrollment Token. It MAY also accept the certificate-form enrollment authorization.

### Binding to One SPIFFE ID

- The MIS MUST bind every enrollment authorization to exactly one SPIFFE ID. At first enrollment, the authorization is a token or a certificate. At renewal, it is the current SVID (see [renewal](#renewal)).
- A SPIFFE ID MAY have more than one valid enrollment authorization (one that has neither expired nor been withdrawn), so that a fresh authorization for a lapse, a lost key, or a rotation does not have to wait for the previous one to end.
- The MIS MUST set the URI SAN of the issued certificate to the SPIFFE ID that the presented enrollment authorization names. This is the **exact-match rule**. The authorization is the sole source of the SPIFFE ID, and the MIS never binds a certificate to any other SPIFFE ID.
- Enrollment authorizations do not cover a namespace prefix of SPIFFE IDs. Under a prefix, the SPIFFE ID would come from the principal's request, and the issuer is authoritative for the SPIFFE ID (see [issuance by CSR](./credential-provisioning.md#issuance-by-csr)).
- Withdrawing an enrollment authorization ends its binding to the SPIFFE ID it names, and stops further enrollments under it. The binding of a token ends when the token expires or when the operator invalidates it, whichever comes first. The binding of a certificate-form enrollment authorization ends when the certificate expires or when the operator removes its acceptance at the MIS, whichever comes first. Withdrawing an enrollment authorization does not revoke SVIDs already issued: withdrawal is not [revocation](./revocation-status.md).
- Issuance and admission are separate decisions. The WFM's [accepted-client policy](./wfm-identity-profile.md#authorization) stays with the WFM. The [Enrollment Token theft](./identity-security-considerations.md#enrollment-and-revocation-threats) threat records how the two interact when an enrollment authorization is stolen.
- An MIS that accepts the certificate-form MUST accept it for repeated enrollments until the operator withdraws the acceptance or the certificate expires, subject to the [certificate-form properties](#certificate-form-properties). It is reusable rather than single-use, so a lapsed principal re-enrolls with the same credential (see [lapse and recovery](#lapse-and-recovery)). It is typically longer-lived than a token.

### Enrollment Token Properties

These properties are minimums. An MIS can be stricter.

- The MIS MUST give every token a validity period that the operator sets, and MUST NOT accept the token after that period.
- The MIS MUST allow an operator to invalidate a token before it expires.
- The token secret MUST be drawn from a cryptographic random source with at least 128 bits of entropy, whether the MIS or the operator supplies it. This specification defines no other structure for it.
- A token SHOULD be single-use. Single use counts the key in the CSR, not the requests: a retry that presents the same key is not a second use. An MIS that implements single use MUST NOT issue certificates under one token for more than one key, including for concurrent requests. A token is consumed when the MIS issues a certificate under it, or when the MIS holds an enrollment under it for operator review.
- The MIS SHOULD accept a retry that presents the same key and the same token for at least 10 minutes after the first request. Where the MIS holds the enrollment for operator review, it MUST accept such a retry until it resolves that enrollment or the token expires (see [retry and deferred issuance](#retry-and-deferred-issuance)). The certificate returned is either the original or a fresh one for the same SPIFFE ID, because concurrent certificates are permitted (see [issuance rules](#issuance-rules)). Without this window, a principal interrupted by a reboot is locked out, and two MIS products with different windows do not interoperate.

A reusable token is justified only where the MIS cannot express single use, for example an MIS that stores the token as a password. Such an MIS cannot refuse a different key, so the operator limits the exposure with the shortest validity period the deployment allows, and with the ability to invalidate the token. A stolen token then works only within that period, and only the [issuance record](#issuance-rules) shows the operator the new key.

### Certificate-Form Properties

These properties are minimums too. An MIS can be stricter.

- The MIS MUST allow an operator to remove the acceptance of a certificate before it expires. That removal is the withdrawal mechanism.
- The MIS SHOULD check the revocation status of the authorization certificate where the operator's PKI makes that status available. The MIS MUST NOT accept an authorization certificate that it knows to be revoked. Handling unavailable or stale status is the concern of the operator's PKI. Removing the acceptance at the MIS remains the withdrawal mechanism, whether or not revocation status is available.
- The MIS MUST validate a presented authorization certificate against its configured trust, and MUST NOT accept it after it expires. An operator that wants a shorter exposure uses the shortest-lived authorization certificate its PKI allows. Withdrawal ends the acceptance without waiting for expiry, or for revocation status to reach the MIS.

## Enrollment Flow

The flow is the same for hardware-backed keys (TPM, secure element) and software keys, and for every principal. The diagram shows enrollment with an Enrollment Token. The certificate-form differs only in how the principal authenticates (see [authentication](#authentication)).

```mermaid
sequenceDiagram
    participant Operator
    participant Principal
    participant MIS
    Operator->>MIS: register Enrollment Token (SPIFFE ID, validity period)
    Operator->>Principal: deliver token and initial-trust anchors or pins (out of band)
    Principal->>Principal: generate key pair
    Principal->>MIS: enrollment request (CSR, token)
    MIS->>MIS: verify token, issue SVID for its SPIFFE ID
    MIS->>Principal: certificate
    Principal->>Principal: verify chain, read SPIFFE ID, install SVID
    Note over Principal: mTLS under the identity profile
```

A principal is not told its SPIFFE ID before it enrolls. No provisioning input carries the SPIFFE ID (see [identifiers and Trust Domain](./credential-provisioning.md#identifiers-and-trust-domain)), and the principal reads it from the URI SAN of its issued SVID. A CSR for first enrollment therefore carries no identity claim. The MIS overrides any name content in the CSR, as [issuance by CSR](./credential-provisioning.md#issuance-by-csr) already requires, and takes the SPIFFE ID from the enrollment authorization alone. At renewal, the principal knows its SPIFFE ID, because enrollment established it.

An MIS that serves several Trust Domains MUST keep enrollment separate for each of them, so that an enrollment endpoint serves exactly one Trust Domain. At renewal, the MIS MUST accept only SVIDs of the Trust Domain that the enrollment endpoint serves. The EST binding meets this rule with one endpoint URL for each Trust Domain (see [enrollment endpoint](#enrollment-endpoint)).

The MIS MUST ensure that the SPIFFE ID in every SVID it issues is well-formed, belongs to the Trust Domain that the enrollment endpoint serves, and has the path structure that the applicable identity profile requires (for WFMs and WFM Clients, the [WFM Identity Profile](./wfm-identity-profile.md#identity-model)). The MIS can enforce these checks when it registers the enrollment authorization or when it issues the SVID, provided that issuance preserves the validated identity. A policy front end can enforce them before it requests issuance from the CA. The principal still checks the path structure when it ingests its SVID (see [chain ingestion](./credential-provisioning.md#chain-ingestion)), and a verifier when it validates a peer's SVID.

### Key Rules

- The principal MUST generate the key pair. It SHOULD use hardware-bound key generation where available.
- The enrollment request carries a CSR signed by that key. CSR signature algorithms follow the [cryptographic requirements](./svids.md#cryptographic-requirements).
- No server-side key generation is offered, so the operator never holds the principal's private key.

### Issuance Rules

An enrollment authorization names exactly one SPIFFE ID, so every certificate the MIS issues under it carries that SPIFFE ID. Concurrent valid certificates for one SPIFFE ID are permitted: a replacement after a lost key needs a second certificate while the first is still valid, and routine rotation needs an overlap between the two. A predecessor certificate ends at its expiry, unless the operator revokes it (see [revocation status](./revocation-status.md)).

- An MIS MUST NOT refuse an enrollment or a renewal only because a valid certificate for the same SPIFFE ID already exists.
- An MIS MUST rate-limit enrollment and renewal attempts. Rate-limiting blocks brute-force guessing of a token secret, and protects the signing service from exhaustion.
- The MIS MUST keep an **issuance record** of every certificate it issues, accessible to the operator. The record MUST let an operator identify, for each certificate, the SPIFFE ID, the subject public key, the issuance time, and the enrollment authorization that authorized it. The record is how an operator identifies a key it does not recognize.
- The MIS SHOULD raise an alert when it issues a certificate for a key that it has not certified for that SPIFFE ID before. The alert makes every key change visible to the operator, including an expected rekey, and does not by itself indicate unauthorized issuance. An operator that does not recognize the key revokes the certificate.

### Replicas (informative)

A principal can run as several replicas, for example a WFM on a cloud platform, or a WFM Client on a Kubernetes cluster. Two patterns occur in practice. In the first, the replicas share one key and one SVID from a secret store that the platform provides. Software keys can be shared in this way; a non-exportable key bound to the TPM or secure element of one device cannot be copied to replicas on other devices. In the second, each replica is a principal of its own with its own SPIFFE ID, and the accepted-client policy admits the set of identities.

A third pattern gives each replica its own key under one shared SPIFFE ID. The issuance rules above do not stop an MIS from issuing such certificates, but this release defines no MIS control that restricts the keys to a set the operator registers (see [future work](./identity-framework.md#future-work-informative) and [WFM identity](./wfm-identity-profile.md#wfm-identity)).

### Retry and Deferred Issuance

- An interrupted enrollment is safe to retry within the window of the [Enrollment Token properties](#enrollment-token-properties).
- An MIS MAY hold an enrollment for operator review before it issues the certificate. This is **deferred issuance**. While an enrollment is pending, a single-use token stays tied to the key in the CSR of that enrollment, and the MIS refuses the same token with any other key. The EST binding defines how the MIS signals the wait (see [deferred issuance](#deferred-issuance)).

## Renewal

Renewal repeats the issuance round-trip, authenticated by the current SVID, with no new operator-delivered input. The MIS renews only the SPIFFE ID that the current SVID carries, and overrides any name content in the renewal CSR. Routine renewal re-issues the certificate for the current key. A principal MAY generate a new key pair instead, for example under a key-rotation policy that the operator configures. This is a **rekey**: the current SVID authenticates the request, and the new key signs the CSR. A rekey needs no fresh enrollment authorization, and follows the [key rules](#key-rules) and the [issuance rules](#issuance-rules), including the alert for a new key. A principal that has lost its current key cannot authenticate the round-trip, and follows [lapse and recovery](#lapse-and-recovery) instead.

### Renewal Mechanism

- Renewal is unattended. A principal MUST be able to renew without operator action. An MIS MUST complete a renewal without an operator step between the issuance of the current SVID and that renewal.
- Consuming or withdrawing the Enrollment Token does not affect renewal. After a renewal, a client re-establishes affected connections, per [session lifetime and re-validation](./tls-requirements.md#session-lifetime-and-re-validation).

### Timing and Retry

- A principal SHOULD renew within a jittered window before expiry. It selects its renewal time at random between 40% and 60% of the SVID's lifetime, with a fresh selection for each SVID. Where the lifetime is sized to the principal's realistic offline window, per the [SVID lifetime guidance](./identity-lifecycle.md#svid-lifetime-guidance), the latest renewal time still leaves a full offline window before expiry.
- A principal MUST apply randomized backoff when it retries. A failed attempt is retried after a random delay. The ceiling of the delay starts at a base value and doubles with each failure, up to a cap: for the n-th failure, the delay is drawn from (0, min(cap, base × 2^(n-1))]. Retries continue until the SVID expires.

A base of 1 minute and a cap of 1 hour are reasonable defaults, and a deployment can choose other values. These rules keep a fleet that returns from an outage from renewing all at once.

### Lapse and Recovery

- An expired or revoked SVID cannot renew. The MIS MUST NOT accept an expired or revoked SVID as renewal authorization. Every other valid SVID for a SPIFFE ID authorizes a renewal of that SPIFFE ID, whichever key it certifies.
- A lapse recovers without operator action where the principal holds a certificate that the MIS accepts as a certificate-form enrollment authorization. Otherwise, the operator delivers a fresh Enrollment Token, at the cost of one action for each lapsed principal.
- A principal that loses its key cannot renew either, even while its SVID is still valid. It re-enrolls with a fresh enrollment authorization, as after a lapse. Where the Trust Domain offers revocation status, the operator revokes the orphaned predecessor certificate (see [requesting revocation](./revocation-status.md#requesting-revocation)).

The operator prevents a lapse by sizing the SVID lifetime to the principal's realistic offline window (see [SVID lifetime guidance](./identity-lifecycle.md#svid-lifetime-guidance)). An SVID that lapses during an outage recovers through re-enrollment, or through the manual round-trip of [issuance by CSR](./credential-provisioning.md#issuance-by-csr).

## Provisioning Inputs

The inputs for enrollment are listed with the [inputs for all principals](./credential-provisioning.md#inputs-and-output-for-all-principals): the Enrollment Token, the certificate-form enrollment authorization, and the enrollment endpoint URL. Their interchange formats are fixed by the [EST binding](#interchange-formats).

A principal that enrolls automatically MUST accept a directly supplied enrollment endpoint URL, so that a deployment can run without a discovery document. A discovery document URL can supply the enrollment endpoint as well, and it is the only input that brings the CRL list (see [distributing revocation status](./revocation-status.md#distributing-revocation-status)).

The certificate that the enrollment returns, with the intermediates from the [chain delivery](#chain-delivery), satisfies the X.509-SVID input.

### Locating the Enrollment Endpoint

A principal that enrolls automatically SHOULD obtain the enrollment endpoint from the [discovery document](./trust-bundle-and-discovery.md#discovery-document-endpoint) rather than from static configuration. Fields added to the discovery document later then reach the principal without re-provisioning.

The origin rule for `trustBundleUri` (see [Trust Bundle retrieval endpoint](./trust-bundle-and-discovery.md#trust-bundle-retrieval-endpoint)) applies to the enrollment endpoint as well. A principal that authenticates the MIS under a CA that issues certificates for public names MUST reject an enrollment endpoint from the discovery document that has another origin than the discovery document. An HTTP redirect to another origin counts as another origin. An operator who serves the enrollment endpoint on another origin supplies the enrollment endpoint URL directly. Such a CA covers every public origin, so a changed discovery document could otherwise send the Enrollment Token to any host with a valid certificate for a public name.

## EST Binding

This binding carries the enrollment and renewal round-trips over EST ([RFC 7030](https://datatracker.ietf.org/doc/html/rfc7030), as updated by [RFC 8951](https://datatracker.ietf.org/doc/html/rfc8951), [RFC 8996](https://datatracker.ietf.org/doc/html/rfc8996), and [RFC 9908](https://datatracker.ietf.org/doc/html/rfc9908)). All its exchanges run under the MIAF [TLS requirements](./tls-requirements.md), and the binding adds no cryptography of its own. Every exchange is HTTPS carrying base64-encoded DER, and the only signatures are CSR signatures under the [cryptographic requirements](./svids.md#cryptographic-requirements).

The principal authenticates the enrollment endpoint with its [initial-trust anchors or pins](./credential-provisioning.md#initial-trust-anchors-and-pins), in whichever form the operator provisioned, or with its built-in trust store where [choosing anchors or pins](./credential-provisioning.md#choosing-anchors-or-pins) permits it. It does so at enrollment and at renewal alike.

### Enrollment Endpoint

The discovery document advertises the enrollment endpoint in its `estBaseUri` field (see [response body attributes](./trust-bundle-and-discovery.md#response-body-attributes)). The value is the absolute HTTPS URL of the enrollment endpoint, complete up to the operation segment. A principal joins the operation segment to `estBaseUri` with exactly one `/`, and appends only `/simpleenroll`, `/simplereenroll`, or `/cacerts`. The URL therefore includes the RFC 7030 path prefix and any additional path segments, for example `https://mis.example.com/.well-known/est/domain-a`. A principal treats the whole URL as opaque.

An MIS that serves several Trust Domains assigns each of them an additional path segment (`domain-a` in the example), and with it a separate enrollment endpoint URL, as the [enrollment flow](#enrollment-flow) requires.

### Interchange Formats

The binding fixes the interchange formats of the [provisioning inputs](#provisioning-inputs):

| Input | Interchange format |
| :---- | :----------------- |
| Enrollment Token | the [RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617) user-pass string `username:secret`, in UTF-8. RFC 7617 forbids a colon in the user-id, so the split is unambiguous. The two parts travel as the HTTP Basic credentials (see [authentication](#authentication)) |
| Certificate-form enrollment authorization | the formats for certificates and private keys in the [interchange formats](./credential-provisioning.md#interchange-formats). The certificate travels as the TLS client certificate (see [authentication](#authentication)) |
| Enrollment endpoint URL | `estBaseUri`, in the form defined in [enrollment endpoint](#enrollment-endpoint), for a deployment that provisions the endpoint statically |

### EST Enrollment

The principal enrolls at `/simpleenroll`, over TLS that authenticates the server, and with a client certificate when it uses the certificate-form enrollment authorization. The MIS sets the URI SAN of the issued certificate per the [exact-match rule](#binding-to-one-spiffe-id).

#### Authentication

The principal authenticates with HTTP Basic or with a TLS client certificate:

- An MIS MUST accept HTTP Basic. The secret of the Enrollment Token travels in the password field, and the MIS defines the content of the username.
- The MIS MUST NOT record the secret of the Enrollment Token (the HTTP Basic password field) in access logs, and SHOULD NOT place a TLS-terminating intermediary in front of the enrollment endpoint (see [token exposure at the server](./identity-security-considerations.md#enrollment-and-revocation-threats)).
- A TLS client certificate carries the certificate-form enrollment authorization. This is also how the MIS tells the two forms apart: a request that presents a client certificate uses the certificate-form, and a request without one carries a token. A principal MUST NOT present a client certificate at `/simpleenroll` unless it uses the certificate-form enrollment authorization. A TLS stack that offers a certificate automatically would otherwise switch the authorization form without the principal intending it.
- The MIS SHOULD return the same generic HTTP rejection for every refused token, whatever the cause. A distinction between an unknown token and a consumed one reveals to an attacker which tokens exist. Internal logs can still record the cause.
- The MIS SHOULD return the same generic rejection for every refused certificate-form enrollment authorization, whatever the cause.
- A principal MUST NOT put a `challengePassword` attribute in its CSR. RFC 7030 places the tls-unique value in that attribute, and its presence signals that the CSR carries channel-binding information. This binding does not use that proof-of-possession linking (see [operations not used](#operations-not-used)), so the attribute would misstate what the CSR contains.

#### Deferred Issuance

An MIS signals a deferred enrollment (see [retry and deferred issuance](#retry-and-deferred-issuance)) with HTTP `202 Accepted` and a `Retry-After` header. A principal MUST honor `Retry-After` and repeat the request. RFC 7030 defines the 202 response as an accepted request whose response is not yet available, so a principal does not treat it as an error.

### EST Renewal

The principal renews at `/simplereenroll`, over mTLS with its current SVID as the client certificate. The operation carries both renewal with the current key and rekeying with a new key ([RFC 7030, Section 4.2.2](https://datatracker.ietf.org/doc/html/rfc7030#section-4.2.2)).

- The Enrollment Token is not used for renewals. Renewal never changes the SPIFFE ID. A principal that needs a different SPIFFE ID enrolls again at `/simpleenroll` with a fresh enrollment authorization.
- A principal MUST include in the renewal CSR the Subject and the SubjectAltName of the certificate under renewal, as RFC 7030, Section 4.2.2 requires. It SHOULD reproduce them byte for byte, by copying the raw DER of the certificate's subject field and the `extnValue` octets of its subjectAltName extension into the CSR, rather than rebuild equivalent names from a parsed representation. Names re-encoded from parsed objects can differ in ASN.1 string type, attribute order, or element order, and a generic EST server that applies a strict reading of Section 4.2.2 refuses such a CSR. The reproduction carries no identity claim: the MIS takes the SPIFFE ID from the current SVID, and overrides any name content in the renewal CSR (see [renewal](#renewal)).
- [Issuance by CSR](./credential-provisioning.md#issuance-by-csr) treats the SPIFFE ID in a renewal CSR as optional and advisory, for the manual round-trip. This binding requires it on the wire, as above.
- HTTP 202 with `Retry-After` can occur at renewal too, for a processing delay, but never for operator review (see [renewal mechanism](#renewal-mechanism)). The principal handles it as in [deferred issuance](#deferred-issuance).

### Chain Delivery

The enrollment and renewal responses carry only the issued certificate. An MIS MUST serve `/cacerts` with every intermediate CA certificate that a principal needs to chain an SVID issued by this endpoint to a trust anchor of the Trust Domain. The resulting chain stays within the [chain limits](./svids.md#x509-svid-validation). A principal MUST NOT take trust anchors from `/cacerts`: trust anchors come from the Trust Bundle alone. A principal assembles the intermediates it presents to peers from the `/cacerts` response, per the rule for presenting a chain in the [X.509-SVID profile](./svids.md#x509-svid-profile). It MUST fetch `/cacerts` again in each enrollment and renewal round-trip, so that the intermediates it holds are never older than the leaf they support.

### Revocation Requests

The binding defines no revocation request. Revocation goes through the administrative interface of the MIS (see [requesting revocation](./revocation-status.md#requesting-revocation)).

### Operations Not Used

The binding does not use `/fullcmc`, `/serverkeygen`, `/csrattrs`, or the proof-of-possession linking of RFC 7030:

- `/fullcmc` carries CMC messages, and this binding uses only the PKCS#10 exchanges above.
- `/serverkeygen` is excluded, because the principal generates its own key (see [key rules](#key-rules)).
- `/csrattrs` adds nothing, because the MIS decides the issued name.
- Proof-of-possession linking is built on `challengePassword` and on a TLS 1.2 channel binding.

## MIS Realization (informative)

This section does not prescribe how the MIS is realized, and defines no wire API for administering enrollment authorizations: issuing and invalidating tokens, or accepting certificates. An enrollment protocol carries the request and leaves the issuance decision to CA policy. Two realizations are expected to be common:

- A policy front end terminates the enrollment protocol and signs through an existing CA that signs CSRs. The policy implementation is then independent of the CA.
- A stock CA product is configured to enforce the policy against its own certificate database. It enforces the token-form, for example, by pre-registering each principal with its identity, the token secret, and the validity period of the token, and refuses a token after that period. It enforces the certificate-form by pre-registering the accepted certificate, mapped to that identity.
