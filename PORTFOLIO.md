# Portfolio

Selected work from 12+ years of building web and mobile products, newest first. The full interactive version, with system diagrams and screenshots, is at **[fajrullah.com](https://www.fajrullah.com)**.

> Some projects are client or employer work under confidentiality, so I show the product and my part in it, not its code.

**Contents**

- [AI project: Crowdify](#crowdify)
- [MyRepublic (2024 – present)](#myrepublic-2024--present): Mobile App · Consumer Order Portal · SMB Order Portal · Cashback & Rewards · Rewards Portal · Promo Codes · MyAccount · MyDealers
- [Slash Digital (2022 – 2023)](#slash-digital-2022--2023): Online Pajak · Gauld.com · AAQUA
- [Vouch (2022)](#vouch-chatbot): Vouch ChatBot
- [Freelance (2023 – 2024)](#freelance-2023--2024): Hitachi Games (Eco Heroes) · Crypto Token Management
- [WhatsHalal (2020 – 2022)](#whatshalal-2020--2022): ATeMS · OurPasar
- [Al-Qolam (2018 – 2020)](#al-qolam-2018--2020): Smart Hafiz Dashboard · Reseller E-Commerce · After Sales Service
- [Lintasarta (2017 – 2018)](#notification-system-for-noc-applications): NOC Notification System

---

## Crowdify

**AI project · F&B · Since Aug 2026 · Beta users on a live server** · [crowdify.id](https://crowdify.id)

`TypeScript` `Next.js 15` `React 19` `Express 5` `PostgreSQL` `Zod` `OpenRouter/OpenAI` `Meta Graph API` `Vitest` `Docker` `GitLab CI/CD`

A multi-tenant web app for food and beverage businesses. It collects customer comments from Instagram and Facebook (TikTok, YouTube and Threads connectors are also built), sorts them with a rule-based classifier, routes them to the right team and turns them into tickets.

**What I did**
- Built the pipeline from messages on five social platforms to tickets: rule-based classifier, routing by category, multi-tenant.
- Added four LLM features (reply drafts, captions, ideas, posting schedule) with schema-validated output, timeouts, per-tenant caching and fallbacks.
- Integrated an external AI service (Python, FastAPI) behind feature flags, with a generated API client and a CI contract check.
- Wrote labelled test sets and measured the AI service's results on risk flags and root-cause analysis.

**Skills it shows:** LLMs in an application · unreliable model output (every response checked against a zod schema) · event-driven pipeline (signed webhooks) · evaluation (labelled test sets, 22 classifier tests) · testing (about 148 test files, tenant isolation).

---

## MyRepublic (2024 – present)

Senior Software Engineer. Built 10+ features across the Order Portal, Self-Service portal and mobile apps, and moved the front end through 3 platform migrations over 2 years.

### MyRepublic Mobile App

`React Native` `Redux` `TypeScript` `React Query` `Orval` · [App Store](https://apps.apple.com/app/myrepublic/id1335560926) · [Google Play](https://play.google.com/store/apps/details?id=net.myrepublic.android)

- **Problem:** Customers manage mobile and broadband in one app. A failed or slow API call could leave them on a blank screen, and roaming offers and upgrades differ per plan.
- **What I did:** Built the React Native screens on Redux and React Query, added retries and error boundaries on core flows, loaders and fallbacks for missing data, and filters that show only the options a user is eligible for.
- **Result:** A failing request now shows a recoverable error, not a blank screen. Released on the App Store and Google Play with QA testing and crash monitoring.

### Consumer Order Portal

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval` · [Try the ordering experience](https://order.mobile.myrepublic.net/order)

- **Problem:** Consumers ordering a mobile plan had to mix plans, speeds and add-ons, and complex forms with unclear steps led to abandoned carts.
- **What I did:** Built a guided, step-by-step order flow in Next.js: a plan configurator (React Hook Form), live address and availability checks with retries, prices that update per option, and promo codes.
- **Result:** Sign-up became **3 minutes faster per step** and Order Portal purchases rose **up to 1.5x**.

### SMB Order Portal

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval` · [Try the SMB order flow](https://order.mobile.myrepublic.net/smb)

- **Problem:** Small businesses order mobile plans and business services (accounting, marketing, IT) in one place, but each service had its own fields and rules, sign-ups needed business registration checks, and bundles created edge cases in order logic.
- **What I did:** Built a form renderer driven by product metadata, so the flow adapts to each product type; automatic business registration checks through business registries; and a rules-based bundling engine for dependencies, availability and price.
- **Result:** SMBs order telecom and business services in one guided flow, with business details checked automatically. Tested in UAT with real SMB users.

### Integrated Cashback & Rewards Feature

`TypeScript` `React Native` `Redux` `React Query` `Orval`

- **Problem:** App users earn cashback from partner merchants, claimed 4 ways (QR code, barcode, affiliate link, promo code), each with its own input. Rewards come from an external partner whose outages could break a claim.
- **What I did:** Built one dynamic claim form for all 4 claim types with built-in validation, and an API layer (React Query and middleware) with retries, fallbacks and structured errors for the partner.
- **Result:** Users claim cashback 4 ways from one form and see reward status live; claims keep working through partner outages.

### Rewards Portal

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval`

- **Problem:** Guests and logged-in customers must see different rewards, and the portal must never offer a reward that is expired or fully claimed.
- **What I did:** Built the portal in Next.js with OTP login (phone number and one-time code, resend cooldown) and server-side eligibility checks that show or hide each reward. React Query keeps reward limits in sync with the backend.
- **Result:** Guests browse public rewards; customers log in by OTP, claim a voucher in one click and track claim status.

### Promo Code Integration

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval`

- **Problem:** Promo codes had to behave the same on product, cart and checkout pages for 3 segments (consumer, dealer, SMB), and a slow or failing validation API could block a valid code.
- **What I did:** Built one shared promo handler with segment rules and central validation. A slow API shows temporary states and inline errors instead of blocking; campaign rules are set by config toggles.
- **Result:** One promo feature serves consumer, dealer and SMB ordering, with manual and auto-apply. New campaign rules (SKUs, user types, time windows) need no code change.

### Self-Service Customer Portal (MyAccount)

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval`

- **Problem:** Customers manage broadband and mobile here, but backend APIs sometimes failed or sent inconsistent data, and one failed call could stop a plan upgrade or add-on purchase.
- **What I did:** Added error boundaries, fallbacks, skeleton loaders and retries on key pages, safe defaults in Redux for missing fields, and date and eligibility checks so only valid offers show.
- **Result:** Customers can still upgrade plans and buy add-ons when one API fails. In one portal they view and pay bills, buy roaming, track usage and raise support tickets.

### Self-Service Dealer Portal (MyDealers)

`TypeScript` `React` `Redux` `Next.js` `React Query` `Orval`

- **Problem:** Dealers buy broadband and mobile plans like customers but need their own delivery and order handling. A failed request could cost a dealer the order in progress.
- **What I did:** Built the portal from modular components with dealer-specific delivery, error boundaries and retries that keep the order when a request fails, and date-based checks so only valid plans and promos show.
- **Result:** Dealers recover from failed requests without losing the order, see live prices and promos, and track orders and delivery, on desktop and mobile.

---

## Slash Digital (2022 – 2023)

Senior Full-Stack Developer on client projects across fintech, social media and trading. Shipped 3 products, including a trading platform for a new company in 3 months and a full product rebrand in under 1 month.

### Online Pajak Platform

`TypeScript` `Vue.js` `React` `Node.js` `MongoDB` `PostgreSQL` `Java` `RabbitMQ` `Kong` · [online-pajak.com](https://online-pajak.com/) · [Screenshots](op/WORKS.md)

- **Problem:** Individuals and businesses file their taxes here. Every calculation must be correct, tax data must be stored securely, and users must be reminded before deadlines without slowing the platform.
- **What I did:** Built automated tax calculations and form generation with validation checks and encrypted storage (Java Spring, PostgreSQL), and a notification service (Node.js, WebSockets) for deadlines and payment reminders.
- **Result:** Users file on web and mobile, get deadline, payment and status reminders, and track their tax in real time.

### Gauld.com

`TypeScript` `React` `Redux` `Node.js` `NestJS` `GraphQL` `WebSocket` · [gauld.com](https://gauld.com/) · [Architecture](chrysaule/architecture-design.png)

- **Problem:** Gauld.com lets people invest in physical gold and cash in one place. Trades and portfolio values must update in real time, and financial data must stay secure.
- **What I did:** Built both sides: the React front end and the NestJS GraphQL API, which fetches only the data each screen needs. Secured it with JWT, role-based access and NestJS guards and validation pipes.
- **Result:** Gold and cash trading, a portfolio with real-time updates and performance dashboards, on desktop, tablet and mobile. **Shipped in 3 months** for a new company.

### AAQUA

`Java` `Spring Boot` `Netflix DGS (GraphQL)` `DynamoDB` `AWS Cognito` `Cucumber` `Docker` · [Architecture](aaqua/architecture-design.png)

- **Problem:** AAQUA connects people through interest groups (Music, Arts, Games, Interests, Community). Large groups have many users active at once, users must sign in securely, and frequent updates must not break the platform.
- **What I did:** Built Java Spring Boot microservices with a GraphQL API (Netflix DGS) and DynamoDB, AWS Cognito for sign-in, and a Cucumber end-to-end test suite.
- **Result:** Deployed on AWS: users create groups and share content in the five categories, and automated end-to-end tests catch bugs early as features ship.

---

## Vouch ChatBot

**Senior Software Engineer · 2022 · mentored 2 junior engineers**

`TypeScript` `Vue.js` `React` `Node.js` `Express` `MongoDB` `WebSocket` `Jenkins` · [Website](https://www.vouch-technologies.com/en/) · [Product video](https://www.youtube.com/watch?v=Uv7L56E1TVg)

- **Problem:** Hotel guests phoned staff for routine requests such as food, drinks and room service, including outside business hours, and many guests chat at the same time.
- **What I did:** Built AI chatbots (Vue.js) into the hotels' guest-service app and a LiveChat helpdesk (React) that hands a guest from the bot to a person instantly, keeping the same session. Added multi-branch support for hotels with several properties.
- **Result:** Food and drink calls fell by **70%** and **92%** of room service orders were automated. I changed a critical legacy codebase with zero customer disruption.

---

## Freelance (2023 – 2024)

### Hitachi Games (Eco Heroes)

**Full-Stack Developer · built in 3 months**

`TypeScript` `React` `Redux` `Framer Motion` `Lottie` `Supabase` · [Play Eco Heroes](https://www.hitachi.asia/ecoheros/) · [Screenshots](hitachi/WORKS.md) · [Architecture](hitachi/architecture-design.png)

- **Problem:** An educational game about the environment that works on web, mobile and tablet, with smooth animations that don't slow the game, and real-time multiplayer.
- **What I did:** Built it in React and TypeScript, with Framer Motion and Lottie for light animations and Supabase for real-time data, sign-in and progress. Rewards, avatars and leaderboards reward eco-friendly actions.
- **Result:** Live, from one codebase for web, mobile and tablet.

### Crypto Token Management & Market Monitoring

**Full-Stack Developer · 2024 · built in 3 months**

`React` `Node.js` `WebSocket` `D3.js`

- **Problem:** Tokens trade on several exchanges. Order book and market maker volume data arrive in real time and had to render without lag, and users needed to know when a price or volume crossed a threshold.
- **What I did:** Built a React dashboard fed by WebSocket connections from a Node.js backend, D3.js charts and heatmaps for volume moves, a transaction mindmap, and threshold alerts over SMS and Telegram.
- **Result:** Live order books, volume tracking and token transactions in one dashboard, with SMS and Telegram alerts.

---

## WhatsHalal (2020 – 2022)

Lead Software Engineer, leading a team of 5 engineers. Set up code review and release processes, and ran the platform in production on AWS (EC2, S3): releases, backups and monitoring.

### WhatsHalal ATeMS

**Shipped in 12 months**

`JavaScript` `React` `Redux` `Node.js` `Express` `MongoDB` `AWS` `CI/CD` · [Screenshots](atems/WORKS.md) · [Architecture](atems/architecture-design.png)

- **Problem:** Food companies entering a halal market must check every product and ingredient against that market's Halal standard. Standards differ, and ingredients pass through many vendors.
- **What I did:** Led the team and built a standards-mapping layer per market, real-time ingredient tracking (MongoDB indexes) and API links to certification bodies for automatic compliance checks.
- **Result:** Companies check products against global Halal standards in one place.

### WhatsHalal OurPasar

**Shipped in 3 months**

`JavaScript` `Flutter` `Node.js` `Express` `PostgreSQL` `Stripe` `AWS` `CI/CD` · [Product](https://www.instagram.com/ourpasar/) · [Screenshots](ourpasar/WORKS.md) · [Workflow](ourpasar/full-flow.png)

- **Problem:** Customers buying fresh halal groceries online could not see where an order was, stock across many categories was hard to keep right, and promotions brought traffic peaks.
- **What I did:** Led the team building web and mobile apps on Express and PostgreSQL, and wrote the Flutter front end myself, with real-time delivery tracking, live inventory and Stripe payments.
- **Result:** Customers track each delivery live, stock updates in real time, and AWS auto-scaling and caching carry promotion peaks.

---

## Al-Qolam (2018 – 2020)

Senior Application Developer. Sole engineer for the first 1.5 years: designed and built the company's ERP, internal tools and supporting apps from scratch. Grew the team from 1 to 4 by mentoring the engineers who joined in year two.

### Smart Hafiz Admin Dashboard

`JavaScript` `Python` `React` `Django` `Node.js` `Express` `PostgreSQL` · [Architecture](alqolamsh/architecture-design.png) · [Workflow](alqolamsh/full-flow.png)

- **Problem:** Smart Hafiz is an AI learning device for children. The team had no live view of how children used it, no quick way to block inappropriate content, and no easy way to teach the AI new intents.
- **What I did:** Built a React dashboard with live charts (WebSockets), an AI content filter, and screens to add intents and entities that feed the training pipeline. Django and Node.js process the data.
- **Result:** Admins see live usage from many devices, block content as it appears and add new intents from the dashboard.

### E-Commerce Platform for Resellers

`PHP` `CodeIgniter` `Python` `Django` `MySQL` · [alqolam.com](https://alqolam.com/) · [Architecture](reseller-applications/architecture-design.png) · [Workflow](reseller-applications/full-flow.png) · [Reseller flow](reseller-applications/reseller.png) · [Sales attendance & bonuses](reseller-applications/sales.png) · [Accounting & tax integration](reseller-applications/accounting.png)

- **Problem:** 1,000+ resellers, each with tier-based prices and cashback, and staff checked every payment by hand: 15–30 minutes each. Sales reports took a full day.
- **What I did:** Built a tier system (Bronze to Platinum, levels 1–3) that sets price, cashback and vouchers from total sales, and connected payment gateways and accounting through XML so payments are checked automatically.
- **Result:** Payment checks went from **15–30 minutes to seconds** and reports from **1 day to seconds**, for 1,000+ resellers.

### After Sales Service System (Care Alqolam)

`PHP` `Yii` `Node.js` `Express` `MySQL` · [care.alqolam.com](https://care.alqolam.com/) · [Architecture](after-sales-system/architecture-design.png) · [Workflow](after-sales-system/full-flow.png)

- **Problem:** Customers could not track a warranty claim themselves, and staff wrote invoices by hand, which was slow and led to mistakes.
- **What I did:** Built one system for 3 roles (customers, technicians, service managers): a claim portal, a technician app and invoices made from each service record.
- **Result:** Customers track claims live and get email and SMS updates; invoices are generated automatically.

---

## Notification System for NOC Applications

**Application Support Engineer at Lintasarta · 2017 – 2018 · government energy client**

`PHP` `VBS Script` `Bash` `NOC applications` · [Architecture](notification-system-noc-applications/architecture-design.png) · [Workflow](notification-system-noc-applications/full-flow.png)

- **Problem:** The client ran 200+ servers, and the team only found out an application was down when a user reported it: about 30 minutes lost per outage (estimate).
- **What I did:** Mapped which services and servers were critical, then built a notification service that turns each NOC alert into a phone call, email and SMS to the person in charge, with backup channels if one fails.
- **Result:** The person in charge hears about a failure in under 5 minutes (estimate), before users report it, as part of keeping the client's systems at 98.1% uptime.
