<h1 align="center">Enterprise Company Management App</h1>

<p align="center"><b>Customers never get lost; sales, finance and follow-up — all in one panel.</b></p>

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status: in use, private code" src="https://img.shields.io/badge/status-in%20use%20%C2%B7%20private%20code-green">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Built by Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

![Sales statistics dashboard](assets/dashboard.jpg)

This system was built for a medical company that runs two brands at the same time. Before it, leads were scattered across Instagram, Telegram and spreadsheets, and any case could get lost between the sales team, finance and the specialist department. Now everything from the customer's first message to post-service follow-up lives in one case file, and the manager sees today's picture at a glance.

Built by [Toraj Mohseni](https://torajmohseni.ir) — the project's technical manager; I design, develop and maintain the system, and a new version ships every week.

## Contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [Gallery](#gallery)
- [Architecture and technology](#architecture-and-technology)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Order a similar system](#order-a-similar-system)

## The problem

- A lead arrives on Instagram, continues on Telegram and pays through the bank; nobody has the full picture.
- A sales rep changes, and the customer's history leaves with them.
- A booking is confirmed without payment, and finance only finds out at month's end.
- The manager has to ask several people to understand how sales are going.

This panel solves all four with one system.

## How it works

1. **The lead arrives and is assigned** — from Instagram, the website or Telegram; it is automatically routed to the right rep and its case file is created.
2. **The rep works inside the case** — conversation, consultation, offer and booking, all with full history. The customer's Telegram messages attach to the same case automatically.
3. **Finance verifies the payment** — final approval happens only after the payment is checked; a booking without payment is never confirmed.
4. **Post-service follow-up is automatic** — appointment reminders and follow-up messages go out on time, and customer satisfaction is recorded in the case.

## Features

| Feature | What it gives the company |
|---|---|
| Lead management and rep cartables | Every lead has an owner and overdue follow-ups are in front of the manager the same day; no case gets lost |
| Complete customer case with timeline | Conversation, consultation, booking and payment history stay in one place, even if the rep changes |
| Finance locked to payment verification | No case moves forward without a verified payment; human error is removed from the path |
| Two brands in one panel | Teams work separately while the manager sees one dashboard; no two systems, no double cost |
| Telegram bot wired into the case | The customer messages on Telegram, the rep replies from inside the panel, and the history stays |
| Sales statistics dashboard | Leads, consultations, bookings and payments of the week at a glance, without asking anyone |
| Persian RTL interface, works on mobile | Built for an Iranian team and its way of working, not a translated foreign tool |
| Secure access for AI agents | Agents read records through a read-only connection with per-user tokens; off by default, revocable at any moment |
| Versioned releases every week | Every change ships with tests and a version number; a living system, not a delivered-and-abandoned project |

## Gallery

![Lead management](assets/leads.jpg)
*Lead management — every incoming lead with status, rep and acquisition channel in one list*

![Customer case](assets/case.jpg)
*Customer case — the full follow-up timeline from lead entry to sale and archiving*

![Finance and payment verification](assets/finance.jpg)
*Finance and payment verification — final approval only after checking the payment; automatic matching against the bank file included*

![Sales rep cartable control](assets/sales.jpg)
*Sales rep cartable control — overdue items, uncalled leads and each rep's score at a glance*

![Mobile version](assets/mobile.jpg)
*Mobile version — reps see and handle today's follow-ups from anywhere*

> Screenshots are from the real system, taken with demo data; no real customer data appears in them.

## Architecture and technology

TypeScript and Next.js for the panel, PostgreSQL for data and Docker for deployment; a fully Persian, right-to-left interface. Customer messages from Telegram and Instagram attach to the case, and AI agents access records through a read-only connection (MCP) with a separate token per user.

```mermaid
flowchart LR
    A[Instagram, website, Telegram] --> B[Company management panel]
    B --> C[(PostgreSQL)]
    B --> D[Sales team]
    B --> E[Finance]
    B --> F[Specialist department]
    G[AI agent] -. read-only .-> B
```

## Status and roadmap

- **Status:** in daily use by two brands, with versioned releases every week.
- **Next:** wider automated customer follow-up and more precise management reports.

## FAQ

**Which companies is it for?**
Companies with customers, a sales team and payments, where the customer journey has several steps from first message to follow-up — especially clinics, service companies and multi-brand businesses.

**Is it ready-made, or built for each company?**
It is built for each company around its own workflow, not a ready template you have to bend yourself to fit.

**Does it work on phones?**
Yes, it has a mobile version and reps handle their follow-ups from anywhere.

**Is customer data safe?**
Each user's access is separate and limited, and AI agent access is read-only, off by default and revocable at any moment.

## Why the code is not public

This is a company's internal system working with customer data; its code and data are private and belong to the company, so they are not published here. This page is a showcase of the project only.

## Order a similar system

If your company has customers, a sales team and payments, and still runs on spreadsheets and personal chats, I will build this system for you too — around your own workflow, not a ready template.

Built by [Toraj Mohseni](https://torajmohseni.ir) — to order a similar system, message me through my personal site: [torajmohseni.ir](https://torajmohseni.ir)
