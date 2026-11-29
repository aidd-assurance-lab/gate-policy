# gate-policy

[aidd](https://github.com/chun-mura/aidd) の保証の参照構成 (`docs/assurance/release-gate.md`・`docs/assurance/evidence.md`) を、実際の GitHub で実測するためのリポジトリ。

- 置いているのは架空のデータだけ (架空の経費精算 API の受け入れ基準と実装)。実在の組織・人物・資格情報は含まない
- このリポジトリは保護された policy リポジトリ: 検証の workflow (`verification-gate.yml`)、判定スクリプト (`gate/`)、配布側の判定 (`evidence/`)、署名の再利用 workflow (`provenance.yml`) を置く。対象は [gate-target](https://github.com/aidd-assurance-lab/gate-target)
- 実測が終わったらアーカイブする。結果は aidd の issue #230 と上の2つの文書に書く
