# Margo Identity and Authorization Framework

The Margo Identity and Authorization Framework (MIAF) is Margo's common foundation for identity, authentication, and authorization. It is built on cryptographically verifiable credentials aligned with open cloud-native identity standards, notably [SPIFFE](https://spiffe.io/).

MIAF defines:

- a **Trust Domain** model and the **SPIFFE ID** namespace for identifying Margo components;
- an **X.509-SVID** profile (an X.509 certificate carrying a SPIFFE ID in its URI SAN) as the credential a component presents;
- the **SPIFFE bundle** (a JWK Set per [RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517)) as the format for distributing trust anchors, located through an optional [discovery document](./trust-bundle-and-discovery.md);
- the **Margo Identity Service (MIS)** as the identity-authority role within a Trust Domain; and
- a [cryptographic baseline](./svids.md#cryptographic-requirements) for SVIDs and a [TLS baseline](./tls-requirements.md) for the connections that MIAF governs, with authentication between principals by mTLS using X.509-SVIDs validated against the Trust Bundle.

The framework is generic: it does not define a specific identity profile. Identity profiles are layered on top. The [Margo WFM Identity Profile](./wfm-identity-profile.md) is the first such profile, naming WFMs and WFM Clients and applying MIAF authentication to the [Margo Management Interface](../margo-management-interface/api-requirements-and-security.md). [Enrollment and Renewal](./enrollment-and-renewal.md) automates how these principals obtain and renew their SVIDs, and [Revocation Status](./revocation-status.md) defines how a verifier learns that a peer's SVID was revoked.

Authentication is mTLS with an X.509-SVID. Authorization is performed locally by each verifier, based on the peer's verified SPIFFE ID. There is no central authorization server.

## Terminology

The following terms form the common vocabulary for Margo's non-human identity and authorization model. Some are adopted directly from SPIFFE; others are Margo-specific. This section is the authoritative definition of these terms: other Margo documents link here instead of restating them.

These identities belong to *non-human* **Margo components**: the logical units of the Margo system such as the Device Fleet Manager (DFM), Workload Fleet Manager (WFM), their clients, and infrastructure services such as registries or observability collectors. Which of their interfaces MIAF governs is defined in [Scope and Applicability](#scope-and-applicability).

Terms adopted from SPIFFE, used here as SPIFFE defines them:

- **Trust Domain**: the governed security boundary within which identities are issued and mutually recognized, a trust-root-backed identity namespace and policy boundary. A Trust Domain defines its authoritative trust anchors (the X.509 authority certificates published for the domain), the namespace for SPIFFE IDs, and the policies for identity lifecycle and authorization.
- **SPIFFE ID**: a URI of the form `spiffe://<trust-domain>/<path>` that names an identity within a Trust Domain. MIAF adopts [SPIFFE ID](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md) syntax and validation rules by reference and defines Margo path conventions where needed (see [Identity model](#identity-model)).
- **SPIFFE Verifiable Identity Document (SVID)**: the verifiable credential representing an identity within a Trust Domain. An SVID binds a SPIFFE ID to a key pair. Its profile, cryptography, and validation are defined in [SVIDs](./svids.md).
- **Trust Bundle**: the cryptographic material (X.509 trust anchors) used to validate SVIDs issued within a Trust Domain, distributed as a SPIFFE bundle (see [Trust Bundle and Discovery](./trust-bundle-and-discovery.md)).

Terms introduced by MIAF:

- **Principal**: a non-human Margo component that holds, or is being provisioned with, a SPIFFE identity in a Trust Domain. WFMs and WFM Clients are the principals for which an identity profile exists today. An Edge Compute Device participates through the WFM Client it hosts; the device itself becomes a principal only under a future identity profile (for example, one for device fleet management).
- **Verifier**: a Margo component that validates a peer's SVID and then authorizes the call locally, using the SPIFFE ID that SVID carries.
- **Margo Identity Service (MIS)**: the identity-authority **role** within a Trust Domain. The MIS issues SVIDs, serves automated enrollment where it is offered, publishes the discovery document, the Trust Bundle, and any CRLs, and enforces MIAF's cryptographic and SVID-profile rules. The MIS is defined by its responsibilities, not by a specific API (see [The MIS role](#the-mis-role)).
- **Acquisition mode**: how a principal's SVID is acquired, keyed on who generates and first holds the private key. Two modes are defined: **installed** and **enrolled** (see [acquisition modes](./credential-provisioning.md#acquisition-modes)). The enrolled mode is distinct from the Enrollment lifecycle phase, which every principal passes through in either mode.
- **Provisioning input**: a named item a principal must accept to participate in a Trust Domain: its SVID, its private key when the operator supplies one, its trust material, and the identifiers its identity profile defines (see [provisioning input contract](./credential-provisioning.md#provisioning-input-contract)).
- **Provisioning channel**: the operator's existing means of placing material onto a principal (device-management tooling, configuration management, or installer media, for example). The channel is deployment-specific and out of scope. MIAF standardizes what the channel carries (the provisioning inputs) and what takes them in (the provisioning interface), not the channel itself.
- **Provisioning interface**: how a principal accepts its provisioning inputs (a file, a mounted secret, an environment variable, or a configuration API, for example). The provisioning channel delivers the inputs, and the provisioning interface takes them in.
- **Enrollment authorization**: the input that permits the MIS to issue an SVID for exactly one SPIFFE ID. It proves the principal's entitlement to the MIS, as the initial-trust anchors or pins prove the MIS to the principal (see [enrollment authorization](./enrollment-and-renewal.md#enrollment-authorization)). At renewal, the current SVID takes its place.
- **Enrollment Token**: the form of enrollment authorization that every MIS serving automated enrollment accepts: a short-lived token that the operator issues for one SPIFFE ID and delivers to the principal out of band (see [Enrollment Token properties](./enrollment-and-renewal.md#enrollment-token-properties)).
- **Revocation status**: information that tells a verifier whether an issued SVID was revoked before its expiry. MIAF distributes it as X.509 CRLs, located through the discovery document (see [Revocation Status](./revocation-status.md)).
- **Policy-based authorization**: each verifier makes authorization decisions locally, based on the peer's verified SPIFFE ID. MIAF does not use OAuth-style token scopes or a central authorization server.

## Framework Overview

MIAF has four moving parts: the **Trust Domain**, the **Margo Identity Service (MIS)**, the **Margo components** that hold and verify identities, and the **Trust Bundles** each Trust Domain publishes. Each SPIFFE ID belongs to exactly one Trust Domain, and a verifier validates SVIDs against its own Trust Domain's Trust Bundle. A component acts as a **principal** when it presents its own SVID and as a **verifier** when it validates a peer's SVID.

Once a component holds an SVID:

1. **Acquire trust material.** The component acquires its Trust Domain's Trust Bundle: it either locates the bundle through the discovery document and retrieves it over HTTPS, or receives the bundle through operator-provided configuration or out-of-band delivery (see [initial trust bootstrap](./tls-requirements.md#initial-trust-bootstrap)).
2. **Authenticate to peers.** The component and peer complete an mTLS handshake: the component presents its X.509-SVID, and the peer validates the chain against the Trust Bundle.
3. **Authorize the call.** The peer applies its local policy to the now-verified SPIFFE ID.

A component obtains its SVID through one of the [acquisition modes](./credential-provisioning.md#acquisition-modes).

## Scope and Applicability

MIAF is a general foundation: any Margo component MAY adopt it, and future identity profiles will extend it to new principal classes. In this release, MIAF governs:

- the **MIS trust endpoints**: the discovery document and Trust Bundle retrieval described in [Trust Bundle and Discovery Endpoints](./trust-bundle-and-discovery.md);
- the **MIS enrollment endpoint** and the CRLs of the Trust Domain, described in [Enrollment and Renewal](./enrollment-and-renewal.md#est-binding) and [Revocation Status](./revocation-status.md); and
- the **Workload Fleet Management interface**, through the [WFM Identity Profile](./wfm-identity-profile.md), which is the only identity profile defined so far.

These interfaces are of two kinds. On an interface between principals, such as the Workload Fleet Management interface, both ends authenticate each other with X.509-SVIDs, and an identity profile defines the principals and what they may call. On the MIS endpoints, only the client is a principal. The MIS is a role, not a principal: it authenticates with a server certificate that the principal validates against its [initial-trust anchors or pins](./tls-requirements.md#initial-trust-bootstrap), and this framework defines its endpoints directly, without an identity profile. The rules for principals apply to the principal's end of these connections, and the MIS follows the rules of [the MIS role](#the-mis-role).

Other Margo components (the Device Fleet Manager, observability collectors, or component registries, for example) MAY hold MIAF identities, but no identity profile is defined for their interfaces yet, so how they authenticate is not governed here until such a profile exists. For an interface into an external ecosystem that carries its own established authentication convention (such as an OCI registry), a component's X.509-SVID is expected to serve as the root credential it uses to obtain an ecosystem-native credential, rather than as the wire-level authentication mechanism itself.

Each principal belongs to a single Trust Domain. A WFM and its WFM Clients share one Trust Domain, and that shared Trust Domain is the basis of their mutual recognition. An operator MAY run several independent Trust Domains, for example, to separate environments or tiers of differing criticality; these Trust Domains do not trust one another. Trust across Trust Domains (federation) is not defined in this release and is expected to be addressed in a future revision (see below).

### Future Work (informative)

Future releases are expected to add:

- **A device identity profile.** It defines a WFM-independent device identity, represented as an SVID under rules of its own. With such a profile, the device itself can enroll and deliver SVIDs to the workloads it hosts over the [SPIFFE Workload API](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Workload_API.md), as a third acquisition mode. Attestation authenticates the device, never its WFM relationship: which WFM a client belongs to remains operator registration policy. Candidates for the profile are:
  - device attestation and normative key-protection rules;
  - hardware-backed forms of the [enrollment authorization](./enrollment-and-renewal.md#enrollment-authorization), for example one based on an IEEE 802.1AR IDevID, which also removes the operator action after a lapse;
  - issuance of one SPIFFE ID to a set of keys that the operator registers (see [replicas](./enrollment-and-renewal.md#replicas-informative));
  - one enrollment authorization for a batch of devices; and
  - automated bootstrap mechanisms rooted in the supply chain (FDO or BRSKI, for example), adopted as further enrollment bindings, that fill the [out-of-band channel](./credential-provisioning.md#precondition) for the initial bootstrap inputs. Operator provisioning through the [operator provisioning playbook](./identity-lifecycle.md#operator-provisioning-playbook) remains valid alongside them.
- **Traffic-inspecting proxies.** Authentication and enrollment for deployments where exempting Margo endpoints from TLS inspection is not feasible (see [traffic-inspecting proxies](./tls-requirements.md#traffic-inspecting-proxies)).
- **Federation across Trust Domains**, so that a principal can recognize SVIDs of another Trust Domain.
- **Revocation status for verifiers that cannot fetch CRLs**, and a portable operator API for token administration and revocation.

## Relationship to SPIFFE

MIAF reuses SPIFFE identity primitives rather than inventing Margo-specific credential formats or trust semantics. This framework:

- adopts by reference the SPIFFE concepts of **Trust Domain**, **SPIFFE ID**, **X.509-SVID**, and **Trust Bundle**;
- profiles or constrains those standards where Margo needs additional rules; and
- defines Margo-specific behavior for discovery and the MIS role, and constrains the SPIFFE ID path namespace to paths beginning with `/margo/`.

MIAF references the current published text of each SPIFFE specification instead of a pinned revision: SPIFFE versions its specifications by [stability level](https://github.com/spiffe/spiffe/blob/main/standards/STABILITY.md), not release tag, and every document MIAF adopts is at **Stable**, where breaking changes are reserved for critical security fixes.

| Topic | Source | Notes |
| :---- | :----- | :---- |
| SPIFFE ID syntax and validation rules | [SPIFFE ID](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md), adopted by reference | Margo defines only path conventions where needed. |
| X.509-SVID baseline semantics | [SPIFFE X.509-SVID](https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md), adopted by reference and constrained | Margo adds the profile constraints in [SVIDs](./svids.md#x509-svid-profile). |
| Trust Bundle | [SPIFFE Trust Domain and Bundle](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Trust_Domain_and_Bundle.md), adopted by reference | Margo serves a single SPIFFE bundle per Trust Domain and defines discovery conventions around it. |
| Bundle endpoint | [SPIFFE Federation](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Federation.md), bundle-endpoint model adopted by reference | The Trust Bundle retrieval endpoint follows the bundle-endpoint model (one URL per Trust Domain). The `https_web` and `https_spiffe` endpoint profiles are candidates for future adoption; this release authenticates retrieval per [initial trust bootstrap](./tls-requirements.md#initial-trust-bootstrap). |
| Discovery document | Margo | Not part of SPIFFE; defined in [Trust Bundle and Discovery Endpoints](./trust-bundle-and-discovery.md#discovery-document-endpoint). |

MIAF does not adopt the SPIFFE Workload API, and it does not adopt the node and workload attestation of SPIFFE implementations such as SPIRE. In SPIRE, attestation authenticates each issuance, and automatic issuance makes lifetimes of a few hours practical. Under MIAF, the operator authorizes each issuance: directly through the provisioning channel (see [credential provisioning and acquisition](./credential-provisioning.md)), or through an [enrollment authorization](./enrollment-and-renewal.md#enrollment-authorization) that it delivers over that channel. Unlike in a SPIRE deployment, under MIAF:

- MIAF does not require the MIS to authenticate the device or the process that holds a key. The only required check at issuance is the operator's approval, given directly or through an enrollment authorization.
- Intermittently connected principals need SVID lifetimes longer than a SPIRE deployment would use, so expiry alone is not always an adequate revocation mechanism (see [SVID lifetime guidance](./identity-lifecycle.md#svid-lifetime-guidance) and [Revocation Status](./revocation-status.md)).
- MIAF requires no attestation that binds a key to the hardware of a device.

SPIFFE itself specifies no attestation: the SPIFFE Workload API leaves the authentication of the caller to the implementation. MIAF also does not claim SPIFFE Federation conformance. SPIFFE Federation requires a client to support the `https_web` and `https_spiffe` endpoint profiles. MIAF uses neither and authenticates retrieval by its own [initial trust bootstrap](./tls-requirements.md#initial-trust-bootstrap), so a SPIFFE Federation client does not necessarily work against an MIS.

## Identity Model

- **Identity representation.** An identity is named by a **SPIFFE ID** and represented by an **SVID** issued under the Trust Domain's MIS.
- **Path namespace.** A SPIFFE ID issued under a MIAF identity profile MUST have a path beginning with `/margo/`. Each identity profile claims a non-conflicting sub-prefix and defines its structure (the path conventions for WFMs and WFM Clients are in the [WFM Identity Profile](./wfm-identity-profile.md)). So that `/margo/` remains a reliable signal of MIAF provenance, a non-MIAF SVID in the same Trust Domain MUST NOT use it. The MIS MUST NOT issue an SVID whose path begins with `/margo/` unless the path conforms to a MIAF identity profile. An MIS built on a stock CA can apply this check in the operator's workflow, when the operator chooses the SPIFFE ID, before issuance.
- **Uniqueness.** Each SPIFFE ID names a single identity within its Trust Domain.
- **Lifecycle.** All identities follow the [lifecycle vocabulary](./identity-lifecycle.md#lifecycle-vocabulary).
- **Extensibility.** The MIS, Trust Domain, SVID, and Trust Bundle concepts are generic; further profiles may be added for new principal classes without redefining the framework.

## The MIS Role

The **Margo Identity Service (MIS)** is a role, not a specific service. Within a Trust Domain, the MIS is responsible for:

- issuing X.509-SVIDs to principals;
- serving the [Trust Bundle retrieval endpoint](./trust-bundle-and-discovery.md#trust-bundle-retrieval-endpoint) and, when used, the [discovery document endpoint](./trust-bundle-and-discovery.md#discovery-document-endpoint) over HTTPS;
- where the Trust Domain serves principals that enroll automatically, serving the [EST binding](./enrollment-and-renewal.md#est-binding) and keeping the [issuance record](./enrollment-and-renewal.md#issuance-rules);
- where the Trust Domain offers revocation status, [publishing CRLs](./revocation-status.md#publishing-the-crls); and
- enforcing MIAF's cryptographic and SVID-profile requirements.

Anything that meets these responsibilities can fill the role: [SPIRE](https://spiffe.io/docs/latest/spire-about/), a CA configured for a MIAF profile, an operator's provisioning workflow, or something else. The wire contracts MIAF fixes for the MIS are the two HTTPS trust endpoints above and, where the MIS serves automated enrollment, the [EST binding](./enrollment-and-renewal.md#est-binding). Beyond these, MIAF does not standardize how the MIS issues SVIDs, and conformance is judged by behavior rather than by API surface. A deployment that issues SVIDs only through the installed mode or the manual round-trip of [issuance by CSR](./credential-provisioning.md#issuance-by-csr) needs no enrollment endpoint, so an operator's provisioning workflow can still fill the role. A principal does not depend on a specific MIS implementation (see [MIS independence](./credential-provisioning.md#mis-independence)).

A conformance test can check that behavior on the SVIDs an MIS issues, without an issuance API (informative). The test can check that each issued SVID:

- conforms to the [X.509-SVID profile](./svids.md#x509-svid-profile), including its leaf constraints;
- conforms to the [cryptographic requirements](./svids.md#cryptographic-requirements);
- carries a SPIFFE ID in the Trust Domain that conforms to the [path namespace](#identity-model) rules and to the path rules of its identity profile; and
- where the MIS serves automated enrollment, has a lifetime no longer than the operator-configured maximum (see [SVID lifetime guidance](./identity-lifecycle.md#svid-lifetime-guidance)).

### Deployment Patterns (informative)

Three common ways to fulfil the MIS role. The framework requirements above apply equally to all of them.

| Pattern | Description | Typical use case |
| :--- | :---------- | :--------------- |
| **Self-signed root CA** | A CA operating as a self-signed root, issuing SVIDs directly. | Self-contained or air-gapped environments. |
| **Intermediate CA under enterprise PKI** | A CA operating as an intermediate, chaining SVIDs to an enterprise or offline root. | Enterprise environments aligned with corporate PKI. |
| **SPIFFE-conformant identity service** | A SPIFFE-conformant service such as SPIRE, configured with the Margo path conventions and Trust Bundle distribution. | Cloud-native or service-mesh environments. |

A SPIFFE-conformant identity service, and a CA without EST support, can serve the [EST binding](./enrollment-and-renewal.md#est-binding) through a policy front end (see [MIS realization](./enrollment-and-renewal.md#mis-realization-informative)). [Revocation status](./revocation-status.md) needs issuing CAs that publish CRLs. SPIRE, for example, publishes none.
