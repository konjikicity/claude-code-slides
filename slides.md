---
theme: default
title: Claude Code 導入のすすめ
info: ターミナルで動く AI コーディングエージェントを、チームでちゃんと使いこなすための設定ガイド
aspectRatio: 16/9
canvasWidth: 1280
colorSchema: light
fonts:
  sans: Zen Kaku Gothic New
  mono: JetBrains Mono
  weights: '400,500,700,900'
---

<div>
  <div class="title-emoji">✳️💻</div>
  <div class="eyebrow">FOR OUR TEAM</div>
  <h1 class="hero">Claude Code<br>導入のすすめ</h1>
  <p class="hero-lead">ターミナルで動く AI コーディングエージェント導入 🚀</p>
  <div class="hero-pill">社内共有 / セットアップ</div>
</div>

<style scoped>
.slidev-layout { background: linear-gradient(135deg, #fbeadd 0%, #f6d6c2 60%, #f2c9b1 100%); }
</style>

---
title: Agenda
---

<div class="hd">
  <div class="tagrow"><span class="sectag">📋 AGENDA</span></div>
</div>

<div class="agenda">
  <div class="agitem"><span class="an">1</span>Claude Code とは？ 🤖</div>
  <div class="agitem"><span class="an">7</span>コマンド ⌨️</div>
  <div class="agitem"><span class="an">2</span>plan（プラン）💳</div>
  <div class="agitem"><span class="an">8</span>CLAUDE.md 📝</div>
  <div class="agitem"><span class="an">3</span>インストール 📦</div>
  <div class="agitem"><span class="an">9</span>settings.json ⚙️</div>
  <div class="agitem"><span class="an">4</span>用語ミニ辞典 📖</div>
  <div class="agitem"><span class="an">10</span>その他機能 🧩</div>
  <div class="agitem"><span class="an">5</span>モデル 🧠</div>
  <div class="agitem"><span class="an">11</span>アンチパターン ⚠️</div>
  <div class="agitem"><span class="an">6</span>mode（モード）🎛️</div>
  <div class="agitem"><span class="an">12</span>自分の設定 🗂️</div>
</div>

<Foot r="Agenda" />

---
title: Claude Code とは？
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">1</span><span class="sectag">Claude Code とは？ 🤖</span></div>
  <h1>ターミナルで使用できる自律型 AI エージェント</h1>
  <p class="lead">Anthropic 公式の CLI ツール。コードを<strong>読む・書く・実行</strong>してくれる</p>
  <div class="chips">
    <a class="chip k" href="https://docs.claude.com/claude-code" target="_blank" rel="noopener">
      <span class="ic">📚</span>公式ドキュメント <span class="n">docs.claude.com/claude-code</span>
    </a>
  </div>
</div>

<div class="two wide-r">
  <ul class="check">
    <li>ファイル検索・編集・テスト実行までまとめて任せられる</li>
    <li>ターミナル / IDE(VS Code・JetBrains ・Cursor) / デスクトップ / Web で動く</li>
    <li>設定次第で「どこまで自動でやるか」を細かく制御できる</li>
  </ul>
  <div class="diagram">
    <div class="dtitle">動きのイメージ</div>
    <div class="dflow">
      <span class="dbox you">🧑‍💻 あなた</span>
      <span class="darrow">⇄</span>
      <span class="dbox claude">✳️ Claude</span>
    </div>
    <div class="darrow" style="margin:0.2rem 0">⇅</div>
    <div class="dtools">
      <span class="dtool">📖 Read</span>
      <span class="dtool">✏️ Edit</span>
      <span class="dtool">🖥️ Bash</span>
      <span class="dtool">🌐 Web</span>
    </div>
    <div class="dtools"><span class="dtool">🔌 MCP</span></div>
  </div>
</div>

<Foot r="01 / What is it" />

---
title: plan（利用プラン）
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">2</span><span class="sectag">plan（利用プラン）💳</span></div>
  <h1>契約体系</h1>
  <p class="lead">Claude Code は <strong>Claude のサブスク</strong>か <strong>API 従量課金</strong>で利用可能。用途に合わせて選ぶ。</p>
</div>

<div class="cards c4">
  <div class="card" style="border-color:#e8b4a0">
    <div class="ct">🙋 Pro</div>
    <div class="cb">個人利用の入門プラン。まず試すならここから。軽めの利用に。</div>
  </div>
  <div class="card" style="border-color:#e0a93b">
    <div class="ct">🚀 Max</div>
    <div class="cb">利用枠が大きい上位プラン。Claude Code を日常的にがっつり使う人向け。</div>
  </div>
  <div class="card" style="border-color:#3a9e8f">
    <div class="ct">👥 Team / Enterprise</div>
    <div class="cb">組織向け。メンバー管理や一括契約。チーム導入ならこの系統。</div>
  </div>
  <div class="card" style="border-color:#6e9bc5">
    <div class="ct">🔑 API 従量</div>
    <div class="cb">API キーで使った分だけ課金。使用量が読みにくい時や検証に。</div>
  </div>
</div>

<div class="note">💡 <strong>ポイント：</strong>サブスク（Pro / Max）は定額で使い放題感覚、API は従量。チーム利用なら Team / Enterprise を軸に検討。最新の料金・上限は公式ページで要確認。</div>

<Foot r="02 / Plan" />

---
title: インストール
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">3</span><span class="sectag">インストール 📦</span></div>
  <h1>何通りかある</h1>
  <p class="lead">インストーラで入れて <code>claude</code> を実行するだけ。<strong>初回はブラウザ認証</strong>で完了。</p>
</div>

<div class="two">
  <div>
    <ul class="check">
      <li>ネイティブインストーラ / Homebrew で手軽（macOS / Linux / Windows）</li>
      <li>Node.js 18+ があれば <code>npm</code> でもOK</li>
      <li>プロジェクトへ移動して <code>claude</code> で起動</li>
      <li>初回は <code>/login</code> でブラウザ認証（Pro / Max / API）</li>
    </ul>
    <div class="pillrow">
      <span class="pill">🧩 VS Code 拡張</span>
      <span class="pill">🧩 JetBrains 拡張</span>
    </div>
    <div class="note" style="margin-top:1.2rem">💳 <strong>事前に：</strong>利用には <strong>Pro / Max 契約</strong>か <strong>API 課金</strong>が必要。初回ログインで紐づくので、先にプランを決めておくとスムーズ。</div>
  </div>
  <div>

```bash
# macOS / Linux（推奨）
curl -fsSL https://claude.com/install.sh | bash

# Homebrew (macOS)
brew install --cask claude-code

# Windows (PowerShell)
irm https://claude.com/install.ps1 | iex

# npm（Node.js 18+）
npm install -g @anthropic-ai/claude-code

# 起動 → 初回ログイン
cd your-project
claude
```

  </div>
</div>

<Foot r="03 / Install" />

---
title: 用語ミニ辞典
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">4</span><span class="sectag">用語ミニ辞典 📖</span></div>
  <h1>覚えておきたい用語</h1>
  <p class="lead">Claude Code を使う上で頻出のキーワード。<strong>コンテキスト</strong>と<strong>トークン</strong>を押さえれば十分。</p>
</div>

<div class="cards" style="grid-template-columns:repeat(2,1fr)">
  <div class="card">
    <div class="ct">🔤 トークン</div>
    <div class="cb">文章を細かく区切った<strong>処理の単位</strong>。料金や上限の数え方の基準になる。日本語は 1 文字あたり 1〜2 トークンが目安。</div>
  </div>
  <div class="card">
    <div class="ct">🧠 コンテキスト</div>
    <div class="cb">モデルが今読んでいる<strong>情報のまとまり</strong>。会話履歴・読み込んだファイル・指示のすべてを含む。</div>
  </div>
  <div class="card">
    <div class="ct">🪟 コンテキストウィンドウ</div>
    <div class="cb">一度に載せられる<strong>上限サイズ</strong>（トークン数）。超えると古い内容から押し出される。</div>
  </div>
  <div class="card">
    <div class="ct">🗜️ 自動要約（/compact）</div>
    <div class="cb">履歴が増えたら<strong>圧縮して要約</strong>。文脈を保ちつつ上限内に収める仕組み。</div>
  </div>
</div>

<Foot r="04 / 用語" />

---
title: モデル
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">5</span><span class="sectag">モデル 🧠</span></div>
  <h1>用途に合わせてモデルを選べる</h1>
  <p class="lead">賢さ・速さ・コストのバランスが違う。<strong><code>/model</code></strong> で切り替え。</p>
</div>

<div class="cards c4">
  <div class="card" style="border-color:#8b7fc7">
    <div class="ct">🧠 Opus <span class="ver">v4.8</span></div>
    <div class="cb">最上位で<strong>いちばん賢い</strong>。難しい設計・大規模リファクタ・長時間の自律作業に。重い分コストは高め。</div>
  </div>
  <div class="card" style="border-color:#3a9e8f">
    <div class="ct">⚖️ Sonnet <span class="ver">v5</span></div>
    <div class="cb"><strong>賢さと速さのバランス型</strong>。日常のコーディングはこれで十分。迷ったらここから。</div>
  </div>
  <div class="card" style="border-color:#e0a93b">
    <div class="ct">⚡ Haiku <span class="ver">v4.5</span></div>
    <div class="cb"><strong>最速・低コスト</strong>。軽いタスクや素早い応答向き。大量に回したい処理に。</div>
  </div>
  <div class="card" style="border-color:#c77f9e">
    <div class="ct">📖 Fable <span class="ver">v5</span></div>
    <div class="cb"><strong>創作・文章表現に特化</strong>。物語やクリエイティブなライティング向き。コーディングよりナラティブ用途に。</div>
  </div>
</div>

<div class="note">💡 <strong>使い分け：</strong>基本は <strong>Sonnet</strong>、難所だけ <strong>Opus</strong>、軽作業は <strong>Haiku</strong>。<code>/model</code> で固定でき、<code>settings.json</code> の <code>model</code> でも指定可能。ただ並列で作業しない場合は<strong>Opus</strong>で固定が無難。<br>🧭 <strong>OpusPlan（<code>/model opusplan</code>）：</strong>Plan モードは <strong>Opus</strong> で計画、実装フェーズは <strong>Sonnet</strong> に自動で切り替わる<strong>ハイブリッド</strong>。賢さと速さ・コストのいいとこ取り。</div>

<Foot r="05 / Model" />

---
title: mode（権限モード）
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">6</span><span class="sectag">mode（権限モード）🎛️</span></div>
  <h1>「どこまで自動でやらせるか」を決めれる</h1>
  <p class="lead"><strong>Shift + Tab</strong> でモードを切替可能。作業によって使い分けれる</p>
</div>

<div class="cards c4">
  <div class="card" style="border-color:#6e9bc5">
    <div class="ct">🧭 Plan</div>
    <div class="cb">読み取りだけで<strong>計画</strong>を立てる。書き込みゼロなので安全。方針を固めたい時に。</div>
  </div>
  <div class="card" style="border-color:#3a9e8f">
    <div class="ct">✅ 通常（都度承認）</div>
    <div class="cb">編集やコマンドを<strong>1件ずつ確認</strong>。標準はこれ。安心して任せられる。</div>
  </div>
  <div class="card" style="border-color:#e0a93b">
    <div class="ct">📝 Accept Edits</div>
    <div class="cb">ファイル編集を<strong>自動承認</strong>。手が早くなる。信頼できる作業向け。</div>
  </div>
  <div class="card" style="border-color:#d96a4a">
    <div class="ct">⚡ Bypass</div>
    <div class="cb">確認を<strong>ほぼスキップ</strong>して全自動。速いが要注意。使いどころを選ぶ。</div>
  </div>
</div>

<div class="pillrow" style="justify-content:center;margin-top:1.4rem;font-weight:900;font-size:1.15rem;color:#4a443f">
  🧭 Plan&nbsp;&nbsp;→&nbsp;&nbsp;✅ 通常&nbsp;&nbsp;→&nbsp;&nbsp;📝 Accept Edits&nbsp;&nbsp;→&nbsp;&nbsp;⚡ Bypass
  <span class="pill">Shift+Tab で切り替えれる</span>
</div>

<Foot r="06 / Mode" />

---
title: コマンド
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">7</span><span class="sectag">よく使うコマンド ⌨️</span></div>
  <h1>「/」で呼び出す便利コマンド</h1>
  <p class="lead">入力欄で <code>/</code> を打つと一覧が出る。<strong>よく使うものだけ</strong>覚えておけばOK。</p>
</div>

<div class="cards c4">
  <div class="card" style="border-color:#6e9bc5">
    <div class="ct">🧹 コンテキスト</div>
    <div class="cb">
      <div class="cmdrow"><span class="cmd">/clear</span> 履歴をリセット</div>
      <div class="cmdrow"><span class="cmd">/compact</span> 会話を要約して圧縮</div>
      <div class="cmdrow"><span class="cmd">/resume</span> 過去セッションを再開</div>
    </div>
  </div>
  <div class="card" style="border-color:#3a9e8f">
    <div class="ct">🚀 セットアップ</div>
    <div class="cb">
      <div class="cmdrow"><span class="cmd">/init</span> CLAUDE.md を生成</div>
      <div class="cmdrow"><span class="cmd">/config</span> 設定を開く</div>
      <div class="cmdrow"><span class="cmd">/model</span> モデルを切り替え</div>
    </div>
  </div>
  <div class="card" style="border-color:#e0a93b">
    <div class="ct">📊 状態確認</div>
    <div class="cb">
      <div class="cmdrow"><span class="cmd">/cost</span> 使用量・コスト</div>
      <div class="cmdrow"><span class="cmd">/status</span> 現在の状態</div>
      <div class="cmdrow"><span class="cmd">/help</span> コマンド一覧</div>
    </div>
  </div>
  <div class="card" style="border-color:#8b7fc7">
    <div class="ct">🧩 拡張</div>
    <div class="cb">
      <div class="cmdrow"><span class="cmd">/agents</span> サブエージェント</div>
      <div class="cmdrow"><span class="cmd">/mcp</span> MCP サーバー管理</div>
      <div class="cmdrow"><span class="cmd">/review</span> PR レビュー</div>
    </div>
  </div>
</div>

<div class="note">✍️ <strong>自作コマンド：</strong><code>.claude/commands/</code> に <code>名前.md</code> を置くと <code>/名前</code> で実行できる。<code>$ARGUMENTS</code> で引数も渡せる。チームで共有すれば定型作業をワンコマンド化。</div>

<Foot r="07 / Commands" />

---
title: CLAUDE.md
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">8</span><span class="sectag">CLAUDE.md 📝</span></div>
  <h1>Claude に読ませる“社内ルール＆メモ”</h1>
  <p class="lead">毎回自動で読み込まれる指示書。<strong>やってほしいこと・禁止事項・書き方の癖</strong>をここに書く。<code>/init</code> で雛形生成。</p>
</div>

<div class="two">
  <div>
    <div class="subhead">📍 読み込まれる階層（上ほど広く効く）</div>
    <div class="hier">
      <div class="hband" style="border-color:#3a9e8f;background:#e7f4f1">
        <div class="ht">ユーザー全体</div>
        <div class="hp"><code>~/.claude/CLAUDE.md</code> … 全プロジェクト共通</div>
      </div>
      <div class="hband" style="border-color:#d97a4a;background:#fbe9dd">
        <div class="ht">プロジェクト</div>
        <div class="hp"><code>./CLAUDE.md</code> … チームで共有（git管理）</div>
      </div>
      <div class="hband" style="border-color:#8b7fc7;background:#ece9f7">
        <div class="ht">個人ローカル</div>
        <div class="hp"><code>CLAUDE.local.md</code> … 自分だけの上書き</div>
      </div>
    </div>
  </div>
  <div>
    <div class="subhead">✍️ 書き方の例</div>

```markdown
# CLAUDE.md
## Conversation
- 常に日本語で会話する
- 結論ファースト、前置き禁止

## Code Style
- コメントは書かない
- 新規ファイルは末尾に改行

# 会話中に「#」で追記もできる
```

  </div>
</div>

<Foot r="08 / CLAUDE.md" />

---
title: settings.json
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">9</span><span class="sectag">settings.json ⚙️</span></div>
  <h1>挙動をコントロールする設定ファイル</h1>
  <p class="lead">権限・フック・モデル・表示などをまとめて定義。<strong>user / project / local</strong> の3スコープで上書きできる。</p>
</div>

<div class="two">
  <div>
    <ul class="check">
      <li><strong>permissions</strong>：allow / deny / ask で操作を三段管理</li>
      <li><strong>hooks</strong>：特定タイミングでコマンド自動実行</li>
      <li><strong>env</strong>：環境変数（自動コンパクト率など）</li>
      <li><strong>model</strong>：使うモデルを固定</li>
      <li><strong>statusLine</strong>：下部の情報表示をカスタム</li>
    </ul>
  </div>
  <div>

```jsonc
"permissions": {
  "allow": ["Read", "Edit", "Bash(*)"],
  "deny": ["Bash(git push --force *)"],
  "ask": ["Bash(rm *)"]
},
"hooks": { /* 停止時に音を鳴らす等 */ },
"model": "opus",
"statusLine": { "type": "command" }
```

```bash
# 置き場所（3スコープ）
~/.claude/settings.json       # 個人・全プロジェクト共通
your-project/
└─ .claude/
   ├─ settings.json           # 共有（git 管理・チーム全員）
   └─ settings.local.json     # 自分だけ（git 管理外）
```

  </div>
</div>

<Foot r="09 / settings.json" />

---
title: その他機能
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">10</span><span class="sectag">その他機能 🧩</span></div>
  <h1>拡張できる機能もある</h1>
  <p class="lead">標準機能に加えて、大きくこの3つ</p>
</div>

<div class="cards c3">
  <div class="card" style="border-color:#8b7fc7">
    <div class="ct">🛠️ Skills</div>
    <div class="cb">特定タスクの<strong>手順書パッケージ</strong>。「レビューはこう進める」等を仕込むと、その場面で自動的に呼ばれる。</div>
  </div>
  <div class="card" style="border-color:#6e9bc5">
    <div class="ct">🔌 MCP</div>
    <div class="cb"><strong>外部ツール連携</strong>の共通規格。GitHub・Figma・Sentry・Google 系などに接続し、Claude から直接操作。</div>
  </div>
  <div class="card" style="border-color:#3a9e8f">
    <div class="ct">📦 Plugins</div>
    <div class="cb">コマンド・エージェント・MCP・フックを<strong>まとめて配布</strong>。マーケットプレイスから入れて共有できる。</div>
  </div>
</div>

<Foot r="10 / More" />

---
title: アンチパターン
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">11</span><span class="sectag">アンチパターン ⚠️</span></div>
  <h1>やりがちな NG と回避策</h1>
  <p class="lead">twitterでよく見るデータが消えたみたいな人はこれやってない</p>
</div>

<div class="cards c2">
  <div class="card" style="border-color:#d96a4a">
    <div class="ct">🚫 禁止設定を書かずに使う</div>
    <div class="cb">
      <div class="ng">❌ deny 未設定のまま運用し、force push や rm を素通し。</div>
      <div class="fix">→ permissions で危険操作を deny / ask にガード。</div>
    </div>
  </div>
  <div class="card" style="border-color:#d96a4a">
    <div class="ct">🌊 1回のコンテキストで大量に聞く</div>
    <div class="cb">
      <div class="ng">❌ 話題を詰め込みすぎて精度低下・コンテキスト肥大。</div>
      <div class="fix">→ タスクを分割。/clear・/compact でこまめに整理。</div>
    </div>
  </div>
  <div class="card" style="border-color:#d96a4a">
    <div class="ct">⚡ Bypass モードを常用</div>
    <div class="cb">
      <div class="ng">❌ 確認を常にスキップし、危険操作まで自動実行。</div>
      <div class="fix">→ 基本は都度承認。信頼できる作業だけ緩める。</div>
    </div>
  </div>
  <div class="card" style="border-color:#d96a4a">
    <div class="ct">🙈 生成物を確認せずマージ</div>
    <div class="cb">
      <div class="ng">❌ 差分を見ずに丸呑み。バグや意図しない変更が混入。</div>
      <div class="fix">→ Plan で方針確認 → 差分レビューしてから採用。</div>
    </div>
  </div>
</div>

<Foot r="11 / Anti-patterns" />

---
title: 自分の設定
---

<div class="hd">
  <div class="tagrow"><span class="numbadge">12</span><span class="sectag">自分の設定 🗂️</span></div>
  <h1>dotfiles で公開</h1>
  <p class="lead"><code>~/.claude</code> の設定を <strong>.dotfiles</strong> リポジトリに集約して git 管理してます</p>
</div>

<div class="two">
  <div>
    <div class="subhead">ポイント</div>
    <ul class="check">
      <li>権限を allow/deny/ask で三段管理（force push・rm をガード）</li>
      <li>Stop / 権限要求フックで<strong>効果音</strong>を鳴らす 🔔</li>
      <li>コンテキスト70%で<strong>早め自動コンパクト</strong></li>
      <li>コスト・残量を出す <strong>statusLine</strong></li>
    </ul>
  </div>
  <div>

```bash
# 構成
.dotfiles/
├─ install.sh
└─ claude/  settings.json / CLAUDE.md
           commands / statusline
```

  <div class="githubbox">
    <div class="gt">🔗 GitHub</div>
    <a class="gl" href="https://github.com/konjikicity/dotfiles" target="_blank" rel="noopener">https://github.com/konjikicity/dotfiles</a>
  </div>
  </div>
</div>

<Foot r="12 / My setup" />

---
title: まとめ
---

<div class="hd">
  <div class="tagrow"><span class="sectag">🏁 まとめ</span></div>
  <h1>とりあえずここから 🙌</h1>
</div>

<div class="wcards">
  <div class="wcard">
    <div class="wn">①</div>
    <div class="wt">入れて試す</div>
    <div class="wb">Claude Code をインストールして、Plan モードで安全に触ってみる。</div>
  </div>
  <div class="wcard">
    <div class="wn">②</div>
    <div class="wt">CLAUDE.md を書く</div>
    <div class="wb">チームのルールと作法を <code>./CLAUDE.md</code> に記載</div>
  </div>
  <div class="wcard">
    <div class="wn">③</div>
    <div class="wt">settings.json を整える</div>
    <div class="wb">権限とフックを設定。危険操作をガードして安心運用。</div>
  </div>
</div>

<div class="refbox">
  <div class="rl">📚 <strong>参考：</strong>公式ドキュメント <a href="https://docs.claude.com/claude-code" target="_blank" rel="noopener"><code>docs.claude.com/claude-code</code></a> ／ 私の設定 <a href="https://github.com/konjikicity/dotfiles" target="_blank" rel="noopener"><code>https://github.com/konjikicity/dotfiles</code></a></div>
</div>

<Foot r="Thank you!" />

<style scoped>
.slidev-layout { background: linear-gradient(135deg, #fbeadd 0%, #f7dcca 100%); }
</style>
