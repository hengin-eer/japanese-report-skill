> [!NOTE]
> このリポジトリは **[hengin-eer/skills](https://github.com/hengin-eer/skills)**（`skills/japanese-report-writing/`）へ統合・移行しました。今後の更新は統合先で行います。

# Codex Japanese Report Skill

日本語の実験レポート・学術レポート作成を支援する Codex Skill です。

大学の実験レポート作成で実際に使った工程をもとに、課題資料、スライド、データ、既存原稿を読み込み、論理構成、分析手法、図表、文体、最終提出前チェックまで一貫して扱えるように整理しています。

## Features

- 日本語レポートの構成作成
- 実験・データ分析レポートの章立て支援
- 課題資料や授業スライドとの分析手法の照合
- 前処理、相関分析、回帰分析、残差確認などの説明整理
- 論理の飛躍、因果表現、助詞抜け、過剰な括弧や強調のレビュー
- Typst による日本語レポートテンプレート

## Skill

スキル本体は [`japanese-report-writing/`](./japanese-report-writing/) にあります。

```text
japanese-report-writing/
  SKILL.md
  agents/openai.yaml
  references/report-checklist.md
  assets/japanese-report-template.typ
  assets/report-starter.typ
```

## Install

このリポジトリを取得したあと、スキルディレクトリを Codex のスキルディレクトリへコピーします。

```bash
mkdir -p ~/.codex/skills
cp -R japanese-report-writing ~/.codex/skills/
```

その後、新しい Codex セッションで次のように呼び出します。

```text
$japanese-report-writing レポートをレビューして
```

## Typst Template

`japanese-report-writing/assets/report-starter.typ` は、そのまま書き始められる Typst の雛形です。

```bash
typst compile japanese-report-writing/assets/report-starter.typ report.pdf
```

テンプレートは `@preview/js:0.1.3` を使用します。初回コンパイル時には Typst がパッケージを取得できる環境が必要です。

## Intended Use

このスキルは、次のような場面で使うことを想定しています。

- 大学の実験レポートを作成する
- データ分析レポートの論理構成を確認する
- 授業スライドの範囲から分析手法が飛躍していないか確認する
- 日本語のレポート文体を整える
- PDF 提出前にテンプレートメモや提出先情報が本文に残っていないか確認する

## Notes

このリポジトリには、特定の授業レポートの個人情報や実験データは含めていません。
