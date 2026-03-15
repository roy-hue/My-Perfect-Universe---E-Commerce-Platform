# 🌟 My Perfect Universe — AI-Powered E-Commerce Platform

> **An autonomous, self-optimizing e-commerce system engineered with LLM-driven business intelligence,
> real-time Stripe payment infrastructure, and a Level 9-10 cognitive AI evolution engine.**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-6772E5?style=for-the-badge&logo=stripe)](https://stripe.com/)
[![AI Powered](https://img.shields.io/badge/AI-LLM%20Integrated-FF6B6B?style=for-the-badge&logo=openai)](/)
[![Deno](https://img.shields.io/badge/Backend-Deno%20Functions-000000?style=for-the-badge&logo=deno)](https://deno.land/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)

---

## 🎯 What Makes This Unlike Any Competitor

> Most e-commerce platforms are static catalogs with payment buttons.
> **My Perfect Universe is a living, learning, self-improving system.**

| Feature | Traditional E-Commerce | My Perfect Universe |
|---|---|---|
| Product Creation | Manual, human-only | ✅ AI-generated with LLM prompting |
| Business Analytics | Static dashboards | ✅ Real-time AI evolution insights |
| Order Fulfillment | Always manual | ✅ Autonomous at 200-order threshold |
| Revenue Routing | Single account | ✅ Capital vault splitting (configurable %) |
| Strategic Decisions | Human only | ✅ Level 9-10 Cognitive AI recommendations |
| Webhook Processing | Basic | ✅ Real-time Stripe event-driven architecture |

---

## 🧠 Prompt Engineering & AI Skills Demonstrated

> *These skills are directly relevant to roles in AI Product Management, Prompt Engineering,
> LLM Systems Design, and Business Intelligence with AI.*

---

### 🔵 Prompt Engineering

- **Structured prompt design** for AI product concept generation — produces name, tagline, description, problem statement, category, and pricing from a single user prompt

- **Response schema enforcement** — LLM outputs are constrained to typed JSON schemas ensuring reliable, parseable structured data every time

- **Cognitive level framing (Level 9-10)** — prompts are engineered to trigger paradigm-level strategic thinking rather than surface-level recommendations

- **Domain-aware context injection** — prompts include live business data (products, orders, analytics) so the LLM reasons about actual system state, not generic examples

- **Iterative AI output lifecycle** — AI-generated insights move through a status pipeline: `pending → applied → testing → validated → rejected`, enabling human-in-the-loop review

---

### 🟣 System Thinking & Architecture

- **Event-driven architecture** — Stripe webhook events (`payment_intent.succeeded`) autonomously trigger order confirmation, email dispatch, threshold evaluation, and fulfillment API calls

- **Multi-layered state machine** — Orders progress through `pending → confirmed → processing → fulfilled` with payment state tracked independently (`pending / completed / failed`)

- **Autonomous trigger logic** — When a product crosses 200 confirmed orders, the system automatically escalates to an external fulfillment API without human intervention

- **Capital vault routing system** — Payment intents are configured with Stripe `transfer_data` to split revenue to a secondary account at a configurable percentage, mimicking institutional treasury logic

- **Separation of concerns at scale** — Frontend, backend functions, webhook handlers, analytics, AI evolution, and payment config are fully decoupled and independently maintainable

---

### 🟡 Business Intelligence with AI

- **ProductAnalytics entity** tracks `view`, `cart_add`, `purchase`, `feedback`, and `return` events with metadata for downstream aggregation

- **AI Evolution Engine** synthesizes multi-dimensional data (products × orders × analytics) and produces typed strategic recommendations across 5 evolution categories:

  - `product_optimization`

  - `pricing_adjustment`

  - `category_shift`

  - `problem_refinement`

  - `market_insight`

- **Predictive impact scoring** — every AI recommendation includes an `impact_prediction` field forecasting revenue or conversion effect

- **Committed revenue tracking** — distinguishes between confirmed revenue (payment completed) vs. committed revenue (card on file, awaiting charge) — a treasury-level BI metric

- **Threshold proximity alerting** — admin dashboard surfaces products approaching the 200-order autonomous fulfillment trigger, enabling proactive operational decisions

---

## 🏗️ Technical Architecture

---

### Frontend Stack

- **React 18** — component-based SPA architecture

- **TailwindCSS + shadcn/ui** — utility-first design system with accessible Radix UI primitives

- **Framer Motion** — production-grade animation layer

- **TanStack React Query** — server state management with caching, invalidation, and real-time refetch

- **Stripe Elements** — PCI-compliant card input via Stripe.js and React Stripe

- **React Router v6** — client-side routing with layout wrapping

---

### Backend Stack

- **Deno serverless functions** — lightweight, secure, V8-isolated handlers

- **Stripe Node SDK** — payment intent creation, webhook signature verification (`constructEventAsync`)

- **Base44 SDK** — entity CRUD, authentication context, service-role elevation, integration calls

- **Async webhook validation** — Deno's Web Crypto (SubtleCrypto) compatible signature verification

---

### Data Entities

| Entity | Purpose |
|---|---|
| `Product` | Catalog items with AI-generated metadata |
| `Order` | Full order lifecycle with payment state |
| `ProductAnalytics` | Event-level behavioral tracking |
| `PaymentConfig` | Payment provider + vault routing settings |
| `SystemEvolution` | AI insight records with status lifecycle |

---

## 🛒 E-Commerce Features

---

### Customer-Facing

- **Product catalog** with 5 categories: bedroom, organization, tech, wellness, home

- **Category filtering** on products page with animated transitions

- **Detailed product pages** with problem-solution framing, pricing, and status badges

- **Stripe checkout** with full billing details, shipping address capture, and real-time card validation

- **Automated email receipts** triggered by webhook on payment success

- **Order confirmation UI** with success state and return-to-shop flow

---

### Admin-Facing

- **Admin Dashboard** — revenue KPIs, order volumes, AI insight count, threshold alerts

- **Product Manager** — create, edit, and AI-generate products with a single prompt

- **Order Manager** — advance order status, manually trigger confirmation emails, filter by status

- **AI Evolution Engine** — run Level 9-10 analysis, view recommendations, apply or reject with audit trail

- **System Config** — configure Stripe keys, capital vault routing, and autonomous fulfillment settings

---

## 💳 Payment Infrastructure

---

- Real-time **Stripe Payment Intents** with client-side confirmation

- **Webhook-driven order automation** — no polling, pure event-driven

- **Capital vault routing** — configurable percentage split to secondary Stripe account via `transfer_data`

- **Autonomous fulfillment escalation** at configurable order threshold

- **Dual payment state tracking** — `payment_status` (financial) and `status` (operational) tracked independently

---

## 📊 Analytics & BI Capabilities

---

- Per-product event tracking across the full funnel: view → cart → purchase → return

- AI-generated per-datapoint insights stored alongside raw metrics

- Revenue split: **committed** (saved cards) vs. **realized** (processed payments)

- Admin alerting for products approaching operational thresholds

- AI evolution history with cognitive level tagging (`4–10 scale`)

---

## 🔐 Security & Access Control

---

- Role-based access: `admin` vs. `user` enforced on all admin routes and backend functions

- Stripe webhook signature verification on every inbound event

- Service-role elevation only after user authentication is confirmed

- PCI-compliant card handling — card data never touches application servers

---

## 🚀 Skills & Keywords (ATS-Optimized)

> *For recruiters and hiring managers scanning for AI, BI, and systems roles*

`Prompt Engineering` · `LLM Integration` · `Structured Output Design` · `JSON Schema Enforcement`
`Business Intelligence` · `AI-Driven Analytics` · `Event-Driven Architecture` · `Webhook Systems`
`Autonomous Systems Design` · `Revenue Operations` · `System Thinking` · `Cognitive AI Frameworks`
`Stripe API` · `Payment Infrastructure` · `React` · `Deno` · `REST APIs` · `Data Modeling`
`Real-Time Systems` · `Admin Dashboard Design` · `E-Commerce Architecture` · `AI Product Development`
`Full-Stack Development` · `API Integration` · `Serverless Functions` · `Strategic AI Recommendations`

---

## 👤 Author

Built by a systems thinker at the intersection of **AI, business intelligence, and autonomous product architecture**.

> *"Don't build a store. Build a system that learns how to sell."*
