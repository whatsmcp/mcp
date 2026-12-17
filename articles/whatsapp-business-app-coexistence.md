# WhatsApp Business App Coexistence, Explained

**WhatsMCP Engineering** · Dec 12, 2026 · 9 min read · AI Agents

> Originally published at [whatsmcp.com/blog/whatsapp-business-app-coexistence](https://whatsmcp.com/blog/whatsapp-business-app-coexistence).

![WhatsApp Business App Coexistence — keep your number live in the WhatsApp Business app and add the WhatsMCP platform on the same number](images/whatsapp-business-app-coexistence/whatsmcp_coexistence_cover_7df15244b4.webp)

If your business already runs on the **WhatsApp Business app** — the free green app your team answers customers in every day — you have probably wondered how to add automation or an AI assistant without moving the number, losing your chats, or retraining everyone on a new tool. **Coexistence** is Meta's answer, and it is now a connect option in WhatsMCP.

Coexistence connects your existing Business-app number to the **WhatsApp Business Platform** (Meta's official Cloud API) *while the app keeps running on the phone*. Nothing migrates. Your team carries on replying in the app, and WhatsMCP adds an API, auto-replies, webhooks and AI on top of the very same number — with your contacts and the last six months of chats carried across so nothing starts from a blank slate.

![Diagram: one WhatsApp number works in the Business app on the phone and on the WhatsMCP platform at the same time, staying in sync both ways](images/whatsapp-business-app-coexistence/whatsmcp_coexistence_keep_your_app_a209868565.webp)

## What Coexistence is

Coexistence is Meta's supported way to put a number that is **already in the WhatsApp Business app** onto the Cloud API without taking it off the app. Meta's own documentation files it under *"Onboard WhatsApp Business app users"*; "Coexistence" is the name everyone uses for the result: the app and the platform share one number, and WhatsApp keeps the two in sync.

That is the important part. The ordinary way onto the Cloud API **registers a number for the API and disconnects it from the WhatsApp Business app** — a fresh start, with no history, and the app stops working on that number. Coexistence is the opposite: the number stays live in the app, and the platform is added alongside it.

It is a real Meta product, not a workaround — the official, Terms-of-Service-safe route for a number that is already in daily use.

## Who it's for

Coexistence is for a business that is **already using the WhatsApp Business app** and wants more than the app alone can do:

- You answer customers in the Business app today and don't want to move the number or interrupt your team.
- You want to add automation — auto-replies, routing, 24/7 answers — or connect an AI assistant like Claude or ChatGPT.
- You want your chats and contacts to come with you, so an assistant has context from day one.
- You want your CRM, helpdesk or backend to see every message over webhooks and REST.

If your number is **brand new or not yet in use**, you don't need Coexistence — standard onboarding is simpler. See [Connect WhatsApp Business API to Claude](https://whatsmcp.com/connect/claude) for that path, or [Personal WhatsApp vs WhatsApp Business API](https://whatsmcp.com/blog/personal-whatsapp-vs-whatsapp-business-api) if you're still choosing a type of number.

## What you keep, and what you gain

Because the number never leaves the app, you keep everything you already rely on:

- **The WhatsApp Business app, exactly as before.** Your team keeps chatting in it, on the same number.
- **Your app tools** — business profile, catalog, quick replies, away and greeting messages, labels — stay in the app and keep working.
- **Your contacts and your 1:1 chat history**, which also sync across to the platform.

On top, the platform adds what the app can't do on its own:

- **One MCP endpoint** for Claude, ChatGPT, Cursor and more, plus **REST** for your own backend.
- **Automation and AI agents** that read a thread and draft or send the right reply, around the clock.
- **Webhooks** that push every message to your CRM or helpdesk as it arrives.

## Coexistence vs. standard onboarding

The difference between the two routes onto the platform is where your number ends up.

![Comparison: standard onboarding registers the number to the Cloud API and the app goes offline on it; Coexistence keeps the number live in the Business app and on the platform, with contacts and six months of chats synced](images/whatsapp-business-app-coexistence/whatsmcp_coexistence_vs_standard_d858183bb4.webp)

With **standard onboarding**, the number is registered to the Cloud API and leaves the WhatsApp Business app. It is the right choice for a brand-new number, but the app stops working on it and there is no chat history on the API side.

With **Coexistence**, the number is onboarded to the platform *while it keeps running in the Business app*. Your contacts and the last six months of 1:1 chats sync over, and both the app and the platform work on the number at once. It is the right choice when the number is already in daily use.

## How to connect

Coexistence runs through **Meta's Embedded Signup** — the same official flow behind "Connect with Facebook". It is **not** the "Linked devices" screen in WhatsApp, and you are not linking a companion like WhatsApp Web. Meta onboards your existing Business-app number to the platform, and part of the flow happens inside the Business app on your phone.

![Five steps: the number is already on the Business app, you start Coexistence in WhatsMCP, Meta messages the number to tap Connect and Confirm, you scan the QR with the Business app, then contacts and six months of chats sync within 24 hours](images/whatsapp-business-app-coexistence/whatsmcp_coexistence_onboarding_flow_06487ed43c.webp)

**Before you start:** the number must already be in use in the **WhatsApp Business app** (version 2.24.17 or newer), signed in to a Facebook or Meta Business account.

1. **Start in WhatsMCP.** In the console, open **Add a number** ([console.whatsmcp.com/number/add](https://console.whatsmcp.com/number/add)) and choose **WhatsApp Business App Coexistence**. Meta's Embedded Signup opens and detects that the number is on the Business app, so it routes you into Coexistence automatically.
2. **Confirm on your phone.** Meta sends a WhatsApp message to that same number from the official WhatsApp account — a link to a QR code or a verification code. In the app, tap **Connect → Connect to the Business Platform → Confirm**. The **Confirm** step is where you agree to **share your chat history**; if you decline it, the connection still works but no history is imported.
3. **Scan the QR.** Scan the on-screen QR code with your WhatsApp Business app, or paste the verification code. The remaining screens — time zone, terms, **Finish** — advance on their own.
4. **Let it sync.** Within **24 hours**, your contacts and the last **6 months of 1:1 chats** sync across. Keep the Business app open while it runs; it usually takes minutes but can take up to a day.

That's it. Keep using the Business app as you always have — the platform is now live on the number, and WhatsMCP can send, receive and automate alongside your team.

## What syncs, and what stays on the phone

The one-time import after you connect is deliberately scoped, so it's worth knowing exactly what comes across.

![What carries over — your contacts, the last six months of 1:1 chats, and live new messages; what stays in the app only — group chats, older history, and the fact that each sync runs once](images/whatsapp-business-app-coexistence/whatsmcp_coexistence_what_syncs_4e05792f56.webp)

**Carries over to the platform:**

- **Your contacts** — everyone in the Business app who has a WhatsApp number.
- **The last 6 months of 1:1 chats** — your one-to-one conversation history, so threads aren't empty on day one.
- **New messages, live** — inbound and outbound keep flowing on the same number during and after the sync.

**Stays in the app only:**

- **Group chats** aren't imported or carried over to the platform.
- **Older history** past the last six months stays on the phone.
- The import is **one-time** — each sync runs once, so if you miss the 24-hour window you reconnect to run it again.

## What it costs

WhatsMCP keeps pricing transparent: there is no single all-in number, because the cost has **up to three separate parts**, and you can see each one.

1. **Your WhatsMCP plan** — our subscription, billed per connected number. Coexistence connects an official Business Platform number, so it runs on a paid plan; the current tiers and prices are on the [plans page](https://whatsmcp.com/plans).
2. **Meta's per-message fees** — because the number is on the Cloud API, Meta bills its own per-message charges directly to your WhatsApp Business Account, under [Meta's pricing](https://developers.facebook.com/docs/whatsapp/pricing/). Messages customers send you, and messages your team sends from the Business app, stay free; only messages sent *through the platform* follow Meta's Cloud API rates. We add no markup.
3. **Your own AI key** — if you connect an AI assistant, you bring your **own** model key (Claude, ChatGPT and others) and pay that provider directly for usage. You choose the model and control that cost; your conversations are never used to train anyone's model.

## What changes on the number

Coexistence turns a few WhatsApp features off on the number, so it's fair to know them up front. In 1:1 chats, **disappearing messages, view-once media and live location** are disabled, and **broadcast lists** become read-only. Any **companion devices** linked to the number (WhatsApp Web or Desktop) are unlinked when you connect; you can re-link them afterward, though Windows and Wear OS companions aren't supported. Everything else — calls, your business profile, catalog and Channels — keeps working in the app as before.

## Your data stays yours

WhatsMCP is built for businesses that take privacy seriously. Infrastructure is **hosted in the EU**, a **Data Processing Agreement** is available, and any AI runs on **your own model key** — so your messages are processed under your control and are never used to train a third party's model. Coexistence imports your history into your own workspace, not a shared one.

## FAQ

### Is Coexistence official and safe to use?

Yes. It is Meta's own Coexistence onboarding, run through the official Embedded Signup — the supported, Terms-of-Service-safe way to put a number that is already in the WhatsApp Business app onto the WhatsApp Business Platform. WhatsMCP is an independent service and is not affiliated with Meta.

### Do I have to stop using the WhatsApp Business app?

No — that's the whole point. Your team keeps using the Business app on the same number, and the platform works alongside it. Messages stay in sync both ways.

### Will I lose my chats or contacts?

No. Your contacts and the last six months of 1:1 chats sync to the platform when you connect. Keep the Business app open during the 24-hour sync window so the import can finish.

### Is this the same as linking a device, like WhatsApp Web?

No. Coexistence is Meta's Embedded Signup onboarding, not the "Linked devices" screen. You aren't adding a companion device — Meta is connecting your number to the Business Platform, with part of the flow confirmed inside the Business app.

### Do my group chats come across?

No. The history import is 1:1 only; group chats aren't carried over to the platform. They stay in the Business app.

### Can my team and an AI assistant use the number at the same time?

Yes. The Business app, the platform and an AI agent all work on the one number at once, and WhatsApp keeps the conversation in sync across them.

### What if I miss the 24-hour sync window?

Each sync runs once. If the window passes before it finishes, you reconnect the number in WhatsMCP to run the import again.

## Get started

If your number is already in the WhatsApp Business app, you can add the platform without disturbing a single conversation. [Create your WhatsMCP workspace](https://console.whatsmcp.com/register?utm_source=blog&utm_medium=article&utm_campaign=whatsapp-business-app-coexistence&utm_content=get-started), then choose **WhatsApp Business App Coexistence** on **Add a number**. The [plans page](https://whatsmcp.com/plans) covers pricing, and the [MCP reference](https://whatsmcp.com/docs/mcp) shows everything the number can do once it's connected.

---

[← All articles](README.md) · [Read it on whatsmcp.com](https://whatsmcp.com/blog/whatsapp-business-app-coexistence)
