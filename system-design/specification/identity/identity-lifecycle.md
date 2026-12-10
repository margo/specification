# Identity Lifecycle and Operator Playbooks

## Lifecycle Vocabulary

A MIAF identity moves through five lifecycle phases:

1. **Enrollment**: initial issuance of an SVID for a principal.
2. **Active**: the principal holds a valid SVID and authenticates over mTLS, presenting its own SVID and validating each peer's SVID against the Trust Bundle, and is recognized by verifiers.
3. **Renewal**: refresh of an SVID before expiry.
4. **Revocation**: declaration that an issued SVID is no longer valid before its natural expiry.
5. **Re-issuance**: issuance of an SVID to a replacement principal (for example, after device replacement), typically reusing the original SPIFFE ID, though an operator MAY assign a fresh one.

Each phase is either defined normatively or covered by a playbook below. The Active phase is defined by [X.509-SVID validation](./svids.md#x509-svid-validation), [TLS Requirements](./tls-requirements.md) and [Trust Bundle and Discovery](./trust-bundle-and-discovery.md). For a principal that enrolls automatically, [Enrollment and Renewal](./enrollment-and-renewal.md) automates the Enrollment and Renewal phases; otherwise they follow the [operator provisioning playbook](#operator-provisioning-playbook). Revocation and Re-issuance start with an operator decision: the [operator revocation playbook](#operator-revocation-playbook) lists the mechanisms, and [Revocation Status](./revocation-status.md) defines how verifiers learn that a certificate is revoked.

## Operator Provisioning Playbook

This playbook has three roles. It is the path for principals in the installed mode. It is the documented fallback for [automated enrollment](./enrollment-and-renewal.md), through the manual round-trip of [issuance by CSR](./credential-provisioning.md#issuance-by-csr). It also covers the delivery of the enrollment authorization to principals that enroll automatically. Apart from the MIS endpoints, everything flows through the operator's existing provisioning channel.

For **enrollment**, the operator:

1. obtains the public key for the new SVID according to the principal's [acquisition mode](./credential-provisioning.md#acquisition-modes). In the enrolled mode, the operator accepts the CSR that the principal exports. In the installed mode, the operator generates the key pair centrally and accepts the resulting concentration of key custody (see [key handling](./credential-provisioning.md#key-handling));
2. mints an X.509-SVID for the chosen SPIFFE ID under the Trust Domain's issuing authority. The issuance is authoritative for the SPIFFE ID (see [issuance by CSR](./credential-provisioning.md#issuance-by-csr));
3. installs the SVID on the principal through its [provisioning interface](./credential-provisioning.md#provisioning-input-contract), over a channel that protects its integrity and authenticity. For an operator-generated key, see [key handling](./credential-provisioning.md#key-handling); and
4. ensures every verifier the principal will authenticate to has the Trust Bundle and any local-policy entries needed to recognize the new SPIFFE ID.

For **renewal** of a principal that does not enroll automatically, the operator repeats steps 1-3 before the current SVID expires, replacing the prior SVID in place.

For **re-issuance** after a principal is replaced, the operator follows the same workflow on the replacement principal. Reusing the original SPIFFE ID keeps the retired principal's SVID valid under the same identity until it expires, and no allowlist removal can withdraw the old credential without also withdrawing the replacement's access. Where the Trust Domain offers revocation status, the operator can instead revoke the retired certificate: revocation withdraws that certificate only, and the replacement's certificate for the same SPIFFE ID stays valid (see [requesting revocation](./revocation-status.md#requesting-revocation)). An operator SHOULD assign a fresh SPIFFE ID unless the retired principal's private key is known to be destroyed, or its SVID is close enough to expiry that the operator accepts the overlap.

For **automated enrollment**, the operator:

1. registers an [enrollment authorization](./enrollment-and-renewal.md#enrollment-authorization) for the chosen SPIFFE ID at the MIS, usually an Enrollment Token with a validity period;
2. delivers the enrollment authorization, the enrollment endpoint URL or a discovery document URL, and the initial-trust anchors or pins to the principal through its [provisioning interface](./credential-provisioning.md#provisioning-input-contract), over a channel that protects their confidentiality and integrity; and
3. ensures every verifier the principal will authenticate to has the Trust Bundle and any local-policy entries needed to recognize the new SPIFFE ID.

The principal then enrolls and renews on its own. After a lapse or the loss of its key, the operator repeats steps 1 and 2 with a fresh enrollment authorization, unless the principal holds a certificate-form enrollment authorization (see [lapse and recovery](./enrollment-and-renewal.md#lapse-and-recovery)). The operator verifies a request for a fresh Enrollment Token over the same out-of-band channel as the first delivery (see [lapse social engineering](./identity-security-considerations.md#enrollment-and-revocation-threats)).

The [provisioning channel](./identity-framework.md#terminology) itself is deployment-specific and out of scope. The inputs a principal accepts, and their formats, are defined in the [provisioning input contract](./credential-provisioning.md#provisioning-input-contract).

## Operator Revocation Playbook

A deployment withdraws an SVID's access through one of the mechanisms below. The first three are available in every deployment. The fourth needs a Trust Domain that offers [revocation status](./revocation-status.md).

1. **Verifier allowlist removal**: where a verifier keeps an allowlist of the identities it accepts, the operator removes the SPIFFE ID from it. This withdraws authorization at the application layer - the certificate itself is not revoked and stays valid until it expires. It is precise - it removes one principal's access without affecting any other - and is recommended for routine use where such a list exists.
2. **Trust Bundle rotation**: the operator removes the compromised trust anchor from the Trust Bundle, invalidating every SVID that chains to it. This is heavy-handed but effective when an entire issuance authority is compromised. See the [Trust Anchor Rotation Playbook](#trust-anchor-rotation-playbook) below, which also covers the case where the issuer is an intermediate CA whose anchor is the root above it.
3. **Expiry**: wait for the SVID to expire. This is viable only with shorter SVID lifetimes.
4. **Certificate revocation**: the operator revokes the certificate at the MIS, which lists it on the CRL of its issuing CA (see [requesting revocation](./revocation-status.md#requesting-revocation)). Revocation withdraws one certificate without affecting any other, including other certificates for the same SPIFFE ID. It reaches every verifier that holds the CRL list, including a WFM Client that verifies its WFM, and the verifier rejects the certificate itself, not only its authorization. Revoking a certificate does not withdraw the enrollment authorization that obtained it, and withdrawing an enrollment authorization does not revoke the certificates already issued (see [responding to a compromised principal](./identity-security-considerations.md#responding-to-a-compromised-principal)).

None of these options is instantaneous. Allowlist removal takes effect promptly only where the verifier re-evaluates its authorization policy per request; a Trust Bundle rotation propagates no faster than the fleet's refresh interval; a revocation reaches a verifier only after the MIS publishes the CRL and the verifier retrieves it (see [revocation delay](./revocation-status.md#revocation-delay)). In each case a long-lived mTLS connection can keep the affected peer authenticated until the connection is re-established (see [session lifetime and re-validation](./tls-requirements.md#session-lifetime-and-re-validation)).

## Trust Anchor Rotation Playbook

Rotating a Trust Domain's trust anchor is routine CA lifecycle. This playbook is informative operator guidance; the normative rule it relies on is the [X.509-SVID validation](./svids.md#x509-svid-validation) rule that a verifier accepts an SVID chaining to any anchor in the current Trust Bundle. That is what lets a bundle carry the old and new anchors together during an overlap. Because a verifier only learns about anchor changes when it refreshes the Trust Bundle (see [Trust Bundle retrieval endpoint](./trust-bundle-and-discovery.md#trust-bundle-retrieval-endpoint)), sequence a rotation so that no principal is asked to validate, or authenticate with, material its peers have not yet learned to trust:

1. **Publish both anchors.** Add the new trust anchor to the Trust Bundle alongside the old one and publish the updated bundle.
2. **Wait for propagation.** Allow every verifier to refresh the bundle before proceeding: at least the longest refresh interval in use across the fleet, extended to cover realistic offline windows for intermittently connected principals. Setting the bundle's `spiffe_refresh_hint` (see [selecting and refreshing the bundle](./trust-bundle-and-discovery.md#selecting-and-refreshing-the-bundle)) puts every principal on the same refresh interval, so this wait has one known value to measure against.
3. **Switch issuance.** Issue new SVIDs (and renewals) so they chain to the new anchor. SVIDs that chain to the old anchor remain valid and keep validating, because both anchors are in the bundle.
4. **Retire the old anchor.** Remove the old anchor from the bundle only once no SVID still chains to it: after all principals have renewed, or after the last old SVID has expired. Removing it earlier revokes every remaining SVID that chains to it (which is exactly the intent when rotation is used for compromise response, and an outage otherwise).

Where the MIS operates as an intermediate CA beneath an enterprise or offline root (see the [MIS deployment patterns](./identity-framework.md#deployment-patterns-informative)), the trust anchor in the bundle is that root, not the issuing intermediate. Rotation and bundle-level revocation then act at the root: replacing an intermediate issuer under an unchanged root needs no bundle change and does not follow this playbook, while removing the root anchor invalidates every SVID chaining through it, not only those from one intermediate.

## SVID Lifetime Guidance

MIAF favours short SVID lifetimes: short lifetimes keep the blast radius low and let expiry double as revocation. The right value depends on the principal's connectivity:

- A connected principal SHOULD use an SVID lifetime of 7 days or less.
- An intermittently connected principal SHOULD use an SVID lifetime of at least 2.5 times its realistic offline window, and otherwise as short as possible. With the renewal time drawn between 40% and 60% of the lifetime (see [timing and retry](./enrollment-and-renewal.md#timing-and-retry)), the latest renewal time then leaves one full offline window before expiry (0.4 × 2.5 = 1).
- Where an SVID lifetime exceeds 7 days, the deployment SHOULD use at least one of two controls: revocation status that the Trust Domain offers (see [Revocation Status](./revocation-status.md)), or a verifier policy that lists each accepted principal individually, for example an accepted-client policy that lists each WFM Client (see [authorization](./wfm-identity-profile.md#authorization)).

An MIS that serves [automated enrollment](./enrollment-and-renewal.md) MUST apply an operator-configured maximum lifetime to every SVID it issues in the Trust Domain, and MUST NOT issue an SVID with a longer lifetime. The MIS MAY apply stricter maximums, for example for each issuing profile or for each principal class. A stock CA product meets this rule with its maximum validity setting, so the rule needs no policy front end.

This specification sets no fixed upper value for the lifetime, because a realistic offline window depends on the deployment.

These values assume that a principal whose renewal time passed while it was offline attempts renewal immediately on reconnection. They cover one offline window: an offline period longer than the window the operator sized for still expires the SVID, and the principal lapses (see [lapse and recovery](./enrollment-and-renewal.md#lapse-and-recovery)). Short lifetimes do not limit an attacker who can keep renewing (see [rogue persistence](./identity-security-considerations.md#enrollment-and-revocation-threats)).

Validity-period evaluation depends on the verifier's clock (see [certificate validation](./tls-requirements.md#certificate-validation)). Operators SHOULD account for devices with weak clocks when choosing SVID lifetimes. A deployment that cannot assure clock integrity SHOULD NOT rely on expiry alone for revocation.

A principal in the installed mode renews only by re-provisioning, so short lifetimes cost the operator one provisioning action for each renewal. The operator weighs the values above against that cost.
