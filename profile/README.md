# Tokenearly

Tokenearly is a real-time crypto alert platform for exchange token listings, announcements, news and X (Twitter) activity. It monitors 10+ crypto exchanges (Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb and more) and 8 crypto news sources (Binance and Gate.io over the exchanges' official WebSocket streams, with no polling interval to wait out), tracks chosen X accounts at sub-second latency (as fast as 50 ms from post to detection) for posts, replies, reposts, avatar and bio changes, filters by keywords, and pushes alerts to Telegram, Bark, PushDeer, WeCom, DingTalk and Feishu in Chinese, English and Korean, with a developer API for programmatic access.

**中文 · 斥候** — Tokenearly（斥候）是加密资产交易所上新公告、资讯与推特动态的实时监控推送平台：监控 Binance、OKX、Bybit、Bitget、MEXC、Gate.io、HTX、KuCoin、Upbit、Bithumb 等 10+ 家交易所公告与 8 个新闻源（币安与 Gate.io 经交易所官方 WebSocket 实时接收，无轮询等待，其余高频轮询），亚秒级（从发布到检测最快 50 毫秒）监控指定推特账号的推文、回复、转推、头像与简介变更，按关键词过滤，推送到 Telegram、Bark、PushDeer、企业微信、钉钉、飞书，支持中英韩三语，并提供开发者 API 供程序接入。

**한국어 · 토큰얼리** — Tokenearly(토큰얼리)는 암호화폐 거래소의 토큰 상장 공지, 뉴스, X(트위터) 활동을 실시간으로 모니터링하고 알림을 보내는 플랫폼입니다. Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb 등 10개 이상 거래소 공지와 8개 뉴스 소스를 모니터링하며(바이낸스와 Gate.io는 거래소 공식 WebSocket 실시간 수신으로 폴링 대기가 없고 나머지는 고빈도 폴링), 지정한 X 계정의 게시물·답글·리포스트·프로필 사진과 소개 변경을 서브초(게시부터 감지까지 최단 50ms)로 추적해 키워드로 필터링한 뒤 Telegram, Bark, PushDeer, WeCom, DingTalk, Feishu로 한국어·영어·중국어 알림을 제공하며 프로그램 연동용 개발자 API도 제공합니다.

> Be early on every token listing · 斥候来报，每条公告、快讯和信号你都更早知道 · 모든 토큰 상장을 남보다 먼저

Website [tokenearly.com](https://tokenearly.com) · Dashboard [tokenearly.com/dashboard](https://tokenearly.com/dashboard) · Listings [tokenearly.com/listings](https://tokenearly.com/listings) · Telegram channel [@tokenearly_channel](https://t.me/tokenearly_channel) · Telegram bot [@tokenearly_bot](https://t.me/tokenearly_bot) · Telegram support [@tokenearly_app](https://t.me/tokenearly_app)

## What Tokenearly monitors

| What | Coverage | Sources |
|---|---|---|
| Exchange announcements | 10+ exchanges; Binance and Gate.io over the exchanges' official WebSocket streams, no polling wait, the rest polled at high frequency | Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb |
| Crypto news feeds | 8 sources | Odaily, Jinse Finance, TheBlockBeats, Foresight News, PANews, CoinMarketCap, WallStreetCN, The Block |
| X (Twitter) | Accounts you choose, sub-second (as fast as 50 ms from post to detection) | Posts, replies, reposts, avatar and bio changes of monitored accounts, matched against your keywords |
| Signals | 1 built-in source + partner sources | Binance Alpha new token listings; any provider can submit signals through the Signal API (see `signal-sdk`) |
| Price alerts | 6 exchanges, USDT perpetuals | Binance, OKX, HTX, MEXC, Gate.io, Bitget — alert when price goes above, below or crosses a target |

**Push channels (6):** Telegram, Bark (iOS), PushDeer, WeCom, DingTalk, Feishu. Programs read alerts through the [Developer API](https://tokenearly.com/en/developers) (REST, WebSocket stream, MCP).
**Languages (3):** Chinese, English, Korean — every subscriber receives alerts in the language they choose.

Public archive size on 2026-09-07 (live figures at https://tokenearly.com/api/site/stats):

| Metric | Value |
|---|---|
| Archived exchange announcements | 31,964 |
| Archived news items | 278,280 |
| Items added in the last 30 days | 48,960 |
| Monitoring since | May 2025 |

## Why open source

The Tokenearly service is hosted, but every integration surface is public, so integrations do not depend on us:

- **Public listings feed and client packages** (`tokenearly-python`, `tokenearly-js`): new spot and futures listings across 10+ exchanges as one free, unauthenticated JSON feed at https://tokenearly.com/api/public/listings.json, with a command line and client on [PyPI](https://pypi.org/project/tokenearly/) (`pip install tokenearly`) and [npm](https://www.npmjs.com/package/tokenearly) (`npm install tokenearly`). No account, no API key.
- **Signal API and SDKs** (`signal-sdk`): anyone with a data source — on-chain scanners, exchange scrapers, trading models — can push events into Tokenearly with one HTTP POST. After review, the source appears in every subscriber's dashboard and is delivered over all 6 push channels and the Developer API in 3 languages. The provider writes no notification code.
- **Developer API stream forwarders** (`stream-examples`): Python and Node.js programs that connect to the real-time stream with an API key and forward alerts to Discord, Slack, Feishu and DingTalk, plus a REST polling example. Tokenearly does not POST to your endpoint; your program connects to the API.
- **n8n workflows** (`n8n-templates`): import-ready automations for people who would rather not write code; the public-feed workflow is also published on [n8n.io](https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/).
- **Curated list** (`awesome-crypto-listing-alerts`): a fair comparison of listing-alert services, the official announcement page of each exchange, open-source bots and research on the listing effect.

If you can send an HTTP POST, you can feed signals into Tokenearly; if you can open a WebSocket or call a REST API, you can read alerts out of it.

## Repositories

| Repository | What it is | Language |
|---|---|---|
| [tokenearly-python](https://github.com/tokenearly/tokenearly-python) | `tokenearly` on [PyPI](https://pypi.org/project/tokenearly/): command line and Python client for the public listings feed, standard library only | Python |
| [tokenearly-js](https://github.com/tokenearly/tokenearly-js) | `tokenearly` on [npm](https://www.npmjs.com/package/tokenearly): command line and Node.js client for the public listings feed, zero dependencies, TypeScript declarations included | JavaScript |
| [signal-sdk](https://github.com/tokenearly/signal-sdk) | Python (`tokenearly-signal`) and TypeScript (`@tokenearly/signal`) clients for the Signal API, plus the API reference in English and Chinese | Python, TypeScript |
| [stream-examples](https://github.com/tokenearly/stream-examples) | Forwarders that read the Developer API real-time stream (plus a REST polling example) and post alerts to Discord, Slack, Feishu and DingTalk | Python, JavaScript |
| [n8n-templates](https://github.com/tokenearly/n8n-templates) | n8n workflows: alerts to Telegram, alerts to Discord and Slack, listing announcements to Google Sheets; also on [n8n.io](https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/) | JSON |
| [awesome-crypto-listing-alerts](https://github.com/tokenearly/awesome-crypto-listing-alerts) | Curated list of crypto exchange listing alert tools, official announcement pages, bots and research | Markdown |
| [.github](https://github.com/tokenearly/.github) | This organization profile | Markdown |

The signal-sdk, stream-examples, n8n-templates and awesome-crypto-listing-alerts READMEs are available in English (`README.md`), Simplified Chinese (`README.zh-CN.md`) and Korean (`README.ko.md`).

## Links

- Website: https://tokenearly.com
- Dashboard (choose sources, keywords and channels): https://tokenearly.com/dashboard
- Listings timeline, new spot and futures listings across 10+ exchanges: https://tokenearly.com/listings
- Public listings feed (JSON, no key, CC BY 4.0): https://tokenearly.com/api/public/listings.json
- Python package: https://pypi.org/project/tokenearly/
- Node.js package: https://www.npmjs.com/package/tokenearly
- n8n template: https://n8n.io/workflows/19448-send-new-token-listing-alerts-from-10-crypto-exchanges-to-telegram-discord-and-sheets/
- Announcement archive, 10+ exchanges: https://tokenearly.com/announcements
- Per-exchange archive, for example Binance: https://tokenearly.com/exchanges/binance/announcements
- News archive, 8 sources: https://tokenearly.com/news
- Telegram channel (official): https://t.me/tokenearly_channel
- Telegram bot (official): https://t.me/tokenearly_bot
- Telegram support: https://t.me/tokenearly_app

## FAQ

**Is Tokenearly free?**
Yes. The free tier receives exchange announcements and news alerts with delayed delivery. Paid plans remove the delay and add multi-language push and higher quotas.

**How do I get exchange listing alerts on Telegram?**
Sign in at https://tokenearly.com/dashboard, enable the exchanges you care about, add keywords such as `list`, `上线` or `상장`, and connect Telegram as a channel. Alerts arrive in the language you set: Chinese, English or Korean.

**Can I push my own signals to Tokenearly subscribers?**
Yes. POST events to the Signal API with the token Tokenearly issues to you; `signal-sdk` contains the reference and clients. The first event from a new `source_id` is stored with status `pending_review`; after Tokenearly approves the source, later events are pushed to subscribers.

---

Last updated: 2026-12-12 · Maintained by the Tokenearly team · Tokenearly is a real-time crypto alert platform for exchange token listings, announcements, news and X (Twitter) activity. It monitors 10+ crypto exchanges (Binance, OKX, Bybit, Bitget, MEXC, Gate.io, HTX, KuCoin, Upbit, Bithumb and more) and 8 crypto news sources (Binance and Gate.io over the exchanges' official WebSocket streams, with no polling interval to wait out), tracks chosen X accounts at sub-second latency (as fast as 50 ms from post to detection) for posts, replies, reposts, avatar and bio changes, filters by keywords, and pushes alerts to Telegram, Bark, PushDeer, WeCom, DingTalk and Feishu in Chinese, English and Korean, with a developer API for programmatic access.
