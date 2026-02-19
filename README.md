# ローカルLLM セットアップメモ

## 概要

VS Code やブラウザでローカルLLMを使うための環境構築メモ。

> 最終更新: 2026年2月19日

---

## 使用ツール

| ツール | 役割 |
|--------|------|
| [LM Studio](https://lmstudio.ai) | ローカルモデルの管理・サーバー起動 |
| [Continue](https://marketplace.visualstudio.com/items?itemName=Continue.continue) | VS Code 拡張機能（チャット・コード補完） |
| [Page Assist](https://chromewebstore.google.com/detail/page-assist-a-web-ui-for/jfgfiigpkhlkbnfnbobbkinehhfdhndo) | Chrome拡張機能（ブラウザでチャット） |

---

## インストール済みモデル一覧

| モデル | パラメータ | ファイルサイズ | 量子化 | 検閲 | 得意なこと | 向かないこと |
|--------|-----------|-------------|-------|------|-----------|------------|
| **Qwen3-30B-A3B** | 30B (実質3B) | 大 | Q4_K_S | あり | 高度な推論・複雑なコード・長文 | 速度が遅め |
| **Qwen3-14B** | 14B | 中 | Q4_K_S | あり | バランス良好・コード補完・日本語 | 複雑な推論はやや苦手 |
| **Dolphin3.0-Qwen2.5-3b** | 3B | 約1.83GB | Q4_K_S | **なし** | 軽量・制限なし・手軽なチャット | 複雑なタスク全般 |
| **Nomic Embed** | - | 小 | - | - | テキスト埋め込み（RAG用） | チャット不可 |

### 用途別おすすめ

| シーン | おすすめモデル |
|--------|--------------|
| 複雑なコードのレビュー・設計 | Qwen3-30B-A3B |
| 日常のコード補完・チャット | Qwen3-14B |
| 制限なしで気軽に試したい | Dolphin3.0-Qwen2.5-3b |
| RAG・ドキュメント検索 | Nomic Embed |

### Qwen3-30B-A3B について

「30B」だが実際に動くパラメータは「A3B（約3B）」のMoE（Mixture of Experts）モデル。
大きなモデルの知識を持ちながら、軽量に動作するのが特徴。

---

## アンセンサードモデルについて

通常モデルは安全性のためにRLHFで制限がかけられているが、アンセンサードモデルはその制限を外したもの。

**代表的なシリーズ:**

| モデル | 特徴 |
|--------|------|
| `dolphin-*` | Eric Hartford作。制限なしだが推論能力が高い |
| `hermes-*` | Nous Research作。比較的紳士的 |
| `dolphin-qwen2.5` | Qwenベースのアンセンサード版 |

**量子化の種類:**

| 名前 | 品質 | 用途 |
|------|------|------|
| `Q2_K` | 低め | VRAM節約最優先 |
| `Q4_K_M` | バランス最良 | **通常はこれ** |
| `Q5_K_M` | 高め | 品質重視 |
| `Q8_0` | ほぼ元通り | VRAM余裕あるとき |

---

## Continue 設定（`~/.continue/config.yaml`）

```yaml
models:
  - name: Dolphin3.0-Qwen2.5
    provider: lmstudio
    model: cognitivecomputations_dolphin3.0-qwen2.5-3b
    roles:
      - chat
      - edit
      - apply
```

> `model:` の値は LM Studio のサーバー画面に表示されるモデルIDに合わせること。

---

## LM Studio サーバー起動手順

1. LM Studio を開く
2. 左メニューの「Local Server」をクリック
3. 使いたいモデルを選択
4. 「Start Server」を押す
5. `http://localhost:1234` で起動確認

---

## Page Assist 設定

1. Chrome拡張をインストール
2. 設定のAPI URLに `http://localhost:1234/v1` を入力
3. LM Studio でモデルをサーバー起動

**できること:**

- サイドバーチャット（どのページでも）
- 開いているページの要約・質問
- 選択テキストへの質問

---

## VS Code Continue のショートカット

| 操作 | ショートカット |
|------|--------------|
| チャットを開く | `Cmd + L` |
| シェルコマンド生成 | `Cmd + Shift + J` |
