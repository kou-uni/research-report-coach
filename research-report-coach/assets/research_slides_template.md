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

# 【○○】は本当に【○○】なのか、<br>を確かめた

<span class="accent">【研究・実験の通称（あれば）】</span>

<span class="muted">氏名【○○ ○○】｜千葉工業大学【学部・学年】</span>

<!--
【話す（10秒）】
問いの一文と名前だけ。テーマの背景説明はしない。
※見出しはテーマ名（体言止め）ではなく「問い」の文にする。
-->

---

<div class="head"><div class="num">2</div><span class="tag">問い</span><span class="time">40秒</span></div>

# 【○○を見ていて、「あれ、おかしくない？」と思った】

<div class="cols">
<div class="card">
<h3>【いつ・どこで・何をしていたか】</h3>

- 【観察した具体的な事実（授業・演習・趣味・バイト等の場面で）】
- 【定説・教科書では△△とされている】
- 【でも自分の目の前では□□だった】
</div>
<div class="card coral statcard">
<h3>ズレの証拠</h3>
<div class="big">【観察の<br>スクショ・写真】</div>
<div class="src">実物が1枚あると「自分の目で見た」が伝わる</div>
</div>
</div>

<!--
【話す（40秒）】
一般論や先行研究から始めない。自分の観察から始める。
「〜に興味があったので」は禁止。「〜を見て、おかしいと思った」で語る。
【AI壁打ち】この違和感、専門家なら常識で説明がついてしまう部分がないか指摘して。
-->

---

<div class="head"><div class="num">3</div><span class="tag">意義</span><span class="time">25秒</span></div>

# 【△△は□□の条件では、まだ確かめられていない】

<div class="cols">
<div class="card statcard">
<div class="big">【主張値①】</div>
<div class="label">定説・先行の主張</div>
<div class="src">出典:【文献・記事名】</div>
</div>
<div class="arrow">?</div>
<div class="card coral statcard">
<div class="big">未検証</div>
<div class="label">【自分が対象とする条件・範囲】では</div>
<div class="src">【結果が割れている／条件が違う】</div>
</div>
</div>

<p class="foot">確かめる価値: 【これが分かると、誰の・何の判断が変わるか（1文）】</p>

<!--
【話す（25秒）】
「誰も研究していないから」ではなく「この条件では分かっていないから」で語る。
数字はここで2個まで（先行の主張値など）。
-->

---

<div class="head"><div class="num">4</div><span class="tag">方法</span><span class="time">45秒</span></div>

# 【仮説: ○○ならば、○○は○○になるはず】

| 変える | 固定する | 比べる相手 | 測るもの |
|:---:|:---:|:---:|:---:|
| 【独立変数】 | 【統制条件】 | 【ベースライン】 | 【指標と測り方】 |

<p class="foot">試行数: 各条件 n=【○】。【ランダム化・順序入替など、偏りを避けた工夫を1つ】</p>

<!--
【話す（45秒）】
ベースライン（比較対象）を必ず言う。「やってみた」と「実験」の違いは比較の有無。
【AI壁打ち】この設計で結果が出ても、仮説以外の説明がつく交絡要因を挙げて。
-->

---

<div class="head"><div class="num">5</div><span class="tag">結果</span><span class="time">45秒</span></div>

# 【○○の条件で、○○が【○】%／【○】倍になった】

<div class="cols">
<div class="card" style="flex:1.6; text-align:center;">

![w:520](figures/main_result.png)
</div>
<div class="card coral statcard">
<div class="big">【主要数値】</div>
<div class="label">n=【○】、【±ばらつき／範囲】</div>
<div class="src">言えること:<br>【1文だけ】</div>
</div>
</div>

<!--
【話す（45秒）】
グラフは1枚。数値には必ずnと誤差・ばらつきを添える。1回きりの測定を言い切らない。
言えることを1文で言い、言えないことはS8に回す。
【AI壁打ち】このグラフから言えること・言えないことを分けて。
-->

---

<div class="head"><div class="num">6</div><span class="tag">考察</span><span class="time">30秒</span></div>

# 【予想と違い、○○では○○が起きた】

<div class="cols">
<div class="card">
<h3>外れた予想</h3>

【事前の予想】<br>↓<br>実際は<span class="accent">【観察された結果】</span>
</div>
<div class="card" style="flex:1.8;">
<h3>原因の切り分け（やった順）</h3>

1. 【疑った原因A】→【確かめ方】→ <span class="accent">シロ/クロ</span>
2. 【疑った原因B】→【確かめ方】→ <span class="accent">シロ/クロ</span>
3. 【現時点で最有力の説明】<span class="muted">（まだ仮説）</span>
</div>
</div>

<!--
【話す（30秒）】
このスライドが差別化の核。失敗を隠さず、切り分けの手順そのもので能力を証明する。
「たぶん〜だと思います」で終わらせず、何を確かめて何が残っているかまで言う。
【AI壁打ち】この原因切り分け、まだ潰せていない対立仮説を挙げて。
-->

---

<div class="head"><div class="num">7</div><span class="tag">プロセス</span><span class="time">35秒</span></div>

# 【○週間で実験を【○○】回まわした】

<div class="cols">
<div class="card">
<h3>エージェントに任せた</h3>

【実験ランナー／ログ収集／集計・作図】
</div>
<div class="card coral">
<h3>自分で判断した</h3>

【仮説の立て直し／条件の選定／結果の解釈】
</div>
</div>

| 期間 | 総試行数 | 再現パッケージ |
|:---:|:---:|:---:|
| 【○週間】 | 【○回】 | 【github.com/○○（コード＋データ＋ログ）】 |

<!--
【話す（35秒）】
「この回数を人力では回せなかった」を具体で言う。
再現パッケージ（他人が同じ実験を再現できる状態）を1画面見せる——研究版の「動くもの」。
「AIに回させることと、何を確かめるか決めることは別の仕事」の趣旨を必ず入れる。
-->

---

<div class="head"><div class="num">8</div><span class="tag">限界</span><span class="time">20秒</span></div>

# 【この結果は、○○までしか言えない】

<div class="cols">
<div class="card">
<h3>言えないこと</h3>

【範囲外の条件・一般化できない部分】
</div>
<div class="card">
<h3>結論が覆る条件</h3>

【もし○○なら、この結果は成り立たない】
</div>
<div class="card coral">
<h3>一番安く確かめる方法</h3>

【追加実験の1文】
</div>
</div>

<!--
【話す（20秒）】
反証条件を自分から言う。質疑で突かれる前に先回りするのがこの1枚の役割。
【AI壁打ち】この結論を最も安く覆せる実験は何か。
-->

---

<!-- _class: dark -->

# この実験から、問いが【○】つ生まれた

<div class="roadmap">
<div class="card"><div class="step"><div class="n">1</div><h3>次の8週間</h3></div>【最優先で確かめる問いと方法】</div>
<div class="card"><div class="step"><div class="n">2</div><h3>その次</h3></div>【範囲を広げる／条件を変える方向】</div>
<div class="card"><div class="step"><div class="n">3</div><h3>その先</h3></div>新しい「おかしくない？」を見つけて、また確かめる</div>
</div>

<span class="muted">連絡先: 【メール / GitHub（再現パッケージ） / ポートフォリオURL】</span>

<!--
【話す（30秒）】
成果の自慢で終わらせず、「答えより問いが増えた」ことを前向きに宣言して締める。
お願い・依頼はしない。連絡先が画面に出ていれば十分。「ありがとうございました」。
-->
