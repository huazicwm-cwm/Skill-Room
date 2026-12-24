# TrendRadar — per-channel GitHub Secrets setup

Step-by-step setup for each push channel: where each secret value comes from and what to watch for. For the secret-name table, deployment choice, and test order, open `README-EN-detail-features-deployment-channels.md` first.

## WeWork bot — simplest

- Secret: `WEWORK_WEBHOOK_URL` = the bot webhook address.
- Mobile: open WeWork → target internal group → **…** → **Message Push** → **Add** → name it `TrendRadar` → copy the webhook, save, and paste it into the secret. PC setup is similar.

## Personal WeChat (via WeWork)

Uses WeWork's plugin mechanism to push plain text (no markdown) directly to personal WeChat; the WeWork app is not needed afterwards.

- Secrets: `WEWORK_WEBHOOK_URL` (same webhook as above) and `WEWORK_MSG_TYPE` = `text`.
- Steps: complete the WeWork bot setup, add `WEWORK_MSG_TYPE`, link personal WeChat as shown in `_image/wework.png`, then the WeWork app can be deleted from the phone.
- `text` is plain text and strips all markdown syntax (bold, links); `markdown` (the default) is rich text.

## Feishu bot

> The original Feishu BotBuilder is discontinued on **2026-06-30**; use the Custom Group Bot below. Existing BotBuilder webhook URLs will no longer work and must be reconfigured. With AI Analysis enabled, Feishu pushes may occasionally (about 5%) be delayed a few minutes, likely due to platform compliance auditing of AI-generated content.

- Secret: `FEISHU_WEBHOOK_URL` = custom bot webhook, format `https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxxx`.
- Steps: target group → **More** (top right) → **Settings** (`_image/feishu-bot/step1-group-settings.png`) → **Group Bots** (`_image/feishu-bot/step2-group-bot.png`) → **Add Bot** → **Custom Bot** (`_image/feishu-bot/step3-custom-bot.png`) → set avatar, name (e.g. “TrendRadar Trending Monitor”), and description → **Add** (`_image/feishu-bot/step4-set-name.png`) → copy the webhook address → **Done** (`_image/feishu-bot/step5-webhook-url.png`) → save it as `FEISHU_WEBHOOK_URL`.
- Keep the webhook secret; never publish it on GitHub, blogs, or public sites. Manage the bot later via its avatar next to the group name. Official guide: [Custom Bot Guide](https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot).

## DingTalk bot

- Secret: `DINGTALK_WEBHOOK_URL` = bot webhook address.
- Create on PC only (mobile can only receive): DingTalk PC → target group → group settings (⚙️) → **Bot** → **Add Bot** → **Custom** → set the bot name → security settings: custom keywords `Trending` or `热点` → agree to the service terms → **Done** → copy the webhook URL into the secret.

## Telegram bot

Two secrets, added separately: `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

1. Create the bot: search `@BotFather` (blue verification checkmark; beware fake accounts) → send `/newbot` → set a name ending in `bot` (duplicates are common, be creative) → receive the token, format `123456789:AAH…`.
2. Get the chat ID, either way:
   - Send your bot a message, visit `https://api.telegram.org/bot<Your Bot Token>/getUpdates`, and read the number in `"chat":{"id":number}`.
   - Or search `@userinfobot`, send `/start`, and use your user ID as the chat ID.
3. Save token and chat ID as the two secrets above.

## Email push

Supports all mainstream providers. Bulk sending lets all recipients see each other's addresses; if you have never configured email sending, this channel is not recommended as a first try.

> Email push requires the HTML report file. In `config/config.yaml`, `storage.formats.html` must be `true`:
>
> ```yaml
> storage:
>   formats:
>     sqlite: true
>     txt: false
>     html: true   # Must be enabled, otherwise email push will fail
> ```
>
> If it is `false`, push fails with `Error: HTML file does not exist or not provided: None`.

- Required secrets: `EMAIL_FROM` (sender), `EMAIL_PASSWORD` (password or authorization code), `EMAIL_TO` (recipient; several separated by English commas, e.g. `user1@example.com,user2@example.com`; may equal `EMAIL_FROM` to mail yourself).
- Optional: `EMAIL_SMTP_SERVER`, `EMAIL_SMTP_PORT` — leave empty for auto-detection from the table below; set manually only if auto-detection fails (e.g. `smtp.gmail.com`, port `587` TLS or `465` SSL).

| Provider | Domain | SMTP server | Port | Encryption |
|---|---|---|---|---|
| Gmail | gmail.com | smtp.gmail.com | 587 | TLS |
| QQ Mail | qq.com | smtp.qq.com | 465 | SSL |
| Outlook | outlook.com | smtp-mail.outlook.com | 587 | TLS |
| Hotmail | hotmail.com | smtp-mail.outlook.com | 587 | TLS |
| Live | live.com | smtp-mail.outlook.com | 587 | TLS |
| 163 Mail | 163.com | smtp.163.com | 465 | SSL |
| 126 Mail | 126.com | smtp.126.com | 465 | SSL |
| Sina Mail | sina.com | smtp.sina.com | 465 | SSL |
| Sohu Mail | sohu.com | smtp.sohu.com | 465 | SSL |
| 189 Mail | 189.cn | smtp.189.cn | 465 | SSL |
| Aliyun Mail | aliyun.com | smtp.aliyun.com | 465 | TLS |
| Yandex Mail | yandex.com | smtp.yandex.com | 465 | TLS |
| iCloud Mail | icloud.com | smtp.mail.me.com | 587 | SSL |

Provider authorization codes (use the code as `EMAIL_PASSWORD`, not the account password):

- **QQ Mail**: web version → Settings → Account → enable POP3/SMTP → generate the 16-letter authorization code.
- **Gmail**: enable two-step verification → generate an app-specific password.
- **163/126 Mail**: web version → Settings → POP3/SMTP/IMAP → enable SMTP → set a client authorization code.

Report other working providers or wrong entries via an [Issue](https://github.com/sansan0/TrendRadar/issues). Tested contributions: 189 Mail by [@DYZYD](https://github.com/DYZYD) ([#291](https://github.com/sansan0/TrendRadar/issues/291)), Aliyun by [@longzhenren](https://github.com/longzhenren) ([#344](https://github.com/sansan0/TrendRadar/issues/344)), Yandex by [@ACANX](https://github.com/ACANX) ([#663](https://github.com/sansan0/TrendRadar/issues/663)), iCloud by [@Sleepy-Tianhao](https://github.com/Sleepy-Tianhao) ([#728](https://github.com/sansan0/TrendRadar/issues/728)).

## ntfy push (open-source, free, self-hostable)

Secrets: `NTFY_TOPIC` (required), `NTFY_SERVER_URL` and `NTFY_TOKEN` (optional; empty means ntfy.sh, no token).

**Free use (recommended for beginners).** No account, 250 messages/day (enough for most users; 30-minute crawling is about 48 pushes/day). The topic name is effectively the password, so choose a hard-to-guess one; messages are unencrypted, fine for non-sensitive trend news.

1. Install ntfy: Android [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [F-Droid](https://f-droid.org/en/packages/io.heckel.ntfy/), iOS [App Store](https://apps.apple.com/us/app/ntfy/id1625396347), or desktop [ntfy.sh](https://ntfy.sh).
2. Subscribe to a topic like `trendradar-{your initials}-{random numbers}` (no Chinese characters). Good: `trendradar-zs-8492`. Bad: `news`, `alerts`.
3. Set `NTFY_TOPIC` to that name. Test with `curl -d "Test message" ntfy.sh/your-topic-name`.
4. Topic security: ntfy rate-limits to about 1 request/second and topics allow 64 characters (A–Z, a–z, 0–9, `_`, `-`), so 10 random characters give 64^10 combinations.

**Self-hosting (full privacy).** For users with a server: open-source (Apache 2.0 + GPLv2), data under your control, no limits, zero cost.

```bash
docker run -d \
  --name ntfy \
  -p 80:80 \
  -v /var/cache/ntfy:/var/cache/ntfy \
  binwiederhier/ntfy \
  serve --cache-file /var/cache/ntfy/cache.db
```

Then set `NTFY_SERVER_URL: https://ntfy.yourdomain.com`, `NTFY_TOPIC: trendradar-alerts` (a simple name is fine when self-hosted), and optionally `NTFY_TOKEN: tk_your_token` for access control. In the app choose “Use another server”, enter the server address and topic, plus login credentials if set.

Choice guide: regular users → free; technical users → self-host; high-frequency users → paid tier on the official site. Links: [ntfy docs](https://docs.ntfy.sh/), [self-hosting tutorial](https://docs.ntfy.sh/install/), [GitHub](https://github.com/binwiederhier/ntfy).

## Bark push (iOS only)

- Secret: `BARK_URL` = your Bark push URL. Bark is a free, open-source iOS push tool: simple, fast, no ads.
- Official server (recommended for beginners): install [Bark from the App Store](https://apps.apple.com/us/app/bark-customed-notifications/id1403753865), copy the push URL on its home page (format `https://api.day.app/your_device_key`), and save it as `BARK_URL`.
- Self-hosted server (full privacy, needs a server): `docker run -d --name bark-server -p 8080:8080 finab/bark-server`, then set `BARK_URL: http://your-server-ip:8080/your_device_key`.
- Notes: APNs push, max 4KB per message with automatic batching for long messages; format is Markdown, sent in the Bark `markdown` payload field.
- Links: [Bark website](https://bark.day.app/), [Bark GitHub](https://github.com/Finb/Bark), [bark-server self-hosting](https://github.com/Finb/bark-server).

## Slack push

- Secret: `SLACK_WEBHOOK_URL` = Slack Incoming Webhook URL. Locally it can instead go in `config/config.yaml` as `slack_webhook_url`, or in `docker/.env` as `SLACK_WEBHOOK_URL` for Docker.
- Steps:
  1. Open https://api.slack.com/apps?new_app=1, log in to the workspace, choose **From scratch**, enter an app name (e.g. `TrendRadar`) and workspace, click **Create App**.
  2. In the left menu open **Incoming Webhooks** and switch **Activate Incoming Webhooks** from OFF to ON.
  3. At the page bottom click **Add New Webhook to Workspace**, select the target channel (e.g. `#hot-news`; for a private channel you must join it first), and click **Allow**.
  4. Copy the generated URL (format `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`) and save it as the secret.
- Notes: Markdown is auto-converted to Slack mrkdwn; automatic batching at 4KB per batch. The webhook URL contains a secret key — never make it public.
- Message preview shape: `*[Batch 1/2]*`, then `📊 *Trending Topics Statistics*`, then per keyword `🔥 *[1/3] AI ChatGPT* : 2 articles` with numbered items like `[Baidu Hot] 🆕 ChatGPT-5 Official Release *[1]* - 09:15 (1 time)` and time ranges `[08:30 ~ 10:45] (3 times)`.
- Links: [Incoming Webhooks docs](https://api.slack.com/messaging/webhooks), [Slack API apps](https://api.slack.com/apps).

## Generic webhook push (Discord, Matrix, IFTTT, custom)

- Secrets: `GENERIC_WEBHOOK_URL` (required) and `GENERIC_WEBHOOK_TEMPLATE` (optional JSON template string with `{title}` and `{content}` placeholders).
- Works with any platform accepting HTTP POST: Discord, Matrix via webhook bridge, IFTTT automation, or a custom service.
- Discord: Server Settings → Integrations → Webhooks → create one and copy the URL; set `GENERIC_WEBHOOK_URL` to it and `GENERIC_WEBHOOK_TEMPLATE` to `{"content": "{content}"}`.
- Templates: default when empty is `{"title": "{title}", "content": "{content}"}`; a custom example is `{"text": "{content}", "username": "TrendRadar"}`.
- Notes: Markdown format as in WeWork; automatic batching; multi-account via `;` separator; the template must be valid JSON; check the target platform's own format requirements.
