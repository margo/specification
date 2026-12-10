# Revocation Status

SPIFFE defines no revocation protocol for an individual SVID, and relies on short lifetimes instead. The SVID lifetime of an intermittently connected principal is sized to its realistic offline window (see [SVID lifetime guidance](./identity-lifecycle.md#svid-lifetime-guidance)), so expiry alone does not withdraw a compromised SVID in time. This section defines revocation status for individual SVIDs, distributed as X.509 CRLs.

## Scope

The rules in this section apply to the MIS of a Trust Domain that advertises `crlUris`, and to every verifier that holds a CRL list. A verifier applies them the same way in the installed and enrolled modes, because it verifies peers regardless of which mode supplied its own SVID.

Obtaining the CRL list is a separate capability:

- A principal that implements the enrolled mode MUST be able to retrieve a discovery document, resolve `crlUris` from it, and apply the [consuming rules](#consuming-the-crls).
- A principal in the installed mode MAY implement retrieval of the discovery document. Where it does, it applies the rules of this section in full.

Whether a verifier holds the CRL list in a deployment is the operator's choice (see [operating without revocation status](#operating-without-revocation-status)).

## Requesting Revocation

An MIS MUST allow an operator to revoke a certificate it issued. The request is an administrative act at the MIS, and this specification defines no wire API for it. A binding MAY additionally provide a revocation request in its protocol. The [EST binding](./enrollment-and-renewal.md#revocation-requests) does not.

Routine re-issue is not revocation. It adds no CRL entry, and the predecessor stays valid until it expires. A CRL entry is the only way for the MIS to withdraw an issued certificate before it expires.

## Distributing Revocation Status

The Trust Domain maintains a list of CRL URLs, `crlUris`, with one URL for each issuing CA. The list reaches a verifier only through the [discovery document](./trust-bundle-and-discovery.md#response-body-attributes), which carries it as a field. The list cannot be provisioned as a static input, because it changes whenever the set of issuing CAs changes.

A verifier checks the signature of a CRL against the issuer of the peer's leaf certificate, taken from the chain the peer presented (see [verifying and replacing a CRL](#verifying-and-replacing-a-crl)), so a CRL that another CA signed does not verify. A separate CRL-signing CA is therefore not supported. A CRL authenticates itself through its signature, so it can be served over plain HTTP, including from the CRL endpoint of a stock CA product. The signature gives authenticity, but not freshness: over plain HTTP, an on-path attacker can replay an older CRL that is still within its validity period (see [CRL staleness window](./identity-security-considerations.md#enrollment-and-revocation-threats)). Serving the CRLs over HTTPS closes that replay. MIAF defines no server-identity rule for a CRL URL, so HTTPS closes the replay only where the verifier authenticates the CRL server, for example with its initial-trust anchors or pins, or with its system trust store.

The consuming rules below fail open by default. For an intermittently connected principal, an outage longer than the validity period of a CRL is a normal condition. Refusing connections without fresh revocation status would turn that outage into a loss of connectivity to otherwise trusted peers. A verifier can offer a stricter policy that the operator configures explicitly. The choice trades availability against accepting a peer whose revocation status is unknown (see [CRL staleness window](./identity-security-considerations.md#enrollment-and-revocation-threats) and [revocation status as a denial of service](./identity-security-considerations.md#enrollment-and-revocation-threats)).

## Publishing the CRLs

These rules apply to the MIS of a Trust Domain that advertises `crlUris`:

- The MIS MUST list a CRL for every CA that issues SVIDs in the Trust Domain, or has issued SVIDs that have not yet expired. It MUST keep publishing CRLs for such a CA after that CA stops issuing SVIDs. A verifier that finds a presented issuer missing from the list it holds cannot tell a stale or misconfigured list from one an attacker stripped, so it logs the missing entry (see [missing revocation status](#missing-revocation-status)).
- The MIS MUST publish complete CRLs that conform to the CRL profile of [RFC 5280, Section 5](https://datatracker.ietf.org/doc/html/rfc5280#section-5), including version 2, the `nextUpdate` field, and the Authority Key Identifier and CRL Number extensions. Delta CRLs are not used.
- The MIS MUST publish an updated CRL within 24 hours of a revocation. It MUST NOT set the validity period of a CRL longer than 7 days.
- The MIS SHOULD support `ETag` and `Last-Modified` caching on the CRL endpoint it serves.

## Consuming the CRLs

These rules apply to a verifier that holds a CRL list.

### Retrieval

- A verifier MUST attempt to retrieve and refresh every listed CRL. It retrieves each listed CRL as soon as it obtains the list, and retries a failed attempt under the randomized backoff of [timing and retry](./enrollment-and-renewal.md#timing-and-retry). Unlike a renewal, it keeps retrying past the expiry of its own SVID, as long as the URL stays listed.
- A verifier MUST NOT make CRL retrieval a step of connection establishment. Refresh is a background activity.
- A verifier SHOULD poll more often than the `nextUpdate` of a held CRL, with HTTP conditional requests (`If-Modified-Since` or `If-None-Match`). Every 12 to 24 hours is a reasonable choice. Polling detects a revocation published early, at little bandwidth cost. `nextUpdate` is the refresh deadline for the held copy, not the end of its enforcement.
- A verifier that consults CRLs SHOULD refresh the discovery document at least as often as the shortest validity period among the CRLs it holds. The rule on a removed `crlUris` field in [missing revocation status](#missing-revocation-status) depends on that refresh.

### Checking a Peer

- A verifier MUST refuse a connection to a peer whose SVID a held CRL lists, whatever the age of that CRL.
- A verifier MUST check the peer's leaf certificate against the CRL that the leaf's issuer signed. This specification defines no check of an intermediate in the presented chain. A compromised issuing CA remains a case for [Trust Bundle rotation](./identity-lifecycle.md#trust-anchor-rotation-playbook).
- By default, a verifier MUST NOT refuse a connection because revocation status is unavailable, stale, or absent. A verifier MAY allow an operator to require usable revocation status for the peer. That policy MUST require explicit operator configuration. Without it, a verifier that has not yet retrieved a listed CRL verifies without it until its first successful retrieval.
- A verifier MUST NOT fetch revocation status from the CRL Distribution Points (CRLDP) or Authority Information Access (AIA) extensions of a certificate. [X.509-SVID validation](./svids.md#x509-svid-validation) already prohibits AIA fetching, and this rule extends the prohibition to CRLDP. The `crlUris` list carries centrally what CRLDP entries in the certificates would carry, so the certificates point nowhere for revocation status.

### Verifying and Replacing a CRL

- A verifier MUST verify the signature of a CRL before it applies the CRL. It MUST verify the signature with the certificate of the leaf's issuer, taken from the chain the peer presented, per [RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280) processing. Where the issuer is a trust anchor that the presenter omitted, the issuer's certificate comes from the Trust Bundle. If the issuer's certificate carries a key usage extension, the verifier MUST verify that `cRLSign` is set before it applies the CRL. Verification happens at the point of use and not at retrieval, so a verifier needs no intermediates of its own to hold a CRL.
- A retrieved CRL MUST NOT replace a held, verified CRL until it has passed the signature and key usage checks above. A verifier can hold a retrieved CRL until those checks, and keeps applying the verified copy in the meantime.
- A verifier MUST NOT apply a CRL that lacks the CRL Number (`cRLNumber`) extension. For the same issuer and CRL scope, it MUST reject a retrieved CRL whose `cRLNumber` is lower than that of the held, verified copy, and MUST log the rejection. An equal number leaves the held copy unchanged. Rejecting a retrieved CRL does not discard the held copy, even when that copy is past its `nextUpdate`. The comparison identifies the issuer by its name and its verified signing key, not by the retrieval URL or by the issuer name alone.

### Missing Revocation Status

- A verifier MUST log each validation it performs without usable revocation status, and SHOULD raise an operator-visible signal. A verifier is without usable revocation status in three cases: it holds no copy of a listed CRL yet, a held copy is past its `nextUpdate`, or a presented issuer matches no entry in the list it holds. The third case indicates a stale or misconfigured list, and the next refresh of the discovery document repairs a stale one.
- When a refreshed discovery document no longer carries `crlUris`, the verifier logs the change at once. It keeps applying its held CRLs until their `nextUpdate`, and then discards them. After that, the default policy permits verification without revocation status. Removing `crlUris` MUST NOT disable an operator-configured requirement for usable revocation status: a verifier with that requirement refuses connections for which revocation status is absent.

## Revocation Delay

A revocation reaches a verifier after two delays: the MIS publishes the updated CRL, and the verifier then retrieves it. With publication within 24 hours and polling every 24 hours, a revocation can remain unknown to a verifier for close to 48 hours, even while both endpoints are reachable and operate normally. This is not a guaranteed maximum: the polling interval is guidance, and a failed retrieval extends the delay. A deployment that needs faster propagation uses shorter publication and polling intervals. A connection that was established before the verifier applied the revocation stays open no longer than [session lifetime and re-validation](./tls-requirements.md#session-lifetime-and-re-validation) allows.

The validity period of a CRL places no limit on the SVID lifetime. The [CRL staleness window](./identity-security-considerations.md#enrollment-and-revocation-threats) threat records the residual risk of a held copy that grows stale.

## Operating Without Revocation Status

A deployment can operate without revocation status at two different scopes. A Trust Domain that advertises no `crlUris` opts out for every verifier. An operator who provisions no discovery document URL to a verifier opts out for that verifier, because a verifier that never retrieves the discovery document never holds the CRL list. An isolated, statically provisioned verifier is the typical case, and a constrained device in the installed mode is another. Under the default policy, both cases permit verification without revocation status, and the deployment accepts the residual risk. An operator-configured requirement for usable revocation status still applies in both cases: these opt-outs do not override it.

A Trust Domain that does not advertise `crlUris` offers no revocation status beyond the other mechanisms of the [operator revocation playbook](./identity-lifecycle.md#operator-revocation-playbook). CRLs address three cases that these mechanisms do not: an accepted-client policy that admits a whole namespace, an SVID lifetime too long for expiry alone, and a WFM Client that verifies the SVID its WFM presents. Where a lifetime is short enough for expiry to serve as the revocation mechanism, a future identity profile can exempt its own principal classes from the rules of this section.
