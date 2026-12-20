# 標準JSONスキーマおよび Validation API 仕様書


> **用語対応:** スキーマ/API識別子 `assurance_tier`、`min_assurance_tier`、`lowest_ancestor_tier` および列挙値 `TIER_1_ANCHOR` / `TIER_2_VERIFIED` / `TIER_3_ENTRY` は互換性のため維持し、それぞれ Assurance Level A / B / C（Aが最強、Cが最弱。全体の有効等級は最も弱いリンクに引き下げられる）を指す。公開層は Public / Foundry Core と呼び、「Tier」は経済的アクセス／ライセンス階層の専用語とする。

**ドキュメントID:** `TH-SPEC-02` | **レイヤー:** Public（公開プロトコル仕様）

## 1. 概要と相互運用性の原則

高い保証水準が求められるデータに対するドメイン横断の「栄養成分表示ラベル」として機能するため、**Trust-Hash Protocol** はシリアライズ形式である **Trust-Hash Certificate（`THC-v1`）** [定義済み（形式）] と、ステートレスな **Validation API（検証API）** [定義済み（インターフェース）] を定義する。決定論的な正規シリアライズと protobuf / JSON-LD バインディングは未確定である [未実装]（`../ISSUES.ja.md` Issue #07）。

本スキーマは、AI事前学習パイプライン、R&D失敗データリポジトリ、エッジテレメトリゲートウェイ、および保険数理リスクエンジンを含む、多様な下流消費者による低遅延な摂取（インジェスチョン）を前提に設計されている。

### 既存の来歴証明規格との互換性

Trust-Hashは、既存のコンテナレベル署名規格（**C2PA**、**W3C DID**、**X.509 PKI** など）を置き換えるものではない。代わりに、`THC-v1` は直交する「ペイロード精製プロセス証明レイヤー」として機能し、C2PAのカスタムアサーションや W3C Verifiable Credentials の内部への埋め込みを意図する [仮説] [未実装]（`../ISSUES.ja.md` Issue #07）。

## 2. 標準JSONスキーマ（`Trust-Hash Certificate v1.0`）

設計上、三重浄化監査（TFA）を通過したデータセットまたはテレメトリストリームには、暗号学的に署名された `THC-v1` マニフェストが発行されることになる [定義済み（形式）] [未実装（発行）]。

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

### 2.1 フィールド定義

| フィールドパス | 型 | 説明 |
| :--- | :--- | :--- |
| `assurance_tier` | `Enum` | 検証保証レベル：`TIER_1_ANCHOR`、`TIER_2_VERIFIED`、または `TIER_3_ENTRY`。 |
| `payload_binding.content_hash` | `String` | 対象となる V-Fuel データセットの暗号学的ダイジェスト、または ZKP コミットメント値。 |
| `payload_binding.privacy_mode` | `Enum` | `PUBLIC_CLEAR`（公開データセット）または `ZKP_SHIELDED`（機密 R&D・テレメトリ）。 |
| `tfa_attestation.composite_trust_score` | `Float` | 乗算型の TFA ゲートから $[0.0, 1.0]$ に正規化されるとされる信頼スコア。ただし正規化関数（特に上限のない $\Delta I(PT)$ 因子について）は公開仕様で未定義のため、スコアは現時点で再現できず、ティア間の比較もできない [未実装]（`../ISSUES.ja.md` Issue #03）。 |
| `tfa_attestation.ao_physical_alibi` | `Object` | 消費電力、熱拡散遅延、および環境 RF の交差相関を確認するハードウェア TEE バインディング状態。 |
| `lineage_graph.parent_certificates` | `Array` | 再帰的 Merkle-DAG を構成する上流の親 `certificate_id` 参照配列。 |
| `lineage_graph.rollup_batch_id` | `String` | メタデータのタイミング相関の低減を意図した時間遅延ミキシング（Temporal Chaffing）バッチ識別子 [仮説]（`../ISSUES.ja.md` Issue #04）。 |
| `zkp_proof` | `Object` | 生のペイロードバイト列を開示せずに TFA 通過をアテストすることを意図したゼロ知識証明オブジェクト。回路と束縛は未解決である [仮説] [未実装]（`../ISSUES.ja.md` Issue #04）。 |

*（※注記：生のセンサー波形データ、正確なフィルター閾値、およびカナリアトラップ判定フラグは証明書のシリアライズ前に除去され、`[Foundry Core / Proprietary Calibration]` 内に隔離保持される。）*

### 2.2 束縛エンベロープ（`calibration_binding`、スキーマ v1.1）[定義済み（形式）] [未実装（発行・レジストリ）]

フィルター閾値・因子関数・重み・canary注入率は設計として `[Foundry Core / Proprietary Calibration]` 側に非公開で置かれるため、公開仕様だけではスコアを再現できない。スキーマ **v1.1**（`../schemas/certificate/v1.1.json`）が追加するのは「どのパラメータ集合で判定したか」の検証可能性である。v1.1証明書はすべて `calibration_binding` エンベロープ（`parameter_set_id`、`parameter_commitment`、`circuit_id`、`circuit_hash`、`verification_key_hash`、`proof_system`、`schema_version`、`issuer_key_id`、`valid_from` / `valid_until`、任意の `supersedes`、`revocation_ref`）を必須で伴う。これはプロフィールリポジトリの正準境界ポリシー（Public / Foundry Core Boundary & Calibration Binding Policy）に従う。

- **public inputへの束縛。** `zkp_proof` がある場合、`parameter_commitment` / `circuit_hash` / `verification_key_hash` はこの順で（ペイロードコミットメントの後に）`zkp_proof.public_inputs` に含まれなければならず、`calibration_binding.circuit_id` は `zkp_proof.circuit_id` と一致しなければならない。ここでの閾値は回路定数ではなくコミットメント更新で注入されるwitnessであるため、回路は「閾値witnessが `parameter_commitment` の開示であること」を制約しなければならない。この制約がなければ、証明者は本物らしく見えるエンベロープの下で任意の閾値に対して証明できてしまう。本制約はここで仕様として定義するが、公開済み回路には未実装である [未実装]（`../ISSUES.ja.md` Issue #04）。
- **ソルト規則。** `parameter_commitment` はソルト付き（ソルトは非公開、開示は審査制監査時のみ）か、葉ごとにソルトしたMerkle rootでなければならない。低エントロピーな閾値の素のハッシュは辞書攻撃で逆算され、秘匿目的と衝突する。
- **レジストリ照合。** `parameter_set_id` と `revocation_ref` は、追記のみのパラメータ・レジストリ（集合ID → コミットメント／回路ハッシュ／検証鍵ハッシュ／有効期間／承認署名）に対してのみ意味を持つ。レジストリ自体は [未実装] であり、それが存在するまで検証者が確認できるのはエンベロープの内部整合性までで、その集合が承認されていたこと・失効していないことは確認できない。
- **格付け。** v1.1証明書の校正の同一性・一貫性・有効期間・帰属は [Bound but non-public] であり、秘匿された閾値・因子関数の妥当性は審査制監査と実証を待つ [Unverified] のままである。旧 **v1.0** 証明書はエンベロープを持たず、その校正の同一性は [Unverified] であり、検証者は束縛済みであるかのように提示してはならない。
- **Layer 0束縛。** 任意の `layer0_receipt_binding`（`receipt_id`、`receipt_hash`、任意の `o_phys_commitment`、`device_class`、`assurance_level`）は、本証明書の接地根拠と主張される physical-oracle-spec のattestationレシートを特定する。層間の参照の欠落はこれで閉じるが、テレメトリが当該ペイロードの生成プロセスに伴っていたこと自体の証明にはならない [仮説] [未実装]。


## 3. Validation API 仕様（REST / gRPC）

下流のシステムは、ステートレスな **Validation API** へ照会することで、証明書の真正性検証、情報家系図（リネージ）の純度監査、および未検証の合成データの除外を行うことが想定されている [定義済み（インターフェース）] [未実装]。

### 3.1 証明書検証エンドポイント（Verify Certificate）

証明書の暗号学的署名、ZKP 回路証明、および失効・スラッシング状態を検証することを意図したエンドポイントを定義する [定義済み（インターフェース）] [未実装]。現行の定義ではレスポンスは運営者の判定（`valid`、`status`、スコア）であり、クライアント側の独立検証は、証明書と証明が返却され検証可能であることに依存するが、その点は本エンドポイントで未定義である。

* **エンドポイント:** `POST /v1/certificates/verify`
* **Content-Type:** `application/json`

#### リクエストペイロード

```json
{
  "certificate_id": "thc:sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "expected_content_hash": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "min_assurance_tier": "TIER_2_VERIFIED",
  "min_trust_score": 0.85
}
```

#### レスポンスペイロード（`200 OK`）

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

### 3.2 家系図純度監査エンドポイント（Lineage Purity Audit）

上流の Merkle-DAG の遡及走査を定義し、検証ノードのスラッシングや事後的な異常検知によって遡及格下げされた祖先ノードの検出を意図する [定義済み（インターフェース）] [未実装]。`synthetic_contamination_ratio` の定義（分子・分母、重み付け、未申告の親の扱い）は未だ定められておらず、走査は `max_depth` で打ち切られるため、比率 `0.0` は「走査深度と申告された血統の範囲では検出されなかった」ことを意味するにとどまり、確立した純度ではない [仮説] [未実装]。

* **エンドポイント:** `GET /v1/lineage/{certificate_id}/purity`
* **クエリパラメータ:** `max_depth`（整数、デフォルト値 `10`）

#### レスポンスペイロード（`200 OK`）

```json
{
  "root_certificate_id": "thc:sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "ancestors_scanned": 14,
  "synthetic_contamination_ratio": 0.0,
  "lowest_ancestor_tier": "TIER_2_VERIFIED",
  "slashed_ancestors_detected": false
}
```

## 4. エッジ摂取およびティア昇格フロー

1. **迅速な初期オンボーディング（`Assurance Level C`）：** 外部の R&D ツール、IDE プラグイン、またはエッジゲートウェイは、`POST /v1/ingest/entry` を介してハッシュ化されたプロセス領収書を送信し、即座に先願タイムスタンプを確立する。
2. **非同期蒸留とアップグレード（`Assurance Level B` / `Assurance Level A`）：** 物理 TEE テレメトリや反復的な因果ログが後から付与された際、ペイロードは TFA パイプラインへとルーティングされ、元の `Merkle-DAG` の系譜同一性を維持することを設計目標として `Assurance Level A` または `Assurance Level B` 証明書へと昇格することになる [仮説] [未実装]（`../ISSUES.ja.md` Issue #06）。生成プロセスに関する物理的（Assurance Level A）証拠は事後に作ることはできない。昇格がアテストできるのは、生成時点で存在し後から検証可能になった証拠までであり、状態遷移（証明書ID、発行時刻、署名、親参照）も未定義である。