# Hi, I'm Matthias 👋

**📍 Munich | 🤖 AI agents & automation | 🏛️ Founder of [Koios](https://koios-lab.ai)**

[![Website](https://img.shields.io/badge/koios--lab.ai-191919?style=for-the-badge)](https://koios-lab.ai) [![Case Studies](https://img.shields.io/badge/Case_Studies-D97757?style=for-the-badge)](https://www.koios-lab.ai/case-studies) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/matthiaslamsfuss/)

I run **Koios**, an AI lab under Life is a pitch UG. We build agents, automations and production web/mobile apps for German startups and SMEs, ship our own products, and I freelance on agent infrastructure for other AI teams.

## 🧠 Now: Koios Brain

My main build since summer 2026. **[Koios Brain](https://koios-lab.ai)** is a company knowledge base that keeps itself current. Teams read and update it from the Claude or ChatGPT they already use. **Live for 5 companies**: a VC fund, a family office, a care provider, an aesthetic clinic and an edtech company.

```
   mail / transcripts / CRM / Notion
                   |
                   v
   +-------------------------------+
   |   Claude Code agent crew      |  files, asks, digests, audits
   +---------------+---------------+
                   |
                   v
   +-------------------------------+
   |  git repo per company (pages) | --> Postgres + pgvector
   +---------------+---------------+
                   |  MCP
                   v
    Claude / Claude Code / ChatGPT
```

- 📚 **One git repo per company** as the source of truth, Postgres + pgvector as the search index
- 🤖 **Agent crew** on Claude Code: files mail, meeting transcripts and CRM changes into the right page, asks the team about gaps, writes digests and audits for contradictions. Unsure means a question, never a guess
- 🔌 **MCP connector** with a login per team member: Claude, Claude Code and ChatGPT read and write the brain
- 🔄 **Connectors** keep it in sync with Attio and Notion

The suite on top of the brain:

- 💬 **[Support](https://www.koios-lab.ai/agents/support)**: answers customer mail and WhatsApp; unsure answers wait for a person
- 📣 **[Social](https://www.koios-lab.ai/agents/social-media)**: plans, writes and publishes posts. At a care provider, posts went from ~3 to ~75 a month ([case study](https://www.koios-lab.ai/case-studies/care-provider))
- 🎨 **[Studio](https://www.koios-lab.ai/agents/studio)**: on-brand images, carousels and short videos
- ✏️ **[Editor](https://www.koios-lab.ai/agents/website)**: changes a client's website and publishes after a preview
- 🎯 **[Scout](https://www.koios-lab.ai/agents/outreach)**: finds the right people at a company and drafts the CRM text

## Stack

**🤖 AI & Agents**<br>
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude_API-191919?logo=anthropic&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-191919) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33) ![Whisper](https://img.shields.io/badge/Whisper-412991)

**🌐 Web**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white) ![Sanity](https://img.shields.io/badge/Sanity-F03E2F?logo=sanity&logoColor=white) ![next-intl](https://img.shields.io/badge/next--intl-0B0D0E) ![Shopify](https://img.shields.io/badge/Shopify-7AB55C?logo=shopify&logoColor=white)

**📱 Mobile & Desktop**<br>
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white) ![Skia](https://img.shields.io/badge/Skia-EF4444) ![Reanimated](https://img.shields.io/badge/Reanimated-6B52AE) ![RevenueCat](https://img.shields.io/badge/RevenueCat-F2545B) ![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?logo=swift&logoColor=white)

**🗄️ Backend & Data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**☁️ Cloud & Business**<br>
![AWS S3](https://img.shields.io/badge/AWS_S3-232F3E) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white) ![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white) ![Attio](https://img.shields.io/badge/Attio-0B0D0E) ![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white) ![PostHog](https://img.shields.io/badge/PostHog-1D4AFF?logo=posthog&logoColor=white) ![sevDesk](https://img.shields.io/badge/sevDesk-E30613)

## 🏛️ Koios: Agency

- 🏛️ **[Koios Hub](https://koios-lab.ai)**: client platform with per-client portals for offers + e-sign, contracts, approval queues, reports and each client's brain
- 📒 **[Accountant Agent](https://www.koios-lab.ai/case-studies/accountant-agent)**: German bookkeeping on Claude Code. Invoices from 4 channels, 10 VAT treatments, sevDesk + bank-feed reconciliation. It only writes drafts; a person approves every booking

## 💼 Client Work

- 🧩 **Agent infrastructure** (freelance, since Sept 2026): for an AI implementation agency in Cologne, a shared agent harness and reusable parts under their client projects: Microsoft Graph mail ingestion, document parsing, a model gateway, validation and reconciliation steps
- 🛍️ **Shopify translation pipeline**: approved glossary, translation memory and a nightly job. ~8,600 products in 6 languages, ~40 new products a day ([case study](https://www.koios-lab.ai/case-studies/online-shop-languages))
- 🐘 **[Elephant](https://www.elephantcompany.com)**: bilingual marketing site (Next.js 16, Sanity), internal content tools, and **Company Inspector**, an ICP research agent that analyzed 2,863 companies, qualified 1,329 and syncs them to HubSpot ([case study](https://www.koios-lab.ai/case-studies/icp-research-agent))
- 🎧 **[District VR](https://store.steampowered.com/app/2732650/District_VR/)**: backend for a VR DJ/club simulator on Steam, including an asset marketplace and audio streaming. Moving it from EC2 to Railway took hosting from ~$400/mo to ~$0
- 🏥 **[Ästhetik am Isartor](https://aesthetik-am-isartor.de)**: full rebuild and WordPress → Next.js migration for a Munich clinic, with Stripe gift vouchers, Doctolib booking and SEO

## 🚀 Own Products

- 🌿 **[Klar](https://www.liveklar.com)**: cannabis-recovery app for iOS and Android ([App Store](https://apps.apple.com/de/app/klar-quit-weed-now/id6757316657)). Built, designed and marketed solo; the site ranks in AI answer engines with zero ad spend
- 🔨 **[Seitenwerk](https://seitenwerk.app)**: websites for tradespeople, sold by phone. Built with a partner: the site, lead research from Google Maps and the caller tools
- 🩺 **[blabladoc](https://blabladoc.de)**: turns German medical reports into plain language, with client-side anonymization for GDPR
- 🦉 **Judge Hoot**: AI owl judge that settles couple fights. iOS app with Claude-powered verdicts and transparent Skia mascot animations, launching soon

## 🛠️ Built for Myself

- ✉️ **MailClient**: my own mail client (TypeScript, Postgres, SwiftUI) that replaced Spark. 4 accounts, 17k mails, full-text search in ~35 ms, a small model sorts mail by client
- 🎙️ **Meeting Assistant**: macOS recorder for system audio + mic, transcripts with speaker labels, notes into my wiki and tasks onto my calendar

## Work With Me

Need agents, automation or an app shipped? → **[koios-lab.ai](https://koios-lab.ai)** · [LinkedIn](https://www.linkedin.com/in/matthiaslamsfuss/) · hey@lifeisapitch.io

```
 ,_,
(O,O)   most of my work lives in private client repos.
(   )   the contribution graph is the honest part.
-"-"-
```
