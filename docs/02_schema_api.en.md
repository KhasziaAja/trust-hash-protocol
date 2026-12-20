# Standard Schema & Validation API Specification


> **Terminology correspondence:** Schema/API identifiers `assurance_tier`, `min_assurance_tier`, `lowest_ancestor_tier`, and enum values `TIER_1_ANCHOR` / `TIER_2_VERIFIED` / `TIER_3_ENTRY` are kept unchanged for compatibility; they denote Assurance Level A / B / C respectively (A strongest, C weakest; the effective level is pulled down to the weakest link). The disclosure layer is Public / Foundry Core; "Tier" is reserved for economic access / license tiers.

**Document ID:** `TH-SPEC-02` | **Layer:** Public ( Protocol Specification)

## 1. Overview & Interoperability Principles

To serve as a cross-domain "nutritional label" for high-assurance data, the **Trust-Hash Protocol** defines a serialization format—the **Trust-Hash Certificate (`THC-v1`)** [Defined format]—and a stateless **Validation API** [Defined interface]. Deterministic canonical serialization and the protobuf / JSON-LD bindings are not yet finalized [Not implemented] (`../ISSUES.en.md` Issue #07).

The schema is designed for low-latency ingestion across heterogeneous downstream consumers, including AI pre-training pipelines, R&D failure repositories, edge telemetry gateways, and actuarial risk engines.

### Compatibility with Existing Provenance Standards
Trust-Hash does not replace existing container-level signing standards (such as **C2PA**, **W3C DID**, or **X.509 PKI**). Instead, `THC-v1` operates as an orthogonal payload-process attestation layer that is intended to be embeddable into C2PA custom assertions or W3C Verifiable Credentials [Hypothesis] [Not implemented] (`../ISSUES.en.md` Issue #07).

## 2. Standard JSON Schema (`Trust-Hash Certificate v1.0`)

Under the design, every dataset or telemetry stream passing the Triple-Filter Audit (TFA) would be issued a cryptographically signed `THC-v1` manifest [Defined format] [Not implemented issuance].

```json
{
  "$schema": "https://trust-hash.org/schemas/certificate/v1.0.json",
  "protocol_version": "1.0.0",
  "certificate_id": "thc:sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "issued_at": "2026-11-21T11:30:00Z",
  "assurance_tier": "TIER_1_ANCHOR",
  "payload_binding": {
    "content_hash": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "domain_category": "R_AND_D_EXPERIMENTAL_LOG",
    "privacy_mode": "ZKP_SHIELDED"
  },
  "tfa_attestation": {
    "composite_trust_score": 0.942,
    "nns_naturalness": {
      "passed": true,
      "entropy_grade": "HIGH_THERMAL_NOISE"
    },
    "pt_causal_integrity": {
      "passed": true,
      "iteration_depth": 47,
      "frontier_expansion": true
    },
    "ao_physical_alibi": {
      "passed": true,
      "tee_attestation_type": "HARDWARE_ROOTED_SGX_V2",
      "cross_modal_sync": "VERIFIED"
    }
  },
  "lineage_graph": {
    "merkle_dag_root": "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi",
    "parent_certificates": [
      "thc:sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a"
    ],
    "rollup_batch_id": "zkrollup:epoch-89421"
  },
  "zkp_proof": {
    "circuit_id": "satori-zkp-groth16-v1",
    "proof_blob": "0x1a9f8c...e402b1",
    "public_inputs": [
      "0x9f86d081...",
      "0x00000001"
    ]
  },
  "issuer_signature": {
    "node_id": "did:th:verifier:ch-zurich-04",
    "algorithm": "Ed25519",
    "signature": "sig:7c9e6679742540de9448e0e6f1a1a2b3..."
  }
}
```

### 2.1 Field Definitions

| Field Path | Type | Description |
| :--- | :--- | :--- |
| `assurance_tier` | `Enum` | Verification level: `TIER_1_ANCHOR`, `TIER_2_VERIFIED`, or `TIER_3_ENTRY`. |
| `payload_binding.content_hash` | `String` | Cryptographic digest of the underlying V-Fuel dataset or ZKP commitment. |
| `payload_binding.privacy_mode` | `Enum` | `PUBLIC_CLEAR` (open dataset) or `ZKP_SHIELDED` (confidential R&D/telemetry). |
| `tfa_attestation.composite_trust_score` | `Float` | Output stated to be normalized to $[0.0, 1.0]$ from the multiplicative TFA gate; the normalization function (in particular for the unbounded $\Delta I(PT)$ factor) is not yet defined in the public specification, so scores are not yet reproducible or comparable across tiers [Not implemented] (`../ISSUES.en.md` Issue #03). |
| `tfa_attestation.ao_physical_alibi` | `Object` | Hardware TEE binding status confirming power, thermal, and RF cross-correlation. |
| `lineage_graph.parent_certificates` | `Array` | Upstream `certificate_id` references forming the recursive Merkle-DAG. |
| `lineage_graph.rollup_batch_id` | `String` | Temporal chaffing batch identifier intended to reduce metadata timing correlation [Hypothesis] (`../ISSUES.en.md` Issue #04). |
| `zkp_proof` | `Object` | Zero-Knowledge Proof intended to attest TFA passage without revealing raw payload bytes; circuit and binding are unresolved [Hypothesis] [Not implemented] (`../ISSUES.en.md` Issue #04). |

*(Note: Raw sensor waveforms, exact filter thresholds, and canary-trap flags are stripped prior to certificate serialization and remain isolated within `[Foundry Core / Proprietary Calibration]`.)*

### 2.2 Calibration Binding Envelope (`calibration_binding`, schema v1.1) [Defined format] [Not implemented issuance/registry]

Filter thresholds, factor functions, weights, and canary injection rates remain non-public in `[Foundry Core / Proprietary Calibration]` by design, so the public specification alone cannot reproduce a score. What schema **v1.1** (`../schemas/certificate/v1.1.json`) adds is verifiability of *which* parameter set produced the judgment: every v1.1 certificate MUST carry a `calibration_binding` envelope — `parameter_set_id`, `parameter_commitment`, `circuit_id`, `circuit_hash`, `verification_key_hash`, `proof_system`, `schema_version`, `issuer_key_id`, `valid_from` / `valid_until`, optional `supersedes`, and `revocation_ref`. This follows the canonical boundary policy in the profile repository (Public / Foundry Core Boundary & Calibration Binding Policy).

- **Public-input binding.** Where `zkp_proof` is present, `parameter_commitment`, `circuit_hash`, and `verification_key_hash` MUST appear in `zkp_proof.public_inputs` (in that order, after the payload commitment), and `calibration_binding.circuit_id` MUST match `zkp_proof.circuit_id`. Thresholds here are witnesses injected by commitment update, not circuit constants, so the circuit MUST constrain the threshold witness to be an opening of `parameter_commitment`; without that constraint a prover could prove against arbitrary thresholds under a genuine-looking envelope. This constraint is specified here and not yet implemented in any published circuit [Not implemented] (`../ISSUES.en.md` Issue #04).
- **Salt rule.** `parameter_commitment` MUST be salted (salt non-public, disclosed only under vetted audit) or a Merkle root over individually salted leaves. A plain hash of low-entropy thresholds would be dictionary-attackable and would defeat the secrecy purpose.
- **Registry check.** `parameter_set_id` and `revocation_ref` are meaningful only against the append-only parameter registry (set ID → commitment / circuit hash / verification-key hash / validity window / approval signature). The registry itself is [Not implemented]; until it exists, a verifier can check internal consistency of the envelope but not that the set was ever approved or unrevoked.
- **Grading.** A v1.1 certificate's calibration identity, consistency, validity window, and attribution are [Bound but non-public]; the adequacy of the hidden thresholds and factor functions remains [Unverified] pending vetted audit and empirical validation. Legacy **v1.0** certificates carry no envelope: their calibration identity is [Unverified], and verifiers MUST NOT present them as bound.
- **Layer 0 binding.** The optional `layer0_receipt_binding` (`receipt_id`, `receipt_hash`, optional `o_phys_commitment`, `device_class`, `assurance_level`) names the exact physical-oracle-spec attestation receipt asserted to ground this certificate. It closes the reference gap between layers; it does not by itself prove the telemetry accompanied this payload's generation process [Hypothesis] [Not implemented].


## 3. Validation API Specification (REST / gRPC)

Downstream systems query the stateless **Validation API** to verify certificate authenticity, inspect lineage purity, and filter out unverified synthetic data in real time.

### 3.1 Verify Certificate Endpoint

Specifies an endpoint intended to validate the cryptographic signature, ZKP circuit proof, and revocation/slashing status of a certificate [Defined interface] [Not implemented]. As specified, the response is an operator assertion (`valid`, `status`, score); independent client-side verification depends on the certificate and proof being returned and checkable, which this endpoint does not yet specify.

* **Endpoint:** `POST /v1/certificates/verify`
* **Content-Type:** `application/json`

#### Request Payload
```json
{
  "certificate_id": "thc:sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "expected_content_hash": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "min_assurance_tier": "TIER_2_VERIFIED",
  "min_trust_score": 0.85
}
```

#### Response Payload (`200 OK`)
```json
{
  "valid": true,
  "status": "ACTIVE_VERIFIED",
  "assurance_tier": "TIER_1_ANCHOR",
  "composite_trust_score": 0.942,
  "lineage_contamination_risk": 0.0,
  "verifier_standing": "GOOD_STANDING",
  "verified_at": "2026-11-21T11:31:05Z"
}
```

### 3.2 Lineage Purity Audit Endpoint

Specifies traversal of the upstream Merkle-DAG intended to detect whether any ancestor node has been retroactively downgraded (e.g., due to verifier slashing or post-hoc anomaly detection) [Defined interface] [Not implemented]. The definition of `synthetic_contamination_ratio` (numerator/denominator, weighting, handling of undeclared parents) is not yet specified, and traversal is truncated at `max_depth`, so a ratio of `0.0` means only "none detected within the scanned depth and declared ancestry", not established purity [Hypothesis] [Not implemented].

* **Endpoint:** `GET /v1/lineage/{certificate_id}/purity`
* **Query Parameters:** `max_depth` (integer, default `10`)

#### Response Payload (`200 OK`)
```json
{
  "root_certificate_id": "thc:sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "ancestors_scanned": 14,
  "synthetic_contamination_ratio": 0.0,
  "lowest_ancestor_tier": "TIER_2_VERIFIED",
  "slashed_ancestors_detected": false
}
```

## 4. Edge Ingestion & Assurance-Level Upgrade Flow

1. **Rapid Onboarding (`Assurance Level C`):** External R&D tools, IDE plugins, or edge gateways submit hashed process receipts via `POST /v1/ingest/entry` to establish immediate priority timestamps.
2. **Asynchronous Distillation (`Assurance Level B` / `Assurance Level A`):** When physical TEE telemetry and iterative causal logs are attached, the payload would be routed through the TFA pipeline and upgraded to a `Assurance Level A` or `Assurance Level B` certificate, with the design goal of not breaking its original `Merkle-DAG` identity [Hypothesis] [Not implemented] (`../ISSUES.en.md` Issue #06). Physical (Assurance Level A) evidence about the generation process cannot be created retroactively; an upgrade can at most attest evidence that existed at generation time and became verifiable later, and the state transition (certificate ID, issuance time, signatures, parent references) is not yet defined.