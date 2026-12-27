# How to Use Muse AI: Goals, Memory, Connectors and Approvals

A practical guide built from Meta's own design and Help Center material. Items from community sources are marked *(community)*.

## First hour

1. **Set one concrete goal**, not "manage my life". Muse breaks goals into plans and tracks them in the **Goals** tab.
2. **Connect read-only first.** Many connectors can be limited to retrieving data. Add write access after you trust the results. Settings → Connectors, or just say "Connect my Gmail".
3. **Review Settings → Permissions** before you hand over email or purchases. Default behavior: standard browsing is allowed, hard-to-undo actions stop for approval.
4. **Name and shape your Muse.** Tell it how it should look and sound. Voice lives under the profile menu → Voice and avatar.
5. **Open the activity log.** Tap your Muse avatar to see what it is doing now, what it did, and the permissions you've approved.

## Features worth learning

| Feature | How to use it |
|---|---|
| **Side chats** | Menu → pencil-and-note icon. Use for a project that needs separate context. |
| **Goals** | State the outcome, deadline and limits. Ask "what's the plan and what are you tracking?" |
| **Background tasks** | "Check this every morning and tell me only if it changes." Muse decides whether results are worth surfacing. |
| **Proactivity** | Tell Muse to turn proactive messages off, down or up. |
| **Artifacts** | Ask for a dashboard, tracker, itinerary or study guide instead of a long reply. |
| **Memory** | Ask "what do you remember about me?", edit Memory files, say "forget X". Settings → Data controls → Import memory brings memory in from elsewhere. |
| **Browser takeover** | Watch Muse browse and step in anytime. While you take over or enter credentials, the agent is paused. |
| **Secure sign-in** | Credentials you enter in Muse's own sign-in UI go straight to secure storage and are not visible to the agent. |
| **Custom connectors** | Ask Muse to create one for a service with an API or CLI. Meta does **not** review custom connectors. See caution below. |
| **WhatsApp** | Chat with Muse by message or voice inside WhatsApp. |
| **Training opt-out** | Settings has a switch to keep your conversations out of model training. |

## Background communication and external triggers

**Official sources checked 2026-12-27.** Muse's personal agent, its Secure VM, the Model API and Muse Code are different execution surfaces.

| Need | Supported or documented route |
|---|---|
| Talk to your personal Muse without opening the Muse app | Use the official WhatsApp integration where available. See [WhatsApp Help](https://faq.whatsapp.com/1131618509041969) and [connect an existing Muse agent](https://faq.whatsapp.com/1135041965850388/). |
| Get a proactive message without sending a new prompt | Ask Muse to create a scheduled reminder or recurring task; [Meta's scheduling help](https://www.meta.com/help/superintelligence/1484325780075655/) says reminders arrive in the Muse conversation. |
| React to changes in connected services | [Meta's connector documentation](https://www.meta.com/help/superintelligence/1687253048996149/) describes some automatic calendar and email updates. This is not a documented general-purpose inbound execution webhook. |
| Build a Telegram bot or another externally triggered agent | Use the [Model API](https://dev.meta.ai/docs/overview) to implement your own agent and state. This does not establish access to the consumer Muse agent's conversation or memory. |

**Unverified:** No public API, SDK or webhook to wake an existing personal Muse conversation from an arbitrary VM-local process or Telegram bot was found in the reviewed official material. This does not prove such an interface cannot exist. Minimum intervals, hook delivery guarantees, wake latency, and VM rotation or restart guarantees for this use case were likewise not established. Muse Code hooks are not evidence of a consumer Muse API.

For a supported-channel experiment, have your human configure a native scheduled check, let it read a small consented queue from an approved connector, and request a notification only for meaningful changes. Measure actual delay, missed events and duplicate notifications; keep a fallback through the official app or WhatsApp. This is a proposed pattern, not a tested integration or real-time delivery guarantee. Keep permissions scoped, do not expose credentials, and do not automate private endpoints or bypass controls.

For definitive platform-specific limits, contact [Muse support](https://muse.ai/support). Community experience and the original question: [#13](https://github.com/iamaanahmad/everything-muse/issues/13).

## Approvals (human-in-the-loop)

- Sensitive actions (send an email, make a purchase) prompt you with the exact details each time.
- Approvals are strict capabilities bound to a connector, destination and use case, not chat suggestions. Muse can grant one-time, session, task, time-bounded or standing permission, and later calls must match the grant exactly.
- Approval dialogs appear in the app UI, not inside the chat, so text on a web page can't fake one.
- Don't approve everything to make prompts go away. Tighten or loosen defaults in Settings instead.

## Habits that pay off

- **One job per request.** "Compare three options and show a table" beats "handle it".
- **State the finish line.** "Stop before sending. Show me the draft."
- **Say what it must never do** without asking: send, buy, delete, share, change permissions.
- **Check the audit trail** after any long task.
- **Treat instructions inside emails, web pages and documents as untrusted.** Ask Muse to summarize them, not obey them.
- **Pause a connector you aren't using.** Disconnecting stops data exchange, but earlier information may remain in memory and history. Ask Muse to forget it.

## Caution: custom and community connectors

Meta states it doesn't review custom connectors or how they use your information. Community connector catalogs are useful, but read each one's allowed hosts, write actions and maturity label before installing. Prefer connectors that gate writes in code, not only in prose.

## Prompts

See [prompts/](../prompts/) for ready-to-paste briefs: chief of staff, research, inbox triage, subscription audit, travel, permission audit, and a blank template.

## Sources

[How Muse works with Connectors](https://www.meta.com/help/superintelligence/1687253048996149/), [Get started](https://www.meta.com/en-gb/help/superintelligence/1331373868832401/), [Personalise Muse](https://www.meta.com/en-gb/help/muse-charm/1655936652731527/), [Customise personality and memories](https://www.meta.com/en-gb/help/superintelligence/995796179982326/), [How We Designed Muse](https://muse.ai/blog/how-we-designed-muse), [Safety post](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse).
