# Templates as Tools: How AI Agents Work Within WhatsApp Business

**WhatsMCP Engineering** · Dec 13, 2026 · 11 min read · AI Agents

> Originally published at [whatsmcp.com/blog/templates-as-tools-ai-agents-whatsapp-business](https://whatsmcp.com/blog/templates-as-tools-ai-agents-whatsapp-business).

![An AI agent sending an approved WhatsApp Business template with variable slots and quick-reply buttons](images/templates-as-tools-ai-agents-whatsapp-business/templates_as_tools_cover_df81ca03d5.png)

Ask a business what they want from WhatsApp and the answer is usually some version of the same thing: let a bot handle the easy messages, and bring in a human only when it matters. It sounds simple. Then you connect a WhatsApp Business number, point an AI agent at it, and discover that WhatsApp Business is not a chat box — it is a messaging platform with rules. There is a clock on every conversation. You cannot message whoever you like, whenever you like. And the richest, most useful messages — the confirmations, the reminders, the ones with buttons — have to be approved by Meta in advance.

An AI agent that only knows how to type sentences will hit every one of those walls. The agent that actually works is the one you have given **tools**: a way to send an approved template, a way to offer buttons, a way to hand off to a human. This post is about those rules, those tools, and the one practical detail that decides whether any of it works in production.

## The rules of the room

Before an agent can be useful on WhatsApp, it has to live inside three constraints that simply do not exist on a website chat widget or in email.

### A 24-hour window

Every conversation runs on a clock. When a customer messages you — or calls, or taps through from an ad or your Facebook or Instagram page — a 24-hour *customer service window* opens. Inside it, you can reply with almost anything: plain text, images, documents, interactive buttons, lists, even Flows. No pre-approval, no ceremony. You just answer.

Each new inbound message from the customer resets the clock to a fresh 24 hours. But the moment the window closes, free-form messaging stops. You can no longer send "just a quick follow-up." The only thing you are allowed to send is an approved template — more on those shortly. And here is the subtle point that trips up a lot of automations: sending a template does **not** reopen the window. It is the customer's *reply* to that template that starts a new 24 hours. The template is a knock on the door; the customer still has to answer it.

(Conversations that begin from a click-to-WhatsApp ad or a page button get a longer 72-hour "free entry point" window, as long as you respond within the first day.)

### Opt-in

You cannot message people who did not ask to hear from you. WhatsApp requires an explicit opt-in before you send template messages — captured somewhere the customer clearly agreed: a checkbox at checkout, a keyword reply, a form. This is not just policy theatre. WhatsApp watches how people react to your messages and assigns your number a quality rating. Send templates nobody wanted and you get blocked and reported, your rating falls, and your daily messaging limit shrinks. Respect opt-in and the platform rewards you with higher limits over time.

### Approved templates

Outside the window — and for anything you *start* rather than *reply to* — WhatsApp only lets you send **message templates** that Meta has reviewed in advance. Templates come in three categories, and the one you pick matters:

- **Utility** — transactional messages tied to something the customer did or expects: order updates, appointment reminders, delivery notifications, receipts.
- **Marketing** — promotions, offers, announcements, re-engagement. These are paced most conservatively and are the most sensitive to your quality rating.
- **Authentication** — one-time passcodes and verification.

Meta bills template messages per message, and the price depends on the category and the recipient's country. What counts as billable has shifted over the last couple of years — WhatsApp moved from conversation-based to per-message pricing in 2025 and has kept tightening it since — so it is worth checking Meta's current pricing for the countries you message. It is also why WhatsMCP prices in three honest parts — your plan, Meta's per-message cost, and your own model usage — rather than hiding them inside one mystery number.

## What a template actually is

A template is not a canned paragraph. It is a small structured document:

- An optional **header** — a line of text, or an image, video, or document.
- A **body** with numbered variable slots like `{{1}}` and `{{2}}` that you fill in at send time: *"Hi {{1}}, your booking for {{2}} is confirmed."*
- An optional **footer** — a line of fine print.
- Up to a few **buttons**: quick replies the customer taps instead of typing, a link button, a call button, or a copy-code button.

You design the template once, submit it, and Meta approves (or rejects) the *shape* of it. After that you can send it thousands of times, changing only the variables. That is the trade: you give up spontaneity outside the window, and in return you get a message that is pre-cleared, consistent, on-brand, and able to carry buttons a plain text message never could.

Hold on to that word — **buttons** — because it is where the AI part gets interesting.

## Enter the AI agent

WhatsMCP's AI agent is an auto-responder that lives on your WhatsApp line. It reads the conversation, decides what to say, and replies — grounded in your knowledge base, running on your *own* model-provider key (your conversations go through your account, not a shared one), and handing off to a human whenever it should. For a huge share of inbound messages — "what are your hours," "do you deliver to X," "how do I reschedule" — that is exactly what you want.

The basic version of such an agent does one thing: it writes text. And inside the 24-hour window, for simple questions and answers, that is genuinely fine. But notice everything it *cannot* do. It cannot send your approved "order confirmed" template. It cannot offer the customer three buttons to choose from. It cannot re-engage someone after the window has closed. The moment the job needs anything richer than a sentence, a text-only agent is stuck describing what it would like to happen instead of making it happen.

The fix is to stop thinking of the agent as something that *writes*, and start thinking of it as something that *acts*.

## Why free text is not enough: tools

Modern language models can do more than produce prose. Given a set of **tools** — named actions with defined inputs — a capable model can choose to *call* one, filling in the arguments, instead of replying with text. This is usually called function calling, and it is the mechanism that turns a chatbot into an agent. Rather than writing "I'll send you the confirmation," the model emits a structured instruction: *call `send_template` with this template, this language, these variables.* The system carries it out.

WhatsMCP gives the agent a small, deliberate toolbox, built around WhatsApp's rules:

- **`send_template`** — send one of your approved templates.
- **`reply_with_buttons`** — reply with tappable quick-reply buttons.
- **`handoff_to_human`** — escalate the conversation to a person.
- **knowledge search** — pull the right facts from your knowledge base before answering.

Each tool maps to something WhatsApp actually supports, with the platform's constraints baked in. The agent does not get a generic "send any message to anyone" button. It gets exactly the moves that are legal in the room it is standing in.

## Templates as a tool: `send_template`

Here is the one that changes what the agent can do. When you turn it on, the agent is shown the list of templates **approved on your account** — their names, their languages, and how many variables each one needs. When a reply calls for one, the model picks the right template, fills in the variables from the conversation, and calls `send_template`. WhatsMCP sends it through exactly the same approved path a human would use from the composer, and it lands in the thread as a proper template — buttons, header, and all.

A few things are true by design:

- It is **off by default**, and you enable it per agent. An agent does not start firing templates until you decide it should.
- It is **WhatsApp Business only** — the tool appears only on Cloud API / WhatsApp Business lines, because that is the only place templates exist.
- It is **offered only when you actually have approved templates.** No templates, no tool.
- The agent can only send templates **you** had approved. It fills in the blanks; it cannot invent a template or send unapproved content. The guardrails are Meta's and yours — never the model's to override.

That last point is worth sitting with. The agent's freedom is bounded by your approved library. You curate the set of things it is allowed to say in this structured form; the model's job is only to pick the right one and fill it in correctly.

## Buttons as a tool: `reply_with_buttons`

The quieter sibling of `send_template`. Inside the window, the agent can reply with a handful of quick-reply buttons instead of a wall of text — "Track my order," "Talk to a human," "Something else." The customer taps; the agent reads the tap as cleanly as if they had typed it out. Buttons turn a vague, open-ended "how can I help?" into a guided path, which is faster for the customer and far easier for an agent to handle reliably. For menus, triage, and yes-or-no decisions, buttons beat free text almost every time.

## The catch nobody mentions: the model has to actually call the tool

This is the part that separates a demo from a deployment, and it is the detail we learned to put front and centre in the product.

Tool use is a **model capability**. Giving the agent a `send_template` tool does not guarantee it gets used — the model still has to *decide* to call it. And here is the trap: smaller, faster, cheaper models are noticeably worse at this. Handed the same conversation and the same tools, a small model will very often do the human-looking thing — write a friendly sentence like "Great, I'll get that confirmation over to you!" — and never make the tool call. The customer gets a chatty reply and no template. Nothing errors. It just quietly does not work.

Swap in a more capable model, with the *exact same* prompt and templates, and the behaviour flips: it makes the call, the template goes out, the buttons appear. The only thing that changed was the model's willingness and ability to use its tools.

So the practical rule is simple:

> If templates or buttons are not firing, suspect the model before anything else.

For agents that need to send templates or offer buttons, choose a capable model — on Anthropic keys, that means Claude Sonnet rather than the smaller, faster Haiku. You can happily run a small model for pure text questions and answers, where cost matters most; just know that the richer the actions you expect, the more model capability you need behind them. WhatsMCP now surfaces this as a tip right in the agent's model settings, because "my agent won't send the template" turns out, nine times in ten, to be "my agent is on too small a model."

## A worked example

Put the pieces together and watch a single conversation move through all of them.

It is Tuesday evening. A customer messages your clinic: *"Hi, can I move my Thursday appointment?"* Their message opens the 24-hour window, so the agent can speak freely. It searches your knowledge base, sees Thursday's open slots, and replies with `reply_with_buttons`:

> *"Of course — here are Thursday's open times. Which works best?"*
> **[ 10:00 ]  [ 14:30 ]  [ 16:15 ]**

The customer taps **14:30**. The agent reads the tap, updates the booking, and now needs to send a formal confirmation — the kind of message you want pre-approved and on-brand. It calls `send_template` with your approved `appointment_confirmation` template, filling in the variables: the customer's name, the new time. The template lands with a tidy header, the details, and two buttons: **Add to calendar** and **Need to change again?**

The customer is happy and does not reply. Two days later the 24-hour window is long closed — but because appointment reminders are a legitimate utility use case and the customer opted in, the agent can still reach them: it sends your approved `appointment_reminder` template that morning. If the customer taps **Need to change again?**, that tap reopens the window, and the agent is back to free-form conversation — or hands off to your front desk with `handoff_to_human` if the request gets complicated.

No step in that flow is possible for a text-only bot. Every rich moment — the buttons, the confirmation, the out-of-window reminder — is a tool call, made by a model capable enough to make it.

## Best practices

A short, hard-won list.

- **Keep a tight, well-named template library.** The agent picks templates by what they are called and what they contain. `order_shipped` and `appointment_reminder` are easy for a model to choose correctly; `template_7_final_v2` is not. Clear names are a form of prompt engineering.
- **Design clean variable slots.** Fewer variables, each with an obvious meaning, means fewer ways for the agent to fill one in wrong.
- **Prefer utility over marketing where it is honest to.** Utility templates are paced more generously and sit better with the quality rating. Do not dress marketing up as utility — Meta re-categorises it and it costs you trust — but do use utility for the genuinely transactional messages.
- **Guard your opt-in and your quality rating.** The agent is only as welcome as your number is. Send messages people want, honour opt-outs, and your messaging limits grow instead of shrink.
- **Match the model to the job.** A capable model for agents that send templates and buttons; a smaller one is fine for plain questions and answers.
- **Keep a human reachable.** `handoff_to_human` is not a failure state — it is the feature that makes customers trust the automation. Make the path to a person obvious.
- **Test in the console.** Try the agent against real-looking messages before it goes live, and watch whether the template actually sends — not just whether the agent *says* it will.

## Turning it on

In the WhatsMCP console, open your agent's **Instructions & model** settings. Three things make templates work:

1. The agent is on a **WhatsApp Business** line.
2. You have at least one **approved template** on that account.
3. You have enabled the **Templates** tool for the agent — and picked a **capable model**, so the tool actually fires.

That is it. The agent keeps handling the easy text on its own, and now, when the moment calls for something approved and structured, it has the tool to do it — and the judgment, if you have given it a capable enough model, to reach for it.

## The shape of good WhatsApp automation

WhatsApp Business rewards the businesses that treat it as what it is: a permissioned, structured, human channel with a clock running. The automations that thrive are not the ones that try to turn it back into an unlimited chat box — they are the ones that give an AI agent the right tools for the room: approved templates for structured and out-of-window messages, buttons for guided replies, a clean handoff to a human, and a model capable enough to use all three. Get that right and the agent fades into the background, doing the obvious work instantly and correctly, and leaving your people free for the conversations that actually need them.

---

[← All articles](README.md) · [Read it on whatsmcp.com](https://whatsmcp.com/blog/templates-as-tools-ai-agents-whatsapp-business)
