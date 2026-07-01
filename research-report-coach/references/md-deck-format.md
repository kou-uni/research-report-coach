# MDデッキ仕様（Phase 6〜7用）

成果物は **MD（編集用ソース）＋HTML（確認・発表用）のペア**。MDはMarp互換で対話しながら1枚ずつ確定でき、HTMLは付属の生成器 `assets/build_slides_html.mjs` で作る単一ファイルのプレゼン（**インストール不要・Node標準のみ**、ブラウザだけで発表可能）。**図（グラフ）は自動でbase64埋め込みされるので HTML 1ファイルだけで完結**（figures/ の同梱不要）。PPTXは「任意の最終工程」。

## ファイルと書式

`assets/research_slides_template.md` を作業ディレクトリに `slides.md` としてコピーし、【】を対話の確定内容で差し替える。

書式ルール:
- 冒頭のYAMLフロントマター（`marp: true`、`style:` ブロック）は削除・変更しない。配色（NAVY 2F3C7E / CORAL F96167 / GOLD F9E795）はPPTX版と共通のブランド
- スライド区切りは `---`。9枚構成・順序は固定
- S1とS9は `<!-- _class: dark -->` でネイビー背景
- 各スライド末尾の `<!-- 【話す（○秒）】 ... -->` コメントが発表者ノート。Marpのプレゼンターモードで表示され、通常のMDビューでは折りたたまれず原稿として読める。受講生の一人称・対話で使った言葉で書く
- 見出しは結論文（体言止め禁止）。1枚に本文は5行以内を目安。MDで長いものはPPTXでも入らない

## 発表・変換の4ルート（HTMLビュー標準）

1. **HTMLビュー（標準・インストール不要）**: `node assets/build_slides_html.mjs slides.md slides.html` で単一ファイルのプレゼンHTMLを生成。ブラウザで開くだけで発表できる（`← →`/Space/クリックで送り、`n`発表者ノート、`o`一覧、`f`全画面、数字ジャンプ）。**ローカル画像は自動base64埋め込み**なので配布も slides.html 1ファイルで完結。npm/拡張/ネット不要。MD修正のたびに同コマンドで再生成
2. **VS Code Marp拡張プレビュー**: 編集中のリアルタイム確認用。1枚ずつ確定していくPhase 6の途中で使う
3. **marp-cli（任意）**: Marp標準テーマのHTML/PDFが欲しい場合 `npx @marp-team/marp-cli slides.md -o slides.html`（PDFは `--pdf`）。要 npx/ネット
4. **PPTX（提出用・任意）**: 編集可能なPPTXが要る場合は `references/deck-spec.md` を読み `assets/deck_template.js` 経由で作る（marp-cliの `--pptx` は画像貼付で編集不能）。PPTX化を選ぶ主な理由は提出要件とグラフの後編集

> 迷ったら**ルート1**。`build_slides_html.mjs` は `slides.md` を単一ソースに再生成するだけ。MDを直せばHTMLも作り直すだけで二重メンテにならない。

## Phase 6〜7での運用

1. slides.md を1枚ずつ埋め、都度受講生のOKを取る（新情報を勝手に足さない）
2. 全枚確定したら `node assets/build_slides_html.mjs slides.md slides.html` を実行し、**HTMLで通しレビュー**する（図もbase64で埋め込まれる）
3. 直しはMD上で行い、HTMLを再生成する。**PPTXを先に作らない**——修正コストが桁違いに安いのはMD→HTMLのループ
4. 成果物は `slides.md`（ソース）と `slides.html`（発表用）のペア。受講生が「HTMLで発表する」と言えばPPTX化はスキップしてアクションリストへ

## 注意

- Marp未導入の環境でも slides.md は普通のMarkdownとして読める（発表者ノートはコメントなので邪魔しない）。導入は `npm i -g @marp-team/marp-cli` またはVS Code拡張のみ
- 表（テーブル）はMarpでの見た目が崩れやすいので、列は3列まで・セル内は短文に保つ
- メイングラフは `slides.md` と同階層の `figures/main_result.png` に置く（作図スクリプトごと再現パッケージに含める）。**`build_slides_html.mjs` は生成時にローカル画像を自動でbase64埋め込みするので、slides.html 単体で図ごと配布できる**（figures/ 同梱不要）。marp-cli を使う場合のみ figures/ 同梱が必要
- 研究版でPPTX化を選ぶ理由は主に提出要件（学外コンテスト・単位認定でPowerPoint指定）とグラフの後編集。それ以外はHTMLで足りる
