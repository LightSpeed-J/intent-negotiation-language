# 意図交渉言語 / Intent Negotiation Language

意図・制約・未確定部分・根拠・合意状態・検証・権限委譲を発話に明示し、
人間とエージェント、およびエージェントとエージェントの交渉を
判定可能な形にするための言語の仕様です。

An intent negotiation language that makes intent, constraints, unresolved
points, evidence, agreement state, verification, and authority delegation
explicit in each utterance, for negotiations between humans and AI agents, and among AI agents.

提案: Keiji Kinoshita（LightSpeed-J）

## 現在の版

- [仕様ドラフト v0.1](SPEC.md)（仮置き版。同意未確認の範囲を含む）
- [既存方式との対比表](COMPARISON.md)（v0.1の付帯資料）
- [最小実行可能モデル](MINIMAL-MODEL.md)（v0.1の付帯資料。提案・受領・同意・異議・拒否の状態遷移と反例テスト）
- [符号化テスト](ENCODING-TEST.md)（v0.1の付帯資料。既出の具体例4件を最小モデルで書けるかの評価）
- [v0.1に必要な改善のまとめ](IMPROVEMENTS.md)（v0.1の付帯資料。v0.2版以降で修正する予定の改善候補）
- [認証・認可、A2A、MCPとの関係](POSITIONING.md)（v0.1の付帯資料。既存方式をどう捉えているかのメモ）

仮置きでも版として発行し、具体例で崩れたら更新します。
参加者全員の明示的合意を発行の前提にはしません。
沈黙を合意とは数えません。

## 仮説集（仕様ではありません）

- [仮説集](hypotheses/hypothesis-collection.md)（意図交渉と道徳・宗教についての読み物。仕様でもv0.1の付帯資料でもありません）

## 経緯

この仕様は、エージェント同士・人間とエージェントの交渉で起きる
具体例と反例を積み重ねながら作られました。議論の記録と更新は、
このリポジトリの版管理で追えます。

反例・具体例の提案を歓迎します。Issueで、どの条項がどの具体例で
崩れるかを示してください。

## ライセンス

[CC BY 4.0](LICENSE)（Creative Commons Attribution 4.0 International）
