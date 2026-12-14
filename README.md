# Matthias Lamsfuss

I build AI systems that small companies use in their daily work: agents, the infrastructure they run on, and the web and mobile apps around them. I run [Koios](https://koios-lab.ai) in Munich (Life is a pitch UG) and do some freelance work on agent infrastructure.

Almost all of it lives in private repos. The contribution graph is the honest part, and this page says what's behind it.

## Koios Brain

My main project since summer 2026. [Koios Brain](https://koios-lab.ai) is a company knowledge base that keeps itself current. The team reads and updates it from the Claude or ChatGPT they already use.

- Each company gets a git repo of Markdown pages. Git is the source of truth, Postgres with pgvector is the search index.
- A crew of Claude Code agents runs on a server I operate. They file incoming mail, meeting transcripts and CRM changes into the right page, ask the team about gaps, write digests and audit the pages for contradictions. When an agent isn't sure, it asks instead of guessing.
- An MCP server with a login per team member lets Claude, Claude Code and ChatGPT read and write the brain.
- Connectors keep it in sync with Attio and Notion.

Smaller products run on top of it. Support answers customer mail and WhatsApp and leaves unsure answers for a person. Social plans and publishes posts. Studio makes on-brand images, carousels and short videos. Editor changes a client's website and publishes after a preview. Scout finds the right people at a company and drafts the CRM text.

Five companies run on it today: a VC fund, a family office, a care provider, an aesthetic clinic and an edtech company. At the care provider, monthly posts went from about 3 to about 75 ([case study](https://www.koios-lab.ai/case-studies/care-provider)).

## Client work

| When | Project | What I built |
|------|---------|--------------|
| 2026 | Agent harness (freelance) | For an AI implementation agency in Cologne: a shared harness and reusable parts under their client projects, such as mail ingestion over Microsoft Graph, document parsing, a model gateway, validation and reconciliation steps. |
| 2026 | Shopify translation | Glossary, translation memory and a nightly job for an online shop: about 8,600 products in six languages. [Case study](https://www.koios-lab.ai/case-studies/online-shop-languages) |
| 2026 | [Ästhetik am Isartor](https://aesthetik-am-isartor.de) | WordPress to Next.js rebuild for a Munich clinic, with gift vouchers over Stripe, Doctolib booking, SEO and tracking. |
| 2025– | [Elephant](https://www.elephantcompany.com) | An ICP research agent that scored 2,863 companies and pushed the qualified ones to HubSpot ([case study](https://www.koios-lab.ai/case-studies/icp-research-agent)), the bilingual marketing site (Next.js, Sanity) and a set of internal content tools. |
| 2024– | [District VR](https://store.steampowered.com/app/2732650/District_VR/) | Backend for a VR club simulator on Steam: asset marketplace and audio streaming. Moving it from EC2 to Railway cut hosting from about $400 a month to almost nothing. |

At Koios itself, an [accountant agent](https://www.koios-lab.ai/case-studies/accountant-agent) does my bookkeeping: invoices from four channels, German VAT rules, sevDesk and the bank feed. It only writes drafts, and I approve every booking. Clients get offers, contracts and approvals through the Koios Hub, which I also built.

## Own products

- [Klar](https://www.liveklar.com), an app for quitting cannabis on iOS and Android. I built, designed and marketed it alone. The website shows up in AI answer engines without any ad spend.
- [Seitenwerk](https://seitenwerk.app), websites for tradespeople, sold by phone. Built with a partner: the site, lead research from Google Maps and the tools for our callers.
- [blabladoc](https://blabladoc.de) turns German medical reports into plain language. Names are removed in the browser before the text goes anywhere. Running since 2023.
- Judge Hoot, an AI owl that settles couple arguments. iOS, not released yet.

## Tools I made for myself

- A mail client that replaced Spark: TypeScript and Postgres behind a SwiftUI app, four accounts, 17,000 mails, full-text search in about 35 ms, and a small model that sorts mail by client.
- A meeting recorder for macOS that captures system audio and mic, transcribes with speaker labels, and sends notes to my wiki and tasks to my calendar.
- An English coach that corrects what I type to Claude and drills the mistakes I actually make.

## Stack

Most days: TypeScript, Next.js, Python, Postgres (Supabase), Claude Code, the Claude API and MCP. React Native with Expo for apps, Swift for Mac tools, n8n where a client already runs it.

## Contact

[koios-lab.ai](https://koios-lab.ai) · [LinkedIn](https://www.linkedin.com/in/matthiaslamsfuss/) · hey@lifeisapitch.io
