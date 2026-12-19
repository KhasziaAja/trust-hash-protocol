# Recursive Data Lineage & Satori ZKP Specification

**Document ID:** `TH-SPEC-03` | **Layer:** Public ( Protocol Specification)

## 1. Overview & Privacy-Provenance Duality

High-assurance ecosystems face a fundamental tension between **verifiability** and **confidentiality**:
* Downstream consumers (AI training pipelines, actuarial underwriters, and peer reviewers) require cryptographic proof that data passed the Triple-Filter Audit (TFA) and descends from uncontaminated primary sources.
* Upstream producers (R&D laboratories, enterprises, and edge telemetry operators) cannot expose proprietary experimental parameters, raw datasets, or operational trade secrets.

To address this duality, the **Trust-Hash Protocol** proposes combining a **Recursive Merkle-DAG (Directed Acyclic Graph)** for ancestry tracking [Defined parent-binding format] with **Satori ZKP (Zero-Knowledge Proof circuits)** and **Temporal Chaffing** intended to protect payload and metadata privacy [Hypothesis] [Not implemented] [Needs empirical validation] (`../ISSUES.en.md` Issue #04); the duality is not yet shown to be resolved.

## 2. Recursive Data Lineage (Merkle-DAG)

Every verified dataset or telemetry artifact is assigned a node within an append-only, content-addressed **Merkle-DAG**. Unlike linear blockchains that track financial balances, the Trust-Hash lineage graph tracks **causal and thermodynamic derivation**.

```
      [Primary Sensor / Lab Run A]       [Primary Literature / Corpus B]
           (Assurance Level A: Anchor)                    (Assurance Level B: Verified)
                  │                                    │
                  └─────────────────┬──────────────────┘
                                    ▼
                     [Derived R&D Failure Analysis C]
                       • Parent Hashes: [Hash(A), Hash(B)]
                       • TFA Audit Score: 0.942
                       • ZKP Shield: Enabled
                                    │
                                    ▼
                     [Distilled V-Fuel Dataset D]
                       • Transitive Purity: 100% (example value, within declared parents and scanned depth; ratio definition pending)
                       • Lineage Depth: 2
```

### 2.1 Transitive Purity & Retroactive Slashing

1. **Parent Hash Binding:** When a new dataset $D$ is synthesized, distilled, or derived from upstream inputs $\{P_1, P_2, \dots, P_n\}$, its `Trust-Hash Certificate` must cryptographically commit to the `certificate_id`s of all parent inputs.
2. **Contamination Propagation:** If an upstream ancestor node $P_k$ is later invalidated—either due to verifier node slashing (e.g., failing a canary trap) or post-hoc anomaly audit—its degradation is intended to propagate down the DAG by a deterministic rule once invalidation is defined [Defined propagation intent]; invalidation/slashing governance, error remedy, and legal enforceability are not yet defined [Hypothesis] [Not implemented] (`../ISSUES.en.md` Issue #05).
3. **Automated Quarantine:** Downstream validation queries (`GET /v1/lineage/{id}/purity`) flag any descendant whose `synthetic_contamination_ratio` exceeds consumer-defined safety thresholds, with the intention of keeping poisoned data out of AI pre-training runs. Prevention is conditional on the ratio definition (not yet specified), declared-parent completeness, scan depth, and consumers actually checking [Hypothesis] [Not implemented].

## 3. Satori ZKP Circuit Architecture

**Satori ZKP** is intended to enable an organization to attest that a private dataset $X$ satisfies all TFA predicates without revealing $X$ to the verifier network or the public ledger [Hypothesis] [Not implemented] [Needs empirical validation] (`../ISSUES.en.md` Issue #04).

### 3.1 Prover-Verifier Relation

Let $X$ denote the private raw payload (e.g., proprietary chemical synthesis logs or clinical telemetry), $W_{\text{phys}}$ denote the TEE-signed hardware telemetry (power, thermal, and RF traces), and $\pi$ denote the generated zero-knowledge proof.

The circuit $\mathcal{R}_{\text{TFA}}$ enforces the following statement:

$$\exists (X, W_{\text{phys}}) \quad \text{s.t.} \quad \begin{cases} \text{Commit}(X, r) = C_X \\ \text{VerifyTEE}(W_{\text{phys}}, \text{pk}_{\text{hw}}) = 1 \\ \Phi(NNS(X)) \ge \theta_{\text{nns}} \\ \Delta I(PT(X)) \ge \theta_{\text{pt}} \\ \mathcal{C}(W_{\text{phys}}) \ge \theta_{\text{ao}} \end{cases}$$

* **Public Inputs:** Commitment hash $C_X$, hardware root public key $\text{pk}_{\text{hw}}$, assurance level classification, parent Merkle-DAG root, and — required since certificate schema v1.1 — `parameter_commitment`, `circuit_hash`, and `verification_key_hash` from the certificate's `calibration_binding` envelope (see `02_schema_api.en.md` §2.2). The threshold witnesses $\theta_{\text{nns}}, \theta_{\text{pt}}, \theta_{\text{ao}}$ MUST be constrained in-circuit to be an opening of `parameter_commitment` [Defined requirement] [Not implemented].
* **Private Witnesses:** Raw payload $X$, blinding factor $r$, intermediate R&D state transitions, and raw multi-modal sensor waveforms $W_{\text{phys}}$.

*(Note: Dynamic predicate thresholds* $\theta_{\text{nns}}, \theta_{\text{pt}}, \theta_{\text{ao}}$ *are injected via blind commitment updates from `[Foundry Core / Proprietary Calibration]` so circuit verification remains decoupled from static public constants. As written, the statement does not yet bind $W_{\text{phys}}$ to the generation process of $X$ (same execution, time window, and computation), and, in the circuit as currently published, the threshold commitment, circuit identity, and verification-key version are not yet public inputs (the v1.1 binding requirement above is specified but [Not implemented]); a verifier therefore cannot yet tell from the public specification exactly which thresholds were proven, or that the physical telemetry accompanied this payload. Proof of the generation process is not yet established [Hypothesis] [Not implemented].)*

## 4. Metadata Side-Channel Defense: Temporal Chaffing

Even when raw payloads are shielded by Zero-Knowledge Proofs, publishing individual certificate commitments in real time leaks sensitive operational metadata—such as R&D cadence, compute expenditure bursts, and graph topology correlations between organizations.

To reduce side-channel inference, Trust-Hash proposes **Temporal Chaffing & Zero-Knowledge Rollups** [Hypothesis] [Not implemented] [Needs empirical validation] (`../ISSUES.en.md` Issue #04); neutralization is not established:

```
[Org A Proof Request] ──┐
[Org B Proof Request] ──┼──► [Randomized Time-Window Buffer] ──► [ZK-Rollup Aggregator] ──► [Public Merkle-DAG]
[Dummy Chaff Proofs]  ──┘         (Breaks Timestamp Sync)           (Single Batch Root)
```

1. **Time-Window Buffering:** Incoming proof submissions are held within randomized epoch windows rather than committed immediately upon receipt.
2. **Chaff Injection:** The rollup aggregator mixes authentic proof submissions with cryptographically indistinguishable, zero-weight dummy proofs (chaff) to normalize network traffic volume.
3. **Batch State Commitment:** A single recursive ZK-Rollup proof commits the entire mixed batch to the public lineage ledger, with the intention of reducing timestamp correlation between upstream parent references and downstream corporate activity. Exact issuance timestamps, parent references, and verifier node identifiers remain in certificates, so residual correlation is not yet bounded [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #04).

## 5. Attribution & Royalty Routing Compatibility

While Trust-Hash does not mandate a specific native cryptocurrency, the Merkle-DAG structure provides the declared ancestor graph [Defined]. Deterministic attribution weights are not defined in this repository [Not implemented], and royalty distribution proportional to verified primary data contributors—as well as accounting/actuarial recognition—remains a research and legal question [Hypothesis] (`../ISSUES.en.md` Issue #10). External licensing, data-market, and actuarial settlement systems could traverse the DAG if such weights and recognition are established.