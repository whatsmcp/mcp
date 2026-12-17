# Articles

Markdown copies of the posts on the [WhatsMCP blog](https://whatsmcp.com/blog): hands-on
guides and engineering write-ups on putting AI agents on WhatsApp over MCP, WhatsApp
Business templates and calling, SIP bridging, and the infrastructure behind the service.

Each article links to its original on whatsmcp.com, which is the canonical version and the
one that is kept up to date.

**22 articles** · last synced Dec 17, 2026

## AI Agents

- **[When an Autonomous Agent Gets a WhatsApp Number](autonomous-agents-whatsapp-number.md)** · Dec 17, 2026\
  Connecting an agent to WhatsApp is solved. The interesting part is what a persistent, self-improving agent — one that remembers, runs on its own clock and accrues skills — becomes once it has a real WhatsApp number. Hermes Agent as the worked example.
- **[Templates as Tools: How AI Agents Work Within WhatsApp Business](templates-as-tools-ai-agents-whatsapp-business.md)** · Dec 13, 2026\
  WhatsApp Business runs on a 24-hour window, opt-in, and Meta-approved templates. Here's how an AI agent stays inside those rules - and why giving it tools, not just free text, is what makes template and button replies actually fire.
- **[WhatsApp Business App Coexistence, Explained](whatsapp-business-app-coexistence.md)** · Dec 12, 2026\
  Connect your WhatsApp Business app number to the platform without leaving the app. How Coexistence works, what syncs, and how to set it up in WhatsMCP.
- **[How to Connect an AI Agent to WhatsApp (MCP, 2026)](connect-ai-agent-to-whatsapp-mcp.md)** · Nov 10, 2026\
  A practical guide to giving an AI agent a real WhatsApp number over MCP: the two kinds of number, the OAuth connect flow, and what the agent can do once it is live.
- **[Is It Safe to Connect AI to Your WhatsApp?](is-it-safe-to-connect-ai-to-whatsapp.md)** · Nov 8, 2026\
  A straight answer: what connecting an AI assistant to WhatsApp actually does, who can see your messages, how it stays in your control, and the honest trade-offs between a linked device and the official Business API.
- **[Put an AI Agent on Your WhatsApp: Auto-Reply to Your Customers](ai-auto-reply-whatsapp-customers.md)** · Nov 8, 2026\
  Turn your WhatsApp into a customer channel that answers itself: an AI agent replies to common questions from your own knowledge base, hands over to a human when it matters, and only handles what you let it.
- **[10 Prompts to Try Once Your AI Can Read Your WhatsApp](whatsapp-ai-prompts.md)** · Nov 8, 2026\
  Ten copy-and-adapt prompts to get the most from an AI assistant on your WhatsApp: morning digests, replies in your voice, plain-language search, open-loop checks, group summaries, and turning chats into to-dos.
- **[Never Miss an Important WhatsApp Again: AI Summaries & Alerts](never-miss-important-whatsapp.md)** · Nov 8, 2026\
  WhatsApp buries the messages that matter under noise. Here's how to set up an AI that watches your chats and surfaces only what needs you: daily digests, watched contacts and keywords, and the questions aimed at you in busy groups.
- **[I Let AI Triage My WhatsApp for a Week — Here's What It Caught](ai-triage-whatsapp-week.md)** · Nov 8, 2026\
  I connected my personal WhatsApp to an AI assistant for a week and let it read, summarize and draft replies. Here's what it caught — the buried questions, the forgotten follow-ups — what it got wrong, and how to try it yourself.
- **[Personal WhatsApp vs WhatsApp Business API](personal-whatsapp-vs-whatsapp-business-api.md)** · Sep 22, 2026\
  Personal WhatsApp or the WhatsApp Business API for your AI agent? Features, rules, costs and setup compared, with a simple way to choose.
- **[Designing MCP Servers Agents Actually Use](designing-mcp-servers-agents-actually-use.md)** · Sep 11, 2026\
  A builder's field guide to Model Context Protocol servers in 2026: shaping tools as an agent UI, escaping the context tax with code execution, defending against tool poisoning, and living with the new stateless spec.
- **[Scaling AI Agent Fleets with Model Context Protocol](scaling-ai-agent-fleets-with-mcp.md)** · Oct 2, 2024\
  An architectural walkthrough on exposing WhatsApp thread history and tools natively to Claude and custom agent runtimes securely.

## Integrations

- **[Call Customers on WhatsApp from Your Business Number](call-customers-whatsapp-business-number.md)** · Oct 16, 2026\
  Call customers on WhatsApp from your Business number: turn on Calls out, get each customer's permission, and call from Pipedrive. Meta's rules and costs.
- **[Sync WhatsApp with HubSpot and Pipedrive](sync-whatsapp-with-crm-hubspot-pipedrive.md)** · Sep 14, 2026\
  Sync WhatsApp with HubSpot or Pipedrive using WhatsMCP webhooks and the REST API: log every message on the contact and send templates from the CRM.
- **[Set Up WhatsMCP Webhooks for Real-Time WhatsApp](whatsmcp-webhooks-setup.md)** · Sep 11, 2026\
  Push every inbound WhatsApp message to your own HTTPS endpoint the instant it arrives — how to register a WhatsMCP webhook, verify the signature, build a receiver that never loses a message, and three things to build on inbound events.

## Configuration

- **[PJSIP Settings for a WhatsApp SIP Bridge](pjsip-configuration-and-codec-transcoding.md)** · Oct 2, 2026\
  The pjsip.conf settings that matter for the WhatsMCP bridge: G.722/G.711 codec order, endpoint vs trunk, NAT, one call per number, and what doesn't cross.
- **[WhatsApp Message Templates Meta Approves](whatsapp-message-templates-meta-approves.md)** · Sep 25, 2026\
  How WhatsApp Business API templates work: categories, variables, limits, common rejection reasons, 10 examples, and sending them from an AI agent.

## SIP Trunking

- **[Connect Asterisk to WhatsApp with a QR Code](connect-asterisk-to-whatsapp-qr.md)** · Oct 1, 2026\
  Step-by-step: link WhatsApp by QR code, then connect Asterisk PJSIP so WhatsApp calls ring your phones and your users dial WhatsApp numbers.
- **[Bridging WhatsApp and PBX: Low-Latency SIP Trunking Internals](bridging-whatsapp-and-pbx.md)** · Sep 11, 2026\
  A deep technical tour of the real-time transcoding bridge that connects WhatsApp calls to Asterisk and FreeSWITCH: dual-plane signaling, Opus/G.711 transcoding, jitter buffering, PLC, a sub-50 ms media path, and the war stories behind each decision.

## Infrastructure

- **[Per-Account Egress: SOCKS5 & WireGuard for WhatsApp](whatsapp-egress-socks5-wireguard.md)** · Sep 11, 2026\
  Why every WhatsApp number should have its own exit IP, and how to set per-account egress in WhatsMCP — Direct, WireGuard or SOCKS5 — with screenshots and operating tips for keeping a fleet of numbers healthy.
- **[Anti-Block Safeguards: Rate Limiting & Egress IP Rotation](anti-block-safeguards.md)** · Sep 19, 2024\
  An inside look at our proxy layer, fingerprint emulation, and distributed egress management designed to mimic official client traffic profiles.

## Audio Codecs

- **[Rebuilding MLow: WhatsApp's Voice Codec in Pure Go](mlow-codec-pure-go.md)** · Sep 11, 2026\
  How we built a clean-room, pure-Go encoder and decoder for MLow — Meta's low-bitrate codec behind billions of WhatsApp, Messenger and Instagram calls: the hybrid SILK/CELT structure, reverse-engineering it against the live library, and frame-exact validation.

---

These articles are WhatsMCP's own and fall under the same terms as the rest of this
repository — see [Status and licence](../README.md#status-and-licence).
