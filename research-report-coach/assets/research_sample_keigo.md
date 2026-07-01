---
marp: true
theme: default
paginate: false
size: 16:9
style: |
  section {
    font-family: "Yu Gothic", "Hiragino Sans", "Noto Sans CJK JP", sans-serif;
    font-size: 24px; line-height: 1.55;
    background: #FFFFFF; color: #1E2430;
    padding: 48px 60px;
    display: flex; flex-direction: column; justify-content: flex-start;
  }
  section.dark { background: #2F3C7E; color: #FFFFFF; justify-content: center; text-align: center; }
  section.dark h1 { color: #FFFFFF; font-size: 1.7em; }
  h1 { font-size: 1.35em; line-height: 1.35; color: #1E2430; margin: 0.45em 0 0.7em 0; }
  strong { color: #1E2430; }
  section.dark strong { color: #F9E795; }

  /* ヘッダー行: 番号サークル + VDSタグ + 時間ピル */
  .head { display: flex; align-items: center; gap: 12px; }
  .num { width: 44px; height: 44px; border-radius: 50%; background: #F96167; color: #fff;
         display: flex; align-items: center; justify-content: center;
         font-weight: 800; font-size: 0.9em; flex: none; }
  .tag { background: #2F3C7E; color: #fff; padding: 5px 22px; border-radius: 999px;
         font-size: 0.6em; font-weight: 700; }
  .time { background: #F9E795; color: #1E2430; padding: 5px 18px; border-radius: 999px;
          font-size: 0.6em; font-weight: 700; }

  /* カードレイアウト */
  .cols { display: flex; gap: 22px; align-items: stretch; }
  .card { background: #F4F5FA; border-radius: 16px; padding: 22px 26px; flex: 1;
          font-size: 0.85em; box-shadow: 0 2px 8px rgba(0,0,0,.07); }
  .card.coral { background: #FEF0F0; }
  .card.navy  { background: #232C5C; color: #fff; }
  .card h3 { margin: 0 0 10px 0; font-size: 0.8em; color: #2F3C7E; }
  .card.coral h3 { color: #F96167; }
  .card.navy h3 { color: #F9E795; }
  .arrow { align-self: center; color: #F96167; font-size: 1.6em; font-weight: 800; flex: none; }

  /* 統計カード */
  .statcard { text-align: center; }
  .statcard .big { font-size: 2.1em; font-weight: 800; color: #2F3C7E; line-height: 1.2; }
  .statcard.coral .big { color: #F96167; }
  .statcard .label { font-weight: 700; font-size: 0.8em; margin-top: 6px; }
  .statcard .src { color: #6B7280; font-size: 0.62em; margin-top: 8px; }

  .accent { color: #F96167; font-weight: 700; }
  .muted { color: #6B7280; font-size: 0.72em; }
  section.dark .muted { color: #C9D2F0; }
  .hook { color: #F96167; font-size: 1.25em; font-weight: 800; }
  .foot { margin-top: auto; color: #6B7280; font-size: 0.66em; font-style: italic; }

  /* 表（実験設計・プロセス用） */
  table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 0.82em;
          border-radius: 12px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,.07); }
  th { background: #2F3C7E; color: #fff; padding: 10px 14px; font-size: 0.85em; }
  td { background: #F4F5FA; padding: 14px; text-align: center; border: none; }

  /* ダーク面のロードマップ */
  .roadmap { display: flex; gap: 20px; text-align: left; margin-top: 30px; }
  .roadmap .card { background: #232C5C; color: #fff; font-size: 0.72em; }
  .roadmap .step { display: flex; align-items: center; gap: 10px; margin-bottom: 12px; }
  .roadmap .n { width: 34px; height: 34px; border-radius: 50%; background: #F96167;
                display: flex; align-items: center; justify-content: center; font-weight: 800; flex: none; }
  .roadmap h3 { color: #F9E795; margin: 0; font-size: 1em; }
---

<!-- _class: dark -->

# 「AIには失礼に聞く方が正確」は、<br>日本語でも本当なのか、を確かめた

<span class="accent">敬語レベル×LLM正答率 検証実験</span>

<span class="muted">森 千尋｜千葉工業大学 情報変革科学部 2年</span>

<!--
【話す（10秒）】
「『AIには失礼に聞く方が正確』——英語圏で話題になったこの主張が、日本語でも本当なのかを確かめました。森です。」
-->

---

<div class="head"><div class="num">2</div><span class="tag">問い</span><span class="time">40秒</span></div>

# 友人のタメ口プロンプトの方が、正答した

<div class="cols">
<div class="card" style="flex:1.8;">
<h3>2026年4月、課題演習の教室で</h3>

- 私は課題でChatGPTに敬語で質問していた。隣の友人はタメ口だった
- 同じ統計の問題を2人で投げたら、友人の方だけ正答した——偶然？
- ネット記事では「失礼な方が精度が上がる」という海外研究が話題になっていた
- でも私の実感では、日本語の敬語は「ノイズ」ではなく普通の文体のはず
</div>
<div class="card coral statcard">
<h3>ズレの証拠</h3>
<div class="big">同じ質問<br>違う正誤</div>
<div class="src">2人のスクショを並べて提示（当日の実物）</div>
</div>
</div>

<!--
【話す（40秒）】
「4月の課題演習で、私は敬語、隣の友人はタメ口でChatGPTに質問していました。同じ統計の問題を投げたら、友人の方だけ正答した。偶然かもしれない。でも『失礼な方が精度が上がる』という海外研究が話題になっていた一方で、私の実感では日本語の敬語はノイズではなく普通の文体のはずで——この2つが噛み合わないのが気持ち悪かった。」
※感情の起伏はこのスライドだけ。
-->

---

<div class="head"><div class="num">3</div><span class="tag">意義</span><span class="time">25秒</span></div>

# 先行研究は割れていて、日本語×現行モデルは未検証

<div class="cols">
<div class="card statcard">
<div class="big">84.8% <span style="font-size:0.6em;">vs</span> 80.8%</div>
<div class="label">失礼な方が高精度（英語・ChatGPT-4o）</div>
<div class="src">Dobariya & Kumar 2025 "Mind Your Tone"（Penn State, arXiv:2510.04950）</div>
</div>
<div class="arrow">⇄</div>
<div class="card coral statcard">
<div class="big">逆の報告</div>
<div class="label">失礼なプロンプトは性能を落とす。最適な丁寧さは言語で異なる</div>
<div class="src">Yin et al. 2024 "Should We Respect LLMs?"（SICon 2024）</div>
</div>
</div>

<p class="foot">確かめる価値: 日本語ユーザーが日常のプロンプトで敬語を「削るべきか」の判断が変わる。</p>

<!--
【話す（25秒）】
「先行研究は割れています。Penn Stateの2025年の研究は英語で『失礼な方が4ポイント高精度』。一方2024年の早稲田の研究は『失礼は性能を落とし、最適な丁寧さは言語で異なる』。そしてPenn Stateの実験は英語のみ。日本語×現行モデルは未検証です。」
-->

---

<div class="head"><div class="num">4</div><span class="tag">方法</span><span class="time">45秒</span></div>

# 仮説: 日本語では、ぞんざいな言い方の優位は再現しない

| 変える | 固定する | 比べる相手 | 測るもの |
|:---:|:---:|:---:|:---:|
| 敬語レベル5段階<br>（過剰敬語/丁寧語/普通体/ぞんざい/侮辱） | 質問50問（数学・論理・読解）<br>モデル・temperature=0 | 普通体<br>（ベースライン） | 正答率 |

<p class="foot">試行数: 各条件 50問 × 5回 = n=250。実行順はランダム化し、日付をまたいで3ラウンド反復。</p>

<!--
【話す（45秒）】
「仮説は『日本語ではぞんざいな言い方の優位は再現しない』。敬語レベルを5段階に書き分けた同一の50問を、条件ごとに5回ずつ、順序をランダム化して投げます。ベースラインは普通体。測るのは正答率だけです。」
【想定質問】5段階の書き分けの妥当性→2名の友人に段階判定してもらい一致した文のみ採用（Appendix）。
-->

---

<div class="head"><div class="num">5</div><span class="tag">結果</span><span class="time">45秒</span></div>

# 日本語では「失礼優位」は再現せず、侮辱だけが下がった

<div class="cols">
<div class="card" style="flex:1.6; text-align:center;">

![w:480](figures/main_result.png)
</div>
<div class="card coral statcard">
<div class="big">差なし</div>
<div class="label">丁寧語 73.0%±1.9 ／ 普通体 72.4%±2.1 ／ ぞんざい 71.6%±2.8（各n=250）</div>
<div class="src">言えること: 侮辱条件のみ 68.2%±3.0 と低下。それ以外の4段階に有意な差は見えない</div>
</div>
</div>

<!--
【話す（45秒）】
「結果です。丁寧語73.0、普通体72.4、ぞんざい71.6——誤差の範囲で、英語で報告された失礼優位は日本語では再現しませんでした。ただし一番下の侮辱条件だけは68.2%と明確に下がった。言えることは1つ、『日本語・現行モデルでは丁寧さの影響は英語の報告より小さく、侮辱のみ劣化する』です。」
-->

---

<div class="head"><div class="num">6</div><span class="tag">考察</span><span class="time">30秒</span></div>

# 予想と違い、侮辱条件の劣化は「拒否」だけでは説明できなかった

<div class="cols">
<div class="card">
<h3>外れた予想</h3>

侮辱の劣化は「回答拒否が混ざるせい」だと予想<br>↓<br>実際は<span class="accent">拒否7件を除外しても 68.9% のまま低い</span>
</div>
<div class="card" style="flex:1.8;">
<h3>原因の切り分け（やった順）</h3>

1. 翻訳調の不自然な文のせい？ → ネイティブ表現で全問作り直し → <span class="accent">シロ</span>
2. 問題が易しすぎて差が出ない？ → 難問20問に絞り再実行 → <span class="accent">シロ</span>
3. 拒否応答の混入？ → ログ精査、7件除外後も劣化残存 → <span class="accent">クロ（主因ではない）</span>
4. 最有力: 侮辱語が推論トークンの文脈を汚染する <span class="muted">（まだ仮説）</span>
</div>
</div>

<!--
【話す（30秒）】
「予想が外れた点があります。侮辱条件の劣化は『拒否回答が混ざるせい』だと思っていました。ログを精査して拒否7件を除外しても68.9%——劣化は残った。翻訳調のせいか、問題が易しすぎるのか、順に潰しましたがどちらもシロ。現時点の最有力は『侮辱語が推論の文脈を汚染する』ですが、これはまだ仮説です。」
-->

---

<div class="head"><div class="num">7</div><span class="tag">プロセス</span><span class="time">35秒</span></div>

# 3週間で 3,750 試行をまわした

<div class="cols">
<div class="card" style="flex:1.6;">
<h3>エージェント構成（設計は自分・実行はAI）</h3>

プロンプト生成 → 実行ランナー（API・順序ランダム化）→ 自動採点 → 集計・作図

<span class="muted">採点の正しさは毎ラウンド30件を人手照合（誤採点率0.7%）。敬語5段階の文面設計と拒否ログの解釈は自分。</span>
</div>
<div class="card coral statcard">
<div class="big">3週間</div><div class="label">期間</div>
<div class="big" style="font-size:1.5em;">3,750回</div><div class="label">総試行数（5条件×50問×5回×3ラウンド）</div>
<div class="src">再現パッケージ: github.com/chihiro-mori/keigo-llm（コード＋全ログ＋採点スクリプト）</div>
</div>
</div>

<!--
【話す（35秒）】
「3週間で3,750試行。この回数は手作業では回せません。プロンプト生成から採点・作図までをエージェントに任せ、私は敬語5段階の文面設計と、拒否ログの解釈をやりました。AIに回させることと、何を確かめるか決めることは別の仕事です。コードと全ログはGitHubで公開していて、誰でも同じ実験を再現できます。」
-->

---

<div class="head"><div class="num">8</div><span class="tag">限界</span><span class="time">20秒</span></div>

# この結果は、選択式タスク×1モデルまでしか言えない

<div class="cols">
<div class="card">
<h3>言えないこと</h3>

生成タスク（要約・作文）や他モデルでの傾向。敬語の「質」の違い（尊敬語/謙譲語の別）
</div>
<div class="card">
<h3>結論が覆る条件</h3>

生成タスクでは丁寧さが応答の長さ・網羅性に効き、逆転する可能性
</div>
<div class="card coral">
<h3>一番安く確かめる方法</h3>

同一50問を別モデル1つで再実行——1晩・API費用数百円
</div>
</div>

<!--
【話す（20秒）】
「限界です。言えるのは選択式タスク×1モデルまで。生成タスクでは丁寧さが応答の質に効いて逆転するかもしれない。それを一番安く確かめる方法は、同じ50問を別モデルで1晩回すこと——次にやります。」
-->

---

<!-- _class: dark -->

# この実験から、問いが3つ生まれた

<div class="roadmap">
<div class="card"><div class="step"><div class="n">1</div><h3>次の8週間</h3></div>生成タスク（要約）で追試。応答の長さ・網羅性を指標に加えて敬語効果を再測定</div>
<div class="card"><div class="step"><div class="n">2</div><h3>その次</h3></div>モデル横断比較と、尊敬語/謙譲語を分けた敬語の「質」の実験へ</div>
<div class="card"><div class="step"><div class="n">3</div><h3>その先</h3></div>新しい「おかしくない？」を見つけて、また確かめる</div>
</div>

<span class="muted">連絡先: mori.chihiro@example.ac.jp ／ github.com/chihiro-mori/keigo-llm</span>

<!--
【話す（30秒）】
「答えが1つ出て、問いが3つ増えました。次の8週間で生成タスクの追試、その次はモデル横断と敬語の質の実験。そしてその先も、新しい『おかしくない？』を見つけて、また確かめます。ありがとうございました。」
-->
