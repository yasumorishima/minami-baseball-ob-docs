# Minami Baseball OB - 横浜市立南高校 野球部OB会 公式サイト

<img src="icon.png" alt="南高校章" width="64">

マスターズ甲子園への挑戦を続ける横浜市立南高校 野球部OB会の公式Webアプリケーション。試合結果・予定管理、1955年からの歴代戦績<!--stat:senseki-->686<!--/stat-->試合のデータベース、会員管理、写真ギャラリーなどを、5段階の権限制御のもとで運用しています。

**https://minami-baseball-ob.vercel.app/** | ソースコード: private | 公開 cron workflow: [minami-public-cron](https://github.com/yasumorishima/minami-public-cron)

<!-- insights-start (auto-updated daily by GitHub Actions) -->

### どこから見に来ているか

| 直接アクセス | 検索 | リンク経由 | SNS | その他 | スマホから |
|---:|---:|---:|---:|---:|---:|
| 73% | 23% | 2% | 1% | 0% | 45% |

<sub>直近30日の割合。参照元は訪問（セッション）ごと、スマホは閲覧ごとに数えています。</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="insights/channels-dark.svg"><img src="insights/channels-light.svg" alt="直近30日の参照元の割合" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="insights/channels-monthly-dark.svg"><img src="insights/channels-monthly-light.svg" alt="月別の参照元の割合" width="100%"></picture>

<sub>最終更新 2027-01-02（JST）・Google Analytics 4 の集計（サイトの [アクセス解析ページ](https://minami-baseball-ob.vercel.app/insights) と同じデータの参照元を 5 つにまとめたもの）を GitHub Actions が毎日取得。2026-07-11 以前は計測の不具合で記録がありません（グラフは 2026-07-12 から）。</sub>

<!-- insights-end -->

---

### PC (Light / Dark)

<p>
  <img src="screenshots/top-pc.png" alt="Top Page" width="48%">
  <img src="screenshots/dark.png" alt="Dark Mode" width="48%">
</p>

### Features

<p>
  <img src="screenshots/results.png" alt="Game Results" width="48%">
  <img src="screenshots/history.png" alt="Historical Records" width="48%">
</p>
<p>
  <img src="screenshots/result-detail.png" alt="Game Detail with Photos" width="48%">
  <img src="screenshots/gallery.png" alt="Photo Gallery" width="48%">
</p>

### Admin / Editor

<p>
  <img src="screenshots/edit.png" alt="Editor Menu" width="48%">
  <img src="screenshots/admin-audit.png" alt="Audit Log" width="48%">
</p>

### Mobile

<p>
  <img src="screenshots/top-mobile.png" alt="Mobile Top" width="30%">
</p>

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | **Next.js <!--stat:next-->16<!--/stat-->** (App Router / React <!--stat:react-->19<!--/stat--> / Server Components) |
| Language | **TypeScript <!--stat:typescript-->5.9<!--/stat-->** (strict mode) |
| Styling | **Tailwind CSS <!--stat:tailwind-->4<!--/stat-->** (PostCSS-first, `@theme` CSS variables) |
| Database | **Supabase** (PostgreSQL + RLS + DB Triggers) |
| Auth | **Supabase Auth** (Google OAuth / SSR cookie pattern)。ログイン失敗時は生の技術エラー（PKCE 等）を表示せずやさしい日本語に変換し、PKCE/verifier 系は1回だけ自動リトライ（ループ防止）で多くは無音でログイン完了。ログイン方法は Google だけで、Supabase 側のメール＋パスワードのログインは無効（2027-01-01） |
| Storage | **Supabase Storage** (photos + videos + member docs + golf score PDFs, client-side resize) |
| Hosting | **Vercel** (git push auto-deploy) |
| CI/CD | **GitHub Actions** (private repo = gitleaks (基本は ubuntu-latest 無料枠で push/PR/手動の全履歴 secret scan、 無料枠枯渇で hosted job が起動不能な時は RPi5 self-hosted runner `rpi5-minami`(arm64) に自動 fallback してスキャンが途切れない)。 2026-05-30 RPi5 self-hosted runner を全廃し check-current-team / purge-deleted-photos は public-cron へ移行 (keep-alive は従来から public-cron); **2026-05-24 に member-request / sync-roles を [minami-public-cron](https://github.com/yasumorishima/minami-public-cron) へ移行** — private repo の GHA quota 枯渇 + RPi5 SSD outage 二重 block 対策、 GitHub App installation token で private repo に push/PR back。 public-cron = 10 workflows on ubuntu-latest (うち **check-current-team は `disabled_manually`**＝有効化すると PR が二重に立つため実質 9 active): warm-weather / keep-alive / daily-message / update-readme-stats / member-request / sync-roles / health-check / health-check-ack / purge-deleted-photos / check-current-team。 daily-message は public-cron `*/30` polling が primary (self-hosted 版は disabled) + **RPi5 cron `*/30 * * * *` redundant path** で並行稼働、 GHA scheduler 極端遅延時の fallback、 API 冪等性で重複生成なし) |
| Analytics | **Google Analytics 4**（オプトアウト方式・既定で計測 ON、同意ポップアップなし、プライバシー / 設定の「計測を止める」トグルで停止可）。**公開ダッシュボード `/insights`**（GA4 Data API・日別 PV / 人気ページ〔試合詳細は実名解決〕/ 参照元 / 端末を inline SVG 表示、ISR 1h、cookieless） |
| Maps | **Google Maps Embed API** (venue maps with navigation links) |
| Weather | **Open-Meteo API** (free, no API key, 30-min ISR cache + 30-min external cron warm to keep all 11 venues fresh for the first morning visitor) |
| Testing | **Playwright** (e2e: skeleton/navigation/weather/screenshot) |
| GitHub integration | **GitHub App `minami-baseball-ob-bot`** (Installation token via `@octokit/auth-app`, PAT-less) |
| External | **Google Apps Script** (Member form dispatch + feedback Gmail notification) |

---

## Architecture

```
                         +-----------------+
                         |  Google Form    |
                         |  (Member)       |
                         +--------+--------+
                                  |
                         Google Apps Script
                                  | HMAC (WEBHOOK_SECRET)
                                  v
                         +-----------------+
                         |  Vercel API     |
                         |  /api/gas-proxy |  (GitHub App minami-baseball-ob-bot)
                         +--------+--------+
                                  | repository_dispatch (target: minami-public-cron)
                                  v
     +----------------------------+----------------------------+
     |          GitHub Actions (minami-public-cron, public)    |
     |  member-request  sync-roles  health-check (hourly)      |
     +---+---------------------+-------------------------------+
         | App token push      | App token + Supabase REST
         | + PR back to        | + GAS approval-notify
         | private repo        |
     +---v---------------------v---+     +-------------------+
     |         GitHub Repo         |     |   Vercel (CDN)    |
     |  config/members.yml (RBAC)  +---->+   Auto Deploy     |
     |                             |push |   Fluid Compute   |
     +-----------------------------+     +--------+----------+
                                                  |
                                         +--------v----------+
                                         |   Next.js App     |
                                         |  38 pages + 13 API|
                                         |  47 components    |
                                         +--------+----------+
                                                  |
                               +------------------+------------------+
                               |                  |                  |
                      +--------v---+    +---------v----+   +---------v---+
                      | Supabase   |    | Supabase     |   | Supabase      |
                      | PostgreSQL |    | Auth (OAuth)  |   | Storage       |
                      | 22 tables  |    | Google SSO   |   | photos/       |
                      | RLS + Trig |    | 5-tier RBAC  |   | members-docs/ |
                      +------------+    +--------------+   | documents/    |
                                                           +---------------+
```

---

## Project Scale

<!-- stats-start (auto-updated by GitHub Actions) -->
| Metric | Count |
|--------|-------|
| TypeScript/TSX files | <!--stat:ts_files-->180<!--/stat--> |
| Lines of code | <!--stat:loc-->~24500<!--/stat--> |
| Page routes | <!--stat:pages-->50<!--/stat--> |
| API routes | <!--stat:apis-->14<!--/stat--> |
| Reusable components | <!--stat:components-->65<!--/stat--> |
| DB tables (+ history) | <!--stat:tables_main-->17<!--/stat--> + <!--stat:tables_hist-->6<!--/stat--> |
| DB migrations | <!--stat:migrations-->55<!--/stat--> |
| GitHub Actions workflows | <!--stat:workflows-->4<!--/stat--> |
| Historical game records | <!--stat:senseki-->686<!--/stat--> (1955-2026) |
<!-- stats-end -->

---

## Key Features

### 5-Tier Role-Based Access Control

Proxy + RLS の2層で認可を実施。全操作を権限に応じて制御。

| Level | Role | Access |
|-------|------|--------|
| 1 | Guest | Public pages |
| 2 | `viewer` | Logged in, awaiting approval |
| 3 | `member` | + Member-only pages (総会・支援・会計・役員資料・ゴルフコンペ) |
| 4 | `editor` | + Content CRUD (9 edit pages + inline editing) |
| 5 | `admin` | + User management, audit logs, trash |

- **Next.js Proxy** (`proxy.ts`): Route-level access control, redirect unauthorized users
- **Supabase RLS**: Row-level policies using `get_user_role()` DB function
- **Component-level**: `useAuth()` hook for conditional UI rendering

### Automated Member Management Pipeline

Google Forms から PR 作成、マージで権限反映まで、**個人情報をGitに一切残さず**に完結する会員管理フロー。

```
Google Form submit
  -> Google Apps Script (HMAC-signed call to Vercel proxy)
    -> Vercel /api/gas-proxy/dispatch (GitHub App minami-baseball-ob-bot via Installation token)
      -> GitHub repository_dispatch
        -> GitHub Actions: auto-create PR (UUID + graduation year only)
        -> Supabase API: store display_name directly (bypass Git)
          -> Admin merges PR
            -> GitHub Actions: sync config/members.yml -> Supabase user_roles
```

- Personal names are stored **only in Supabase** (never in Git history)
- PR titles show graduation year only: `会員申請: 28期 -> member`
- Admin privilege escalation is rejected at workflow level
- Duplicate requests are auto-skipped

### In-App Feedback Form

OBメンバーがGitHub不要でフィードバックを送信できる仕組み。サイト内 `/feedback` ページで完結。

```
/feedback page (category + description + image upload)
  -> Next.js API route
    -> Create GitHub Issue with labels + image attachments
    -> GAS Web App -> Gmail notification to admin
```

- Google login required (Supabase Auth)
- Camera/gallery image upload with client-side compression (up to 3 images)
- Honeypot + IP rate limiting (5 requests/hour) for spam protection

### イニング別スコアボード (Line Score, マスターズ甲子園限定)

マスターズ甲子園 (予選/本選) の試合は、試合結果一覧 (`/results`) と試合詳細 (`/results/[id]`) で野球中継風のラインスコア (各回得点 + R 合計) を表示。

- 先攻チームを上段 / 後攻チームを下段に配置 (`results.inning_scores` JSONB: `{ is_home, us[], them[] }`)
- 後攻のサヨナラ勝ち・最終回を攻撃しなかった場合 (×) は `x` 表記を自動判定
- 編集フォームからもマスターズ試合限定で入力可。現役・練習試合・その他には表示しない
- チーム名と R (合計) 列は横スクロール時も sticky 固定、モバイル幅でも判読可能 (ダークモードはチーム名を accent 色で可読化)

### Weather Forecast Integration

Open-Meteo API（無料）を使った球場別天気予報。予定との連動で試合当日の天気をすぐ確認できる。

- **11 venues** on the weather page (the master `lib/venues.ts` holds 13 with lat/lon coordinates; the other 2 are used only when an event is held there)
- **Schedule integration**: Weather badge on schedule list, full weather section on schedule detail
- **`/weather` page**: All venues at a glance, expandable cards with 3-day forecast + hourly breakdown
- **グラウンドの広さ（推定）**: 天気・試合詳細・試合結果の地図の下に、球場の左翼・中堅・右翼までの距離を、航空写真（国土交通省 Project PLATEAU・国土地理院）に線を引いて見せる。本塁が下・中堅が上になるよう回し、どの球場も同じ縮尺。測った値は「約◯m」、公表値が見つかった球場には出典つきで並べる（推定との差は 3m 以内）。保土ヶ谷公園の軟式野球場は A 面・B 面を別々に出し、外野がつながっていて途中にフェンスが無いので、中堅・左中間・右中間は向こう側のフェンスまで測る。測れない会場は何も出さない。公開ページ `/ballparks`「野球場一覧」で 12 球場を見くらべられる。一覧に無い球場も、測ってあれば予定・試合結果に入れたときに図が出る
- **Color-coded icons**: Weather group-specific colors (sun=amber, cloud=gray, rain=blue, snow=sky, thunder=yellow) with CSS variables for automatic light/dark mode switching
- **Precipitation icons follow mainstream weather app conventions**: hidden when probability < 20% (matches NHK / tenki.jp / iPhone Weather), ☔ at 20% and above, ❄️ for snow (WMO codes 71-77, 85-86), ⚡ for thunder (95-99)
- **雨アイコン 4 段階**: 単一 rain icon を 小雨 (2 短いしずく) / 中雨 (3 標準しずく = 旧と同じ) / 大雨 (4 太く長いしずく) / 暴風雨 (斜めしずく + 風流線) に分割。 mm prop 優先 + WMO code fallback で判定。 daily 閾値 = JMA 注意報 30/警報 80 mm/日 + 5 mm/日 で小→中、 hourly 閾値 = JMA 雨の強さ 目安 1/5/15 mm/時。 「降水 60%」 が同じ確率でも 1mm と 50mm でアイコンが変わる
- **雪は雪だるま・みぞれは雪だるま＋雨粒**（2026-12-20）: 雪の「雲＋短い線」は小さいと雨と見分けにくかったので雪だるまの絵に変更。Open-Meteo には「みぞれ」の天気コードが無いため、同じ 1 時間に雨（`rain`+`showers`）と雪（`snowfall`）が両方 > 0 なら WMO の「雨と雪」68（弱）/69（強）に置き換え、ラベル「みぞれ」。日の表示は混じる時間がある日だけ（朝雨・夜雪は除く）。着氷性の雨（56-57/66-67）も同じ絵。弱いみぞれは雨と同じく降水確率 20% 未満なら傘を出さない
- **Bi-directional weatherCode ↔ probability reconciliation**: Open-Meteo computes `weatherCode` and `precipitation_probability` independently and sometimes returns contradictions (e.g. `code=3 cloudy + prob=98%` or `code=51 drizzle + prob=3%`). `getEffectiveWeatherCode` reconciles both directions so the displayed weather icon and the umbrella indicator always agree — light rain codes at <20% are downgraded to cloudy, clear/cloudy at ≥20%/≥80% are upgraded to light rain/rain **only when actual forecast precipitation is present (precipitationMm ≥ 0.1mm)** — probability alone no longer forces a rain icon, since Open-Meteo often returns clear code + high probability with 0mm (which previously caused phantom rain icons and a high precipitation % on sunny days). The displayed daily precipitation % is likewise computed only from hours with mm ≥ 0.1. Severe codes (heavy rain 65, violent showers 82, freezing rain 56-57/66-67, snow 71-77/85-86, thunder 95+) are always preserved and always show their warning icon regardless of probability, so rare but critical conditions are never hidden
- **Wind speed display** (m/s) on both daily and hourly views, color-coded by strength for baseball relevance: 穏やか (<5 m/s, subdued) / やや強 (5-9 m/s, normal) / 強風 (10+ m/s, red). Uses `wind_speed_unit=ms` on the Open-Meteo API (earlier code displayed km/h values labeled as m/s — fixed)
- **Humidity display**: Open-Meteo の `relative_humidity_2m` を取得し、メインカードで気温/湿度/降水を縦並び表示、時間別セルに `湿XX%`、3日カード（今日/明日/明後日）に max/min を表示。Open-Meteo の daily endpoint に湿度集計はないため、hourly から日毎の最大/最小を算出
- **WBGT (熱中症指数) warning**: 気温と湿度から `0.725*T + 0.0368*RH + 0.00364*T*RH - 4.25` で算出し、日本スポーツ協会の運動指針に沿って 注意(21+)/警戒(25+)/厳重警戒(28+)/危険(31+) を判定。「暑さ指数の目安」パネルで 4 段階の閾値 + 推奨行動（こまめに水分補給を/積極的に休憩・水分補給を/激しい運動は避けてください/運動は原則中止）を /weather と試合詳細天気欄の上部にまとめて 1 つだけ表示し、/weather では sticky-top でスクロール中も視認継続。個別バッジは「⚠ 熱中症 注意（本日 N時ピーク）暑さ指数 22」 形式で**判定は current 値ではなく当日 hourly の WBGT ピーク**を使い、 朝の時点で午後ピーク (例: 14:00 WBGT 21.7) が来る日も確実に警戒として可視化される (試合詳細ページの badge も試合日 hourly ピークで `/weather` と整合)。 時間帯セル / 時間帯推移ストリップにも `WBGT NN` を per-hour 表示 (tier 色付き、 閾値未満は text-dim)。 涼しい日（全球場 1 日中 WBGT < 21）は panel 自体を非表示。 屋外練習・試合の熱中症リスクを当日朝の時点で午後ピークまで含めて判断できる
- **Accurate Japanese WMO labels**: code 2 = 晴れ時々くもり (previously inverted as くもり時々晴れ), code 53 = 霧雨 (previously collided with code 63 rain), code 48 = 凍る霧 (previously mislabeled as 霧氷 which means rime ice on objects)
- **Composite daily label + transition icons**: 3時間刻み(6/9/12/15/18/21時)サンプルから AM(6,9) / PM(12,15,18,21) の多数派を取り、AM≠PM なら「Aのち B」(例: 雨のち晴れ)、AM=PM で降水系が2スロット以上なら「主時々雨」と合成。「のち」表示時は2アイコンを矢印で並べて遷移を視覚化（「雨のち晴れ」→ ☔ → ☀️）。降水/湿度/風速の日別集計も同じ3時間刻みサンプルから算出するので、ラベル・アイコン・数値が完全に整合する。優先度: 雷>雪>雨>曇>晴で同数時に重要側を採用、晴/曇のバリエーションは情報価値が低いため「時々」化しない
- **Enlarged mobile hourly icons** (16 → 40 px) so composite icons like 晴れ時々くもり are actually distinguishable
- **30-min ISR cache** via `next.revalidate` to avoid excessive API calls
- **Home weather ticker (TV 端風)**: ヒーロー直下に横浜スタジアム (OB 会 primary 球場) 専用の 1 行天気バーを常時表示。 dark bg (`bg-hero-bg`) + チームエンジ色 2px トップライン + 左流れマーキー (CSS @keyframes 35s linear infinite、 hover で停止、 `prefers-reduced-motion` で静的表示)、 タップで `/weather` 全球場ページへ遷移。 mobile では指で swipe して手動横スクロール (touchmove 8px 超で animation pause + native scroll、 inner computed transform から scrollLeft 転写で視覚スナップ防止、 touchend 4 秒 idle で animation 頭から再開)。 内容: 天気アイコン / 球場名 / 気温 / 降水% / 当日 WBGT 警戒 chip (出る日のみ、 文字は mobile 14px / sm+ 16px)。 Server Component で `fetchWeather` を `/weather` と Data Cache 共有 (URL 同一 → dedup) + 30 分 ISR、 touch handler のみ Client Component に分離
- **Section rhythm (home + sub-pages)**: `--color-section-white` theme token (`#ffffff` light / `#2a2520` dark) を追加、 home の「新着情報」 section に `bg-section-white` を適用してヒーロー → マーキー (dark) → 活動紹介 (cream-alt) → ... → 新着情報 (white) → 今後の予定 (cream-alt) の cream / yellow / white 3 段リズム。 さらに `<PageSection bg="white|alt|transparent">` 共有 component を抽出して `/schedule` `/announcements` `/results` `/history` の 4 sub-page にも展開、 Header band (transparent) + Content band (white) の 2 band 構造で home との視覚整合性を確保
- Smooth card expand/collapse animation with scroll position correction

### Historical Game Database (1955-2026)

Supabase `history_matches` テーブルに<!--stat:senseki-->686<!--/stat-->試合分の戦績データを格納。FC2旧サイトからのパース、外部ソースとの突合検証を経て構築。サイト上からeditor以上が直接編集可能。

- <!--stat:senseki-->686<!--/stat--> games in `history_matches` table with DB sequence for auto-ID
- **Inline editing on detail page**: Editors can fix scores, venues, opponents directly on `/history/[id]`
- **Update tracking**: `updated_by` / `updated_at` recorded by DB trigger, displayed as "✏️ XX期 名前 · 日付"
- Cross-referenced with multiple external sources
- Dynamic sitemap generation for all <!--stat:senseki-->686<!--/stat--> game detail pages (with `lastModified` from `updated_at`)
- Photo linkage per game (uploaded via admin UI)
- **Generation-based grouping (期)**: Records grouped by graduating class (e.g., 47期 = 2001 autumn → 2002 summer), newest-first within each tournament, rematches labeled with original round name
- **Nested collapsible UI**: Generation → tournament type (選手権/市長杯/春季/秋季, newest first) with win/loss stats per group

### Content Management (Custom CMS)

外部CMSを使わず、**Supabase + Next.js で構築した独自CMS**。ソフトデリート、変更履歴、監査ログを標準装備。

- **9 editor pages** (4 groups: 試合関連 / 大会・行事 / OB会情報 / 会費・設定): Results, Schedule, Announcements, Media, Masters, History, Dues, Members Posts, Golf
- **Inline editing**: Edit content directly on detail pages including historical game records (no page transition)
- **Update tracking**: All tables have `updated_by` (auto-set by DB trigger via `auth.uid()`), displayed on detail pages as "✏️ XX期 名前 · 日付"
- **Venue maps**: Google Maps Embed API (place mode) on schedule/results detail pages, with Google Maps / Apple Maps navigation buttons. Resolution priority: row-level `venue_map_query` (manual override) > `lib/venues.ts` master via `matchVenue()` (13 venues incl. 南高/潮風/横浜スタジアム/横須賀/相模原/平塚/南足柄/大和引地台/等々力/保土ヶ谷/俣野/新杉田/清水ヶ丘) > raw `venue` text. Master is the primary source so admins don't need to fill `venue_map_query` for known venues, and alias matching auto-resolves variants (e.g. 南高ホール / 南高グラウンド → 横浜市立南高等学校)
- **Inline photo upload**: Upload photos from any detail page
- **Soft delete + 7-day trash**: All content tables including `dues_payments` support soft delete, auto-purge via scheduled GitHub Actions
- **Change history**: DB triggers auto-save previous versions on UPDATE/DELETE
- **Audit logs**: All privilege changes and deletions are recorded
- **Bidirectional linking**: Schedule <-> Results linked by `schedule_id`, photos shared across both. Announcements can also link to a schedule entry (`announcements.schedule_id`) — the announcement detail page shows a「予定/試合 詳細を見る」 button and, when the same schedule has a game result, a「試合結果を見る」 button with the score; the schedule detail and result detail pages list the announcements linked to that schedule (e.g. an event report), so announcement / schedule / result can be reached from each other (2026-12-18). The schedule list view auto-displays the linked result score badge, and the edit form provides a dropdown to pick a schedule
- **Audience badges (現役 / OB)**: Every announcement and schedule entry carries an audience (`teams` text[] — `現役`, `OB`, or both for joint events), chosen by the editor when writing (required checkbox; a CHECK constraint allows 1–2 values). It is never guessed from the title. News, announcement and schedule lists and detail pages show it as a badge (現役 = blue, OB = green). Added 2026-12-01.
- **Activity reports `/reports`**: Announcements can be marked as a report (`announcements.is_report`, a checkbox in the edit form — never guessed from the title). `/reports`（活動報告, linked from the footer's「活動」column）lists only those, newest first, with up to 3 photos from the announcement and from the game result linked to the same schedule. Announcement, schedule and result detail pages link to each other through the shared `schedule_id`. Added 2026-12-18.
- **Current team game detection (PR-review flow)**: Automated scraping from 3 sources (kyureki.com + hb-nippon.com + baseball-memories.jp) detects new games. The first two carry only the prefecture-level tournament; district qualifiers (地区予選) appear on none of them, so baseball-memories.jp is walked from the school's stable category page to each block page and the plain-text result lines are parsed. A guard requires 「南」 to actually be a participant and drops site-navigation strings as opponents. Detected games are written to `data/pending-history.json` and proposed as a **pull request** for human review — merging the PR triggers insertion into Supabase `history_matches` (idempotent). Changed 2026-07 from the previous direct-insert flow after a mis-parsed heading string was recorded as an opponent for a game 南 did not play. Runs on `ubuntu-latest` (2026-08-17), moving back to the RPi5 self-hosted runner only if hosted minutes run out.
- **Tournament photos**: Per-tournament photo section with `tournament_year` + `tournament_type` composite key
- **Safe delete UX (site-wide)**: Delete buttons are never shown on list cards or photo thumbnails. They live inside edit forms at the header (high-visibility red button with 🗑 icon, works in both light and dark mode) or behind a select mode (photos), always followed by a confirmation modal. Covers edit pages, inline edit on detail pages, members-only inline edit, edit/dues, edit/masters documents, and PDF unlink actions — every destructive action has a confirmation step

### Photo & Media Management

- Client-side resize (max 1200px, JPEG 85%) before upload to Supabase Storage
- Select-mode batch delete (tap "削除する写真を選ぶ" → select → confirm)
- Lightbox viewer with keyboard navigation + touch swipe (createPortal for reliable fixed positioning)
- Folder view grouped by linked content (results/schedule/history/announcements/tournament photos)
- Storage usage visualization with progress bar (1GB quota)
- FC2 archive photos migrated (2010-2012 event thumbnails)

### Members-Only Content Management

会員専用ページを 6 サブページに分離 (4 カテゴリ + ゴルフコンペ + 登録メンバー)。 PDF添付・年度別グルーピング・役員テーブル編集・ゴルフコンペ歴代結果を統合。

- **6 sub-pages**: `/members-only/{sokai,kaikei,yakuin,renraku,golf,members}` — 4 categories (OB会総会 / 会計関係 / OB会役員 / 連絡事項＝連盟などからの連絡と、個人情報を含む資料の保管) + ゴルフコンペ + 登録メンバー (期別一覧)
- **File attachments**: Upload to private `members-docs` bucket, download via signed URLs (5-min expiry)
- **Fiscal year grouping**: OB会総会 and 会計関係 auto-group by Japanese fiscal year (April start) with wareki labels
- **Officer table**: OB会役員 category renders as editable role/name/class table
- **Inline CRUD per sub-page**: Editors create/edit/delete posts on each category sub-page (form is scoped to that page's fixed category)
- **Golf competitions**: Dedicated page with 30 historical results, 25 score PDFs, inline editing per round, linked to schedule entries

### Search & Discovery

- **Global search**: Cross-table full-text search (results, schedule, announcements, history)
- **Result filtering**: Masters Koshien / Practice / Golf / Other tab switching (Golf tab links to members-only page)
- **Bookmarks**: Logged-in users can save articles (RLS: own data only)
- **Gallery auto-scroll**: `?open=folder` query parameter for deep linking

---

## Database Design

<!--stat:tables_main-->17<!--/stat--> tables + <!--stat:tables_hist-->6<!--/stat--> history tables + 4 views, all protected by Row-Level Security.

```
user_roles ----< results         (author)
    |      ----< schedule        (author)
    |      ----< announcements   (author)
    |      ----< members_posts   (author, member+ read, editor+ write)
    |      ----< bookmarks       (owner, RLS: self-only)
    |      ----< dues_payments   (target member, soft delete)
    |
    +-- audit_logs               (auto-recorded by DB triggers)
    +-- golf_competitions        (golf competition results, 30 records)
    +-- *_history (x5)           (auto-saved on UPDATE/DELETE)

history_matches                  (681 games, 1955-2026, editable by editor+)
    +-- history_matches_history  (auto-saved on UPDATE/DELETE)

photos ----< results | schedule | announcements | history | tournament(year+type)
videos ----< results | schedule | announcements

schedule <---> results           (bidirectional via schedule_id)
golf_competitions ---> schedule   (linked via schedule_id for venue/photos)
masters_documents                (tournament PDFs, stored in GitHub)

Storage buckets:
  photos/        (public, gallery + inline uploads)
  videos/        (public)
  members-docs/  (private, member+ read, signed URL download)
  documents/     (private, golf score PDFs, authenticated read)
```

### Tables

| Table | Description |
|-------|-------------|
| `user_roles` | Permissions (admin/editor/member/viewer) + display name + graduation class |
| `results` | Game results (Masters Koshien / practice / other). Soft delete |
| `schedule` | Events (games, practice, social). Soft delete |
| `announcements` | News posts. Soft delete |
| `members_posts` | Members-only posts (4 categories, file attachments via JSONB, fiscal year grouping). Soft delete |
| `photos` | Photo metadata (Storage integration, FK linkage, soft delete, history linkage) |
| `videos` | Videos（`video_type`＝`youtube`: YouTube の URL・`t`/`end` で開始・終了秒／`upload`: `storage_path` のファイルを `<video>` で再生。短い動画は公開 repo [`minami-baseball-ob-videos`](https://github.com/yasumorishima/minami-baseball-ob-videos) の GitHub Pages に置き、その https URL を入れる＝Supabase の容量・転送量を使わない・2026-11-14） |
| `members` | Member info (admin-only read via RLS) |
| `masters_documents` | Tournament document metadata |
| `dues_payments` | Membership dues (per fiscal year, with/without account). Soft delete |
| `audit_logs` | Audit trail (privilege changes, soft deletes via DB trigger) |
| `bookmarks` | User bookmarks (RLS: self-only) |
| `golf_competitions` | Golf competition results (30 records, score PDFs via documents/ bucket). Soft delete |
| `history_matches` | Historical game records (681 games, 1955-2026, editable by editor+). DB sequence for auto-ID |
| `*_history` (x6) | Change history (auto-saved on UPDATE/DELETE via DB trigger) |
| `daily_messages` | Daily greeting messages (date+slot composite PK) |

### DB Functions & Triggers

| Function | Type | Purpose |
|----------|------|---------|
| `get_user_role()` | RLS | Get current user's role |
| `is_admin()` | RLS | Check if admin |
| `is_editor_or_above()` | RLS | Check if editor+ |
| `is_member_or_above()` | RLS | Check if member+ |
| `set_updated_at()` | Trigger | Auto-update `updated_at` |
| `log_user_roles_change()` | Trigger | Record role changes to `audit_logs` |
| `log_soft_delete()` | Trigger | Record soft deletes to `audit_logs` |

### Key Design Decisions

- **Soft delete** on all content tables including `dues_payments` (`deleted_at` column) with 7-day auto-purge
- **DB triggers** for `updated_at`, `updated_by` (server-side via `auth.uid()`), audit logging, and history snapshots
- **Views** (`*_with_author`) join author display names + `updated_by` with `deleted_at IS NULL` filter
- **DB functions** for RLS: `get_user_role()`, `is_admin()`, `is_editor_or_above()`, `is_member_or_above()`
- **`venue_map_query`** on schedule/results: editors can override Google Maps search query when venue name is ambiguous
- **32 versioned migrations** in `supabase/migrations/`

---

## CI/CD & Automation

| Workflow | Trigger | What it does |
|----------|---------|-------------|
| **Member Request PR** (public-cron) | Google Form (GAS → Vercel proxy `/api/gas-proxy/dispatch` → `repository_dispatch` to **[minami-public-cron](https://github.com/yasumorishima/minami-public-cron)**) | Auto-creates PR with role config, stores name in Supabase directly。 public-cron 側で GitHub App installation token を mint（外部 action 非依存の openssl+curl 自前生成 + 3回リトライで GitHub の action 配信 [codeload] 一時障害に耐性）→ private repo を clone → branch push → `gh pr create` で PR back。 private repo の GHA quota 枯渇 + RPi5 outage 二重 block 対策で 2026-05-24 移行 |
| **Sync Member Roles** (public-cron) | `*/15 * * * *` polling on **[minami-public-cron](https://github.com/yasumorishima/minami-public-cron)** | App token で private repo の `config/members.yml` を fetch → parse → Supabase `user_roles` に diff 同期 (idempotent、 role change 検出時のみ GAS Gmail で承認通知)。 旧 push trigger は同 quota 制約で移行、 polling だが冪等のため副作用なし |
| **Health Check** (public-cron, monitoring) | Hourly (`7 * * * *`) on minami-public-cron | 4 probe + ワークフロー実行監視を hourly で実行: ① Vercel proxy `/api/gas-proxy/dispatch` 200 必須 ② dispatch chain → ack workflow 5min 以内 ③ GAS time trigger gas-heartbeat 鮮度 2.16h 以内 ④ gas-issue-form Web App secret 一致 (feedback Gmail path。 deprecated webapp の Google 側 transient による誤発報を避けるため **3 回リトライ + 単発 timeout/接続失敗/非200 は warning のみで job を落とさず**、 secret 不一致 `unauthorized` のみ hard fail) ⑤ `check-pipeline-health.py` が member-request / sync-roles のワークフロー実行失敗と sync-roles liveness (cron 停止=6h 以上未実行、GitHub の scheduled cron 間引き ~4h を考慮した閾値) を検出 → GitHub issue 自動作成 + GAS Gmail 通知、復旧で自動 close。 失敗時 GHA standard email + GAS GmailApp の二系統 alert。 2026-04-20 〜 05-24 (1 ヶ月超 silent fail) 事案の再発防止 |
| **Purge Deleted Records** | Daily (UTC 19:00) | Removes soft-deleted records + Storage objects older than 7 days |
| **Keep Supabase Alive** | Weekly (Sunday UTC 0:00) | Pings Supabase REST API to prevent free-tier hibernation |
| **Check Current Team** | Daily during the season (Apr-Nov, JST 19:00) / manual | Scrapes kyureki.com + hb-nippon.com + baseball-memories.jp for new games (南-participant guard), writes candidates to `data/pending-history.json` and opens a **PR** for review. Merging triggers **Apply Pending History** to insert (idempotent); a run that finds nothing closes a stale candidate PR. The `minami-public-cron` copy stays disabled so PRs are not opened twice. |
| **Update README Stats** | (移行先: [minami-public-cron](https://github.com/yasumorishima/minami-public-cron) で ubuntu-latest 動作) Monthly (1st of month, JST 09:00) / manual | Auto-update project stats + 3-repo sync (see below) |
| **Daily Message** | (移行先: [minami-public-cron](https://github.com/yasumorishima/minami-public-cron) で ubuntu-latest 動作、 旧 self-hosted 版は disabled) `*/30 * * * *` polling + JST 時刻から slot 自動判定 / manual | Generates greeting messages via Gemini 2.5 Flash + weather. 30 分 polling で各 slot (morning 06-12 / noon 12-18 / night 18-24 JST) を自動判定、 API 冪等性で既存は HTTP 200 skipped。 各 slot 最終 30 分 (11:30/17:30/23:30 JST) は `is_backfill=true` で失敗時 email 通知 |

**3-Repo Auto Stats Sync**: [`minami-public-cron`](https://github.com/yasumorishima/minami-public-cron) の `update-readme-stats.yml` (ubuntu-latest) が毎月1日（JST 09:00）または手動実行でプロジェクト統計（ファイル数・LOC・ページ数・戦績数・active_users・e2e_tests など14指標）を算出し、3つのリポジトリに自動反映する。 `DOCS_SYNC_PAT` で minami-baseball-ob を checkout、 Supabase REST (`history_matches`, `user_roles`) 集計 + ファイル走査。 HTTP non-2xx 時は marker を保持 (KEEP fail-safe で silent regression 防止)。**2026-09-12 訂正**: この KEEP fail-safe は `fetch_count` 側にしか無く、**プロフィール README を書く `replace_ob` には KEEP ガードが無かった**＝Supabase が 5xx を返した月は `<!--ob:active_users-->KEEP<!--/ob-->` が公開プロフィールへ commit され得た（同日ガードを追加）。あわせて **`ob:senseki` の書き手を追加**（それまで誰も書いておらず値が凍結していた）し、**yokohama-funnies 側の workflow が同じ `ob:` マーカーを funnies の値で上書きしていた二重書き込みを停止**した（両者の cron が同分で同じ README を sha 付き PUT していた）。

```
minami-public-cron/scripts/update-readme-stats.sh (ubuntu-latest)
  ↓ DOCS_SYNC_PAT で minami-baseball-ob を checkout (read-only 計測)
計測結果を 3 repo に PUT (GitHub API):
  → minami-baseball-ob (private): <!--stat:KEY-->...<!--/stat--> マーカー更新
  → minami-baseball-ob-docs (public): 同上 + アーキテクチャ図の数値
  → yasumorishima/yasumorishima (public profile): <!--ob:KEY-->...<!--/ob--> マーカー更新
```

All workflows use **minimal `permissions`** (principle of least privilege).

### Google Apps Script Integrations

| Script | Purpose |
|--------|---------|
| `gas-member-form/` | Member signup form → Vercel proxy `/api/gas-proxy/dispatch` → PR auto-creation (HMAC `WEBHOOK_SECRET`, no PAT in GAS). If sending fails temporarily it retries up to 3 times, then emails the admin the applicant's details; a failure to write the log sheet does not stop the email (2026-12-24) |
| `gas-issue-form/` | *Legacy.* Replaced by in-app `/feedback` page; Google Form not publicly linked. Operational via Vercel proxy `/api/gas-proxy/issue` + `/api/gas-proxy/upload-image` for backward compatibility |

---

## Security

| Measure | Implementation |
|---------|---------------|
| **Row-Level Security** | All tables. `members_posts`: member+ read. Private storage bucket with signed URLs |
| **Server-only admin client** | `import "server-only"` prevents client-side import of service_role key |
| **Auth callback validation** | Open redirect prevention in `/auth/callback` |
| **Workflow permissions** | Every GitHub Actions workflow declares minimal permissions |
| **CODEOWNERS** | `.github/workflows/`, `config/`, `supabase/` require admin review |
| **Branch protection** | Direct push to master blocked, PR + CODEOWNERS required |
| **Source secret leak prevention** | `gitleaks` GHA (`.github/workflows/gitleaks.yml`) scans the full git history on every PR / `master` push / manual dispatch. The scan runs on the free GitHub Actions tier (`ubuntu-latest`, x86_64) by default and automatically falls back to an RPi5 self-hosted runner (`rpi5-minami`, arm64) when the hosted job cannot start (e.g. free-tier quota/billing exhaustion), so scanning never silently lapses; the hosted job is `continue-on-error` and gated on an output flag set only on a clean pass, so the fallback also fires on a real finding (detection intact). Both the x86_64 and arm64 gitleaks binaries are SHA256-verified at install time to lock the supply chain. `.gitleaks.toml` allowlists only `NEXT_PUBLIC_*` placeholders and example files. Designed as an enforced defense against the Money Forward 2026-05-01 incident pattern, where source-code-embedded credentials forced a mass invalidation and reissue. GitHub native Secret Scanning is paid-only on private repos, so gitleaks substitutes for the same goal |
| **Dependabot** | Vulnerability auto-detection |
| **Privacy-first membership** | Personal names never appear in Git history (UUID + graduation year only) |
| **アクセス解析** | オプトアウト方式（既定 ON・外部送信内容を privacy に開示・利用者はいつでも計測停止可能）。個人を直接特定する情報は送信しない |
| **Session management** | 60-min idle timeout with auto-logout (cross-tab sync, 5-min warning) |
| **Account deletion** | Users can fully delete their account (auth + user_roles) |
| **Data export** | Users can download their data as JSON |
| **Structured logging** | JSON logs in API routes for Vercel dashboard filtering |
| **GitHub App authentication** | Classic PAT を廃止し `minami-baseball-ob-bot` GitHub App の Installation token 方式へ移行。Private Key は恒久（カレンダー駆動ローテ不要、漏洩時のみインシデント駆動で再生成）、Installation token は 1h 自動更新、permission は Contents R/W + Issues R/W のみ（旧 `repo` scope より narrow）。`lib/github/app-auth.ts` で 5 route 共通 helper 化 |
| **Secret centralization** | GAS は Vercel proxy に HMAC `WEBHOOK_SECRET` で authenticate するのみで GitHub 認証情報を保持しない。サーバ側クレデンシャルは Vercel env (Sensitive) に集約 |
| **Audit logs** | All privilege changes and deletions auto-recorded via DB triggers |
| **Audit log tamper resistance** | `audit_logs_insert` RLS policy uses `WITH CHECK (user_id = auth.uid())` (migration `20260502_audit_logs_insert_self_only.sql`). Authenticated users cannot spoof other users' audit entries by passing arbitrary `user_id`. `SECURITY DEFINER` triggers (`log_user_roles_change` / `log_soft_delete`) continue to record `auth.uid()` correctly because the policy is satisfied. `service_role` server-side inserts bypass RLS as designed |
| **Secrets rotation runbook** | `DEVELOPMENT.md` includes a "Secrets Rotation" section documenting per-key rotation steps for `SUPABASE_SERVICE_ROLE_KEY` / Supabase JWT secret / `GITHUB_APP_PRIVATE_KEY` / `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` / `FEEDBACK_GAS_SECRET` / `GEMINI_API_KEY`. Includes a 4-step leak response checklist, recommended rotation cadence, and guidance on the Supabase new API key system (`sb_publishable_*` / `sb_secret_*`, introduced 2024/11) vs the Legacy JWT migration |
| **Image optimization abuse defense** | `robots.txt` blocks 24 AI/scraper bots (Meta-ExternalAgent, GPTBot, ClaudeBot, Google-Extended, CCBot, Bytespider, PerplexityBot, etc.) with `Disallow: /`, plus `/_next/image` for all crawlers. All Supabase Storage `<Image>` sites use `unoptimized` so transforms bypass Vercel's Image Optimization (Supabase already serves through its own CDN, so the second-pass optimization is pure cost). `images.minimumCacheTTL` is pinned to 1 year so any remaining transforms amortize across crawler revisits. Defends against the "AI crawler hammers `/_next/image` with millions of unique transform requests" abuse pattern reported in the OpenNext + Cloudflare Images community |
| **AI crawler blocking** | Vercel Firewall denies known AI crawlers at the edge and challenges suspected bots, on top of `robots.txt`. Search engines and the site's own automation (GAS, cron, health checks) are let through |
| **Silent-fail monitoring** | 会員申請 + フィードバックパイプライン全段 (Vercel proxy / dispatch chain / GAS time trigger / gas-issue-form secret / sync-roles ワークフロー失敗 + liveness) を minami-public-cron の `health-check.yml` + `check-pipeline-health.py` で hourly 検査 (異常は GitHub issue 自動作成・復旧で自動 close) + GAS `hourlyHealthCheck` から内側 probe (Vercel heartbeat + gas-issue-form secret、 毎時実行をまたいだ連続失敗カウンタ `evaluateProbe_` で debounce = 単発の Google/Vercel transient は次の毎時実行で自己回復するため無音。 Vercel heartbeat は連続 2 回 ≒2 時間継続で初めて通知。 gas-issue-form は外側 `health-check.yml` と同方針で、 secret 不一致 `unauthorized` は即通知 / Google 側が返す Docs 系 HTML シェル・404 は admin に対処不能な一過性として無音 (≒6 時間継続した時だけ通知)、 失敗種別ごとにカウンタを分離して取りこぼしを防ぐ)、 失敗時は GHA failure email + GAS GmailApp の二系統で admin alert。 2026-04-20 の `appsscript.json` oauthScope 追加で trigger OAuth 失効 → form 申請 1 ヶ月超 silent fail した事案を受け、 二度と気付かないことが起きないよう外側 + 内側 + 二系統通知の三重防御 |
| **Dependency vulnerability management** | 2026-06-10 全数監査: 本番依存 70 パッケージを OSV.dev (Google 脆弱性DB) で照会し、next 15.5.14 の既知脆弱性 14 件 (HIGH: middleware/proxy バイパス GHSA-267c-6grr-h53f / GHSA-26hh-7cqf-hhc6 / GHSA-492v-c6pp-mqqv、DoS、SSRF ほか) を検出 → 即日 next 15.5.18 / ws 8.21.0 へ bump。本サイトは /admin・/edit・/members-only の認可を middleware で行うためバイパス系は直撃構成だった (データ自体は RLS の defense-in-depth で保護)。残存は next 内部 pin の postcss 8.4.31 のみ (moderate・ビルド時のみ使用で実行時露出なし・最新 next も同 pin)。2026-07-27、high 4 系統を解消: **sharp 0.35.3** (GHSA-f88m-g3jw-g9cj = libvips CVE-2026-33327/33328/35590/35591。sharp は直接依存していないが next が同梱する 0.34.5 が対象のため `overrides` で巻き取り)、**next 15.5.22** (SSRF・DoS・cache confusion 等 8 勧告が <15.5.21 対象。16 系はメジャーのため据え置き)、**postcss 8.5.23** (旧 override pin ^8.5.10 が新勧告 <=8.5.17 の範囲に入っていた＝過去に潰した override も再検証が要る)、**brace-expansion 1.1.16**。`npm audit --omit=dev` = 0 / Dependabot open = 0、Vercel deploy も success。残る brace-expansion の勧告 (範囲 <=5.0.7 で 1.x 系も semver 上は該当) は lint 専用で本番バンドルに載らず、eslint-plugin-import / react / jsx-a11y が最新版でも minimatch@^3 依存のため上流に修正版が存在しない (minimatch を上げると CJS export が関数でなくなり plugin が壊れる)。glob パターンは自前の eslint 設定由来で攻撃者の制御下にないため tolerable_risk として dismiss、上流が minimatch を上げたら再評価。**2026-09-12**: Dependabot の security updates (`automated-security-fixes`) が**無効のままだった**ことが判明し有効化した＝それまでは**警告が出ても自動 PR が 1 本も立たない**状態だった。あわせて `.github/dependabot.yml` を追加 (毎週月曜 04:00 JST・npm と github-actions・group は minor/patch)。high 1 件 (sharp <0.35.4) は **sharp 0.35.4** で解消。**critical 2 件 (next <15.5.24) も同日に解消**＝誤って取り込んだメジャー更新 (next 15→16) を revert したうえで、**next 15.5.24** へ上げた (PR #61 → master `ca604766`)。**現在 open の alert は 0 件**。Dependabot PR はメジャー更新のみが開いたまま (typescript 5→7 / google-auth-library 10→11 / eslint 9→10 / actions/setup-node 4→7 / actions/checkout 4→7 の 5 本)。同日さらに group PR (npm 9 件) を取り込んだ (#55 → master `5f7231e7`)。この PR は Vercel のビルドが失敗していたが、原因は API の破壊ではなく**型の厳格化**だった＝`@supabase/supabase-js` 2.116 が同梱する `postgrest-js` が `RejectExcessProperties` を導入し、union 型のオブジェクトを `.insert()` に渡すと先頭の枝が他の枝を弾く。`app/edit/media/page.tsx:238` の `parseLinkValue` が戻り型を宣言しておらず union に推論されていたため、**戻り型を明示する 1 行**で解消した (#62 → master `47ba14e8`)。RPi5 で実ビルドして**赤 (rc=1) と緑 (rc=0) を同じ head の上で測ってから**直している。⚠️ **同じ欠陥は姉妹サイトにもあり、そちらを先に直した時点で「片付いた」と扱ったため、この repo が掃引漏れになっていた**＝2 サイトは移植関係なので、一方に要る型修正は他方にも要る。判定では **`@supabase/ssr` 0.6.1→0.12.7 を「メジャー相当」として確認した**＝0.x はマイナーでも破壊してよい規約で、しかも認証 cookie を扱う層のため。release note 0.7〜0.12 に BREAKING が 0 件であること、cookie の実装が全 7 ファイル `getAll`/`setAll` で既知の破壊 (`get`/`set`/`remove` の廃止) に非該当であることを確かめ、merge 後は**本番を実際に踏んで**確認した (`/` 200 / `/edit` が 307 → `/login` / `/api/storage-usage` が 401)。このリポジトリには依存を検証する CI が無く、PR の門は Vercel のビルドと CodeRabbit なので**自動 merge は意図的に入れていない**（取り込み基準＝全 check 緑・security 関連・メジャーでない）。**2026-12-25**: next を **15.5.31**（安全の更新）へ上げ、画像の変換（`images.remotePatterns`）を通す先を、`*.supabase.co` からこのサイトの Supabase だけに絞った（前は、だれのプロジェクトの画像でも変換を通せた） |
| **Live-tested access control** | 2026-06-10 実環境検証: SET ROLE anon シミュレーションで members / user_roles / dues_payments は 0 行 (announcements 等の公開テーブルのみ可視)、匿名アクセスで /members-only・/admin・/edit は 307 → /login、管理系 API は 401、全テーブルの INSERT/UPDATE/DELETE は editor+ の WITH CHECK 付き RLS を確認。storage は documents / members-docs が private、photos / videos のみ public (設計通り) |
| **Feedback image privacy** | 2026-06-11: feedback 添付画像の保存先を public repo から **private Supabase Storage bucket `feedback-images`** + 10 年署名付き URL へ移行 (feedback route と GAS proxy upload-image の両経路、応答形式維持で GAS 側変更不要)。ファイル名はタイムスタンプ+乱数+ASCII 化で投稿者名を含まない。E2E 検証済 (署名 URL 200 / token 無し 400 / public repo への新規追加ゼロ) |

---

## UX & Accessibility

- Mobile-first responsive design (base font 18px, line-height 1.7)
- **PC viewport typography scaling**: 全 page で `md:` (768px+) / `lg:` (1024px+) breakpoints で text size を段階的に拡大 (mobile/sm の見え方は keep)。 35+ files / 120+ commits で home / ticker / header / footer / 各 public page / 詳細 page / 認証 page 全てを PC ブラウザで可読性のあるサイズに調整
- **Font size toggle (文字サイズ切替)**: ヘッダーに「大きく / 標準」トグルを常時表示（高齢メンバー配慮）。`html[data-font-size="large"] { font-size: 112.5% }` で rem ベースの文字・余白・アイコンをサイト全体で一括ズーム。localStorage 永続化 + `<head>` inline script で初回ペイント前に適用（フラッシュ防止）、body は px→rem 化で既定サイズは従来値（mobile 18px / desktop 16px）と厳密一致
- All touch targets >= 44px
- Dark mode with team color accent (maroon `#7b2234` / dark rose `#d08090`)
- `aria-label` on result badges (Win/Loss/Draw)
- Venue search with live map preview (confirm location before saving)
- Page transition progress bar
- Error boundaries with custom pixel art mascot
- Breadcrumbs on all detail pages
- Material Design-style ripple + press feedback on all interactive elements (`useRipple` hook, `TappableCard` for link cards with scale/translate animation)
- **Skeleton loading**: Suspense-based skeleton UI on all 10 main pages — shared header components eliminate text duplication between skeleton and content, so layout changes auto-propagate to loading state. Verified by Playwright e2e tests (30 pass)
- **Unsaved warning**: Click capture (capture phase) intercepts Next.js Link navigation, popstate for browser back, beforeunload for reload/tab close. Applied to all 8 edit pages + 5 inline edit components
- **Share button**: Web Share API (mobile native share sheet) with LINE fallback (desktop). On all 4 detail pages
- **Google Calendar button**: One-tap calendar registration from schedule detail (URL scheme, no API key)
- **Weather forecast**: Auto-display weather on schedule **list and detail** pages up to **16 days** before the game (Open-Meteo free-tier max; previously 3 days). The schedule-list badge is labeled 「試合日」 so it is clear the icon/temperature is the game-day forecast. Venue master (13 stadiums with geocoded coordinates, incl. 俣野公園・横浜薬大スタジアム / 清水ヶ丘公園). Standalone `/weather` page with expandable venue cards (11 venues; 清水ヶ丘公園 and 新杉田公園 stay in the master for schedules but are not listed here): 横浜スタジアム (ベイスターズ本拠地) を先頭に並べ替えてデフォルト展開、 top header「現在」 値が「今日 1 日の予報」 と誤読される問題を解消、 「現在 = top header / 時間帯別 = 中身」 の関係を一目で示す。 SSR 全閉 + mount 後 useEffect で展開する hydration-safe 実装 (React error #418 を回避)。 3-day forecast with day-of-week labels, daily tap to switch hourly strip, precipitation probability bars (blue gradient), **降水量 (mm)** を日別カードに「累計 X.Xmm」、 時間帯別に毎時 mm 値で常時表示 (0.0mm 含む)、 「ザーザー 60%」「ぱらぱら 60%」 を量で判別可能、 precipitation icons follow mainstream weather app conventions (hidden below 20%, ☔ at 20%+, ❄️ for snow, ⚡ for thunder), wind speed in m/s with strength color coding (穏やか/やや強/強風) on both daily and hourly views, Google Maps integration. **Humidity** displayed on main card (気温/湿度/降水を縦並びで表示), hourly cells (`湿XX%`, varies by hour), and daily 3-col cards (今日/明日/明後日 max/min, computed from hourly since Open-Meteo daily lacks humidity aggregate). **WBGT (熱中症指数) warning**: `0.725*T + 0.0368*RH + 0.00364*T*RH - 4.25` 式で算出し、日本スポーツ協会基準で 注意(21+)/警戒(25+)/厳重警戒(28+)/危険(31+) を判定。「暑さ指数の目安」パネルが /weather と試合詳細天気欄の上部に 1 つだけ表示され（4段階の閾値 + 推奨行動を一覧）、/weather では sticky-top でスクロール中も視認継続。個別バッジは「⚠ 熱中症 注意（本日 N時ピーク）暑さ指数 22」 形式で**判定は current 値ではなく当日 hourly の WBGT ピーク**を使い、 朝の時点で午後ピーク (例: 14:00 WBGT 21.7) が来る日も確実に警戒として可視化される (試合詳細 badge も同じく試合日 hourly ピーク判定で整合)。 時間帯セル / 時間帯推移ストリップにも `WBGT NN` を per-hour 表示 (tier 色付き、 閾値未満は text-dim)。 涼しい日 (全球場 1 日中 WBGT < 21) は panel 非表示。**雨アイコン 4 段階**: rain icon を mm 値で 小雨/中雨/大雨/暴風雨 に分割 (daily 5/30/80 mm + hourly 1/5/15 mm 閾値)、 確率同値でも強度差が視覚的に分かる。 Color-coded weather icons per weather group (sun=amber, cloud=gray, rain=blue, snow=sky, thunder=yellow), automatic light/dark mode via CSS variables. Open-Meteo API (free, no key, `wind_speed_unit=ms`, `relative_humidity_2m`), 30-min ISR cache
- **Daily greeting (朝/昼/夜のひとこと)**: Gemini 2.5 Flash + Grounded Web Search で 1日3回（JST 6:00/12:00/18:00、GitHub Actions cron）、横浜スタジアム座標の Open-Meteo 実天気 + その日の記念日を元に 80字前後の挨拶メッセージを自動生成し `daily_messages` テーブルに保存。トップページは現在時刻からスロット判定（朝6-12/昼12-18/夜18-6）。冪等チェック + 日次サーキットブレーカー10回 + `CRON_SECRET` Bearer 認証で多層防御。Gemini キーは billing 無効の GCP プロジェクトに restrict され無料枠超過時は 429（課金不可）。プロ野球ニュースなど不確実な情報は禁止、歴史上の記念日のみ許可、スロット別トーン指示（朝=未来形/昼=現在進行/夜=完了形）。**自動回復（多層）**: ①API 内 retry 4 試行 + 指数バックオフ（1s/2s/4s）で同 run 内に Gemini 一過性 5xx を吸収、Vercel `maxDuration = 60` を明示しワーストケース ~50s が Hobby 上限内に収まるよう設定、curl `--max-time 90s`。②cron 内で API 呼び出し自体を 3 attempts (60s/180s back-off) でラップ、 transient 5xx を同 cron 内で吸収。③2026-05-21 以降は **`*/30 * * * *` polling + JST 時刻から slot 自動判定** に切替 (`minami-public-cron/daily-message.yml`)、 GHA scheduler 遅延 (cron 2h+ delay 事案) に追随。 各 slot 最終 30 分 (JST 11:30/17:30/23:30) は `is_backfill=true` で失敗時 email 通知 (最後の砦)、 通常 polling 失敗は warning のみで email 抑制。 **UI**: 左に baseball mascot avatar (いらすとや、 全身 illustration を rounded circle 内に object-contain で fit、 `/public/mascot-baseball.png`)、 右に speech bubble card (border + 2-layer triangle tail、 `bg-card`) で「誰かが話してる」 風表示。 home の他 card と構造で差別化 (色ではなく shape で identifiable)
- **LINE browser support**: Auto-detect LINE in-app browser on login — redirects to external browser for Google OAuth compatibility
- **Safe delete UX**: Delete buttons are hidden from list views entirely — only accessible after entering edit mode or a dedicated select mode, always followed by a confirmation modal. Uses a high-visibility red button with 🗑 icon in the edit form header for clear discoverability in both light and dark mode
- Scroll-to-top floating button
- アクセス解析はオプトアウト方式（同意ポップアップ廃止・GA4 は既定で計測・プライバシー / 設定ページから停止可能）
- 公開アクセス解析ページ `/insights`（GA4 Data API・日別 PV / 人気ページ / 参照元 / 端末）
- 現役部員向けの公開ページ `/data-lab`「野球データラボ」（野球×データサイエンスの教材。一覧 → 教材ごとのページ。Driveline OpenBiomechanics のモーションキャプチャデータ〔図・骨格動画は CC BY-NC-SA 4.0 で出典表示〕と、pybaseball で MLB の Statcast を取り出す手順〔Colab で動くコード・大谷翔平の 2024 年の打球のグラフ〕）
- 公開ページ `/school-3d`「南高の3D模型」（校舎・グラウンド・野球場を three.js で表示。フッターの「コンテンツ」と `/about` から入る。フッターの一番下の野球場の絵を押すと、野球場に寄った所から開く。ボタンを押すまで 3D は読み込まない。なぞると回り、二本指〔パソコンは右ボタン〕で見る場所をずらせる。3D都市モデル PLATEAU・国土地理院・OpenStreetMap〔ODbL〕のデータを加工）
- 公開ページ `/reports`「活動報告」（交流会などの行事のご報告。お知らせのうち「報告」の印が付いたものだけを並べる・フッターの「活動」から入る）

---

## Page Structure

```
Public (21 pages)
  /                        Top page (hero + photo grid + news + schedule + results)
  /about                   About the OB association
  /school-3d               Interactive 3D model of the school (loaded on demand)
  /masters                 Masters Koshien info hub
  /results                 Game results (filter: masters/practice/other)
  /results/[id]            Game detail (photos, videos, inline edit)
  /schedule                Upcoming events
  /schedule/[id]           Event detail (weather forecast + calendar registration)
  /announcements           News
  /announcements/[id]      News detail
  /gallery                 Photo/video gallery (folder view)
  /history                 Historical records 1955-2026 (<!--stat:senseki-->686<!--/stat--> games)
  /history/[id]            Historical game detail
  /search                  Cross-table full-text search
  /weather                 Venue weather forecast (11 venues, 3-day + hourly)
  /data-lab                野球データラボ: data-science materials for current players (topic list)
  /data-lab/[slug]         One topic per page (Driveline OpenBiomechanics, pybaseball)
  /ballparks               Ballpark dimensions compared on aerial photos
  /reports                 Activity reports
  /privacy                 Privacy policy
  /feedback                Bug report / feedback form (Google login required)

Auth (5 pages)
  /login                   Google OAuth login
  /account                 Profile, data export, analytics opt-out, account deletion
  /insights                Public access-analytics dashboard (GA4 Data API)
  /bookmarks               Saved articles
  /members-only            Hub: 6 sub-page navigation
  /members-only/sokai      OB会総会 posts (fiscal year grouping)
  /members-only/kaikei     会計関係 posts (fiscal year grouping)
  /members-only/yakuin     OB会役員 posts (editable role table)
  /members-only/renraku    連絡事項 posts (連盟などからの連絡・個人情報を含む資料)
  /members-only/golf       Golf competition history (30 results + score PDFs)
  /members-only/members    登録メンバー (期別一覧)

Editor (9 pages)
  /edit/results            Game results CRUD
  /edit/schedule           Events CRUD
  /edit/announce           Announcements CRUD
  /edit/media              Photo/video management
  /edit/masters            Tournament brackets + documents
  /edit/history            Historical game photo management
  /edit/dues               Membership dues tracking
  /edit/members-posts      Members-only posts CRUD
  /edit/golf               Golf competition results CRUD

Admin (4 pages)
  /admin                   Dashboard
  /admin/roles             User role management
  /admin/trash             Soft-deleted items (restore/permanent delete)
  /admin/audit             Audit log viewer
```

---

## Design

| Element | Value |
|---------|-------|
| Background (light) | Warm cream `#fff7ed` + section-alt `#fef3c7` + border `#fed7aa` (2026-05-12 yokohama-funnies から配色のみ移植、フォントは Noto Sans JP のまま据置) |
| Background (dark) | Warm dark `#1a1410` + card `#2a2520` + section-alt `#211a14` + border `#4a3a28` |
| Primary color | Maroon `#7b2234` (team color, 据置) |
| Dark mode accent | Dusty rose `#d08090` |
| Footer background | Dark maroon `#3d1520` |
| Mobile font | 18px / line-height 1.7 (body) |
| Mobile fine-print | `.text-xs 14px` / `.text-sm 16px` / `.text-base 17px` (<640px、シニア OB 向け読みやすさ底上げ) |
| Layout | Mobile-first, bottom navigation on mobile |
| CSS Architecture | Tailwind CSS 4 `@theme` with CSS variables for light/dark |
| Icons | Custom pixel art mascots (pitcher, batter, fielder) + いらすとや baseball mascot (daily-message avatar) |
| Component library | Custom (no external UI framework) |

---

## FC2 Migration

旧公式サイト（FC2）から段階的に情報を移管。

- **Completed**: OB会概要・設立趣旨、活動内容、校歌・応援歌、関連リンク、OB会規約（全15条+付則）
- **Data migrated**: 歴代戦績 <!--stat:senseki-->686<!--/stat-->試合 (1955-2026) -> Supabase `history_matches` table (editable by editor+)
- **Data migrated**: マスターズ甲子園過去戦績 20試合 (2011-2024) -> `results` table
- **Photos migrated**: FC2 event thumbnails 15枚 (2010-2012) -> Supabase Storage
- **Data migrated**: ゴルフコンペ結果 31回分 (第1回〜第31回、第19回欠番で30件) -> `golf_competitions` table
- **Files migrated**: スコア表PDF 25件 -> Supabase Storage (private `documents/` bucket)
- **Migrated to members-only**: 役員一覧 (12名) -> `members_posts` (OB会役員カテゴリ)
- **Remaining**: 会長挨拶（個人情報要判断）

---

## 運営・コントリビュートについて

- 本サイトはOB有志が**非営利・無償のボランティア**で制作・運営しています。専門の業者ではありません。
- 通常であればこの規模のサイトは制作会社への委託費や毎月のサーバー費用が発生しますが、**費用ゼロで構築・運用**しています。無料で公開し続けられているのは技術的な工夫の積み重ねによるもので、当たり前に回っているわけではありません。維持そのものにも相応の時間と専門的な手間がかかっています。
- そのため、**機能追加のご依頼は原則としてお受けしていません**。不具合の報告・情報提供は歓迎します。技術に明るい方がご自身で改修された **Pull Request** も歓迎します。
- 非営利運営のため、**有償のご依頼もお受けしていません**。
- 大幅な機能追加・作り直しは個人では対応しきれません。本 README に技術構成を公開しているので、**引き継ぎ・再構築を検討される際の参考**にしてください。
