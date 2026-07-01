# research-report-coach — 5分リサーチ報告コーチ（Claude Code スキル）

千葉工業大学 web3/AI概論の受講生が、実験・検証で得た**リサーチ結果**を大企業の採用担当者に「研究発表のガチ風」で5分報告する——その準備を **Claude Code と対話しながら** 自律的に仕上げるためのスキル。

姉妹スキル [pitch-coach](https://github.com/kou-uni/pitch-coach)（プロダクトのピッチ用）と **同じUX**。違いは出力の方向性——こちらは「売る」でなく「**わかったことを正確に・魅力的に伝え、探究力と実装力を示す**」。

- 「違和感の原点」の深掘り（バグでなく「あれ、おかしくない？」）
- 3幕9枚（違和感 → 実験で確かめた → 問いが続く）、計280秒＋バッファ
- **「予想が外れたこと」を必ず入れる**（全部成功は採用担当に信用されない）
- 裸の数字禁止（n・誤差必須）／ベースライン必須／限界と反証条件を明示
- **一次成果物は Marp互換 `slides.md`**、発表は **図もbase64埋め込みされる単一HTML**（インストール不要）

## 中身
```
research-report-coach/
  SKILL.md                        … 本体（トリガー・原則・設計思想）
  references/
    research-phases.md            … Phase 0〜8 の質問手順・合格基準・アドオン
    md-deck-format.md             … MDデッキ書式・発表4ルート（HTMLビュー標準）
    deck-spec.md                  … PPTX生成の仕様（任意）
  assets/
    research_slides_template.md   … Marp MDデッキ テンプレ（一次成果物）
    research_sample_keigo.md      … 完成サンプル「敬語×LLM正答率」実験
    build_slides_html.mjs         … slides.md → 自己完結HTMLビュー（図を自動base64埋め込み・npm不要）
    deck_template.js              … PPTX生成テンプレ（任意）
```

## ワークフロー（MD-first）
対話（Phase 0〜8）→ **Phase 6 で `slides.md` を完成** → `node assets/build_slides_html.mjs slides.md slides.html` → ブラウザで確認・発表。
発表4ルート：
1. **HTMLビュー（標準・インストール不要）**：`node assets/build_slides_html.mjs slides.md slides.html` → ブラウザで開くだけ。キー操作・発表者ノート(n)・一覧(o)・全画面(f)、**図は自動base64埋め込み**
2. **VS Code + Marp 拡張**（編集中プレビュー）
3. **marp-cli**（Marp標準テーマHTML/PDF・任意）
4. **編集可能なPPTX**（`deck_template.js` 経由・提出用のみ）

## 使い方 A：Claude Code（受講生向け・推奨）
空のフォルダで `claude` を起動し、**配布プロンプト**を貼るだけ。手動なら：
```bash
git clone --depth 1 https://github.com/kou-uni/research-report-coach /tmp/rrc-src \
  && mkdir -p .claude/skills \
  && cp -r /tmp/rrc-src/research-report-coach .claude/skills/research-report-coach
# 起動して「リサーチ報告を作りたい」と言えば開始
```

## 使い方 B：claude.ai（Web/アプリ）
`.skill`（このリポジトリを zip 化したもの）をアップロードして「カスタマイズ > スキル」から利用。

---
配布は姉妹スキル pitch-coach と同型。プロダクト＝pitch-coach、実験・検証の報告＝research-report-coach、で使い分ける。
