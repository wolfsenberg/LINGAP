<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/logo-dark.png">
    <img src="docs/assets/brand/logo-light.png" alt="LINGAP" width="403">
  </picture>
</h1>

<h3 align="center">Ledger for Integrity, Need-based Giving, Aid Provenance, and Protection</h3>

<p align="center">
  A Filipino-first transparent donation platform that uses Soroban smart contracts to turn online donation drives into verified, milestone-based aid campaigns.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-1A1916?style=flat-square&amp;labelColor=555555" alt="License: MIT" height="20">
  <img src="https://img.shields.io/badge/frontend-Next.js-1A1916?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white&amp;labelColor=555555" alt="Frontend: Next.js" height="20">
  <img src="https://img.shields.io/badge/backend-FastAPI-1A1916?style=flat-square&amp;logo=fastapi&amp;logoColor=white&amp;labelColor=555555" alt="Backend: FastAPI" height="20">
  <img src="https://img.shields.io/badge/blockchain-Stellar-1A1916?style=flat-square&amp;logo=stellar&amp;logoColor=white&amp;labelColor=555555" alt="Blockchain: Stellar" height="20">
  <img src="https://img.shields.io/badge/devops-Docker-1A1916?style=flat-square&amp;logo=docker&amp;logoColor=white&amp;labelColor=555555" alt="DevOps: Docker" height="20">
</p>

<p align="center">
  <a href="#problem">Problem</a> &middot;
  <a href="#solution">Solution</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#screenshots">Screenshots</a> &middot;
  <a href="#demo">Demo</a> &middot;
  <a href="#deployment">Deployment</a> &middot;
  <a href="#how-to-run-locally">Getting started</a> &middot;
  <a href="#tech-stack">Tech stack</a> &middot;
  <a href="#team">Team</a>
</p>

## Problem

During crises, transparency in how donations are distributed is often lacking, leading to mistrust. Aid distribution can be slow, inefficient, and susceptible to fraud. Donors want absolute assurance that their funds directly reach the intended beneficiaries.

Existing platforms treat the transaction endpoint as the moment funds hit the campaign creator's account — after that, the money enters a black box. Scammers exploit this exact gap: building compelling narratives, collecting funds, withdrawing, and vanishing. The core issue is **post-donation accountability**.

> **Data point:** GoFundMe created 1.4 million unauthorized charity pages, siphoning search traffic and applying a default 14–16.5% tip that stayed with the platform rather than reaching actual charities.
> — Coalition of 20+ state Attorneys General, March 2026 · [CBS News](https://www.cbsnews.com/detroit/news/michigan-among-over-20-states-insisting-gofundme-remove-unauthorized-charity-pages/) · [Momentive Software](https://momentivesoftware.com/blog/gofundme-nonprofit-scandal/)

## Solution

### Purpose

LINGAP bridges the gap between donors and verifiable causes. By leveraging blockchain technology, aid operations become immutable, auditable, and transparent, protecting both the donors and the beneficiaries.

If your platform simply records that a donation happened, it is just a public ledger — it does not prevent scams. What is missing is **control over fund utilization**. LINGAP solves this by replacing the organizer as the custodian of funds with a self-executing smart contract on the Stellar blockchain. Donated funds never touch the organizer's wallet. Instead, they are held in a programmable escrow that can only release money to pre-verified institutional wallets (hospitals, pharmacies, schools) and only after conditions defined at campaign creation are satisfied.

A donor is no longer paying a person. **A donor is paying a contract.** And unlike a person, a contract cannot lie, cannot disappear, and cannot be bribed.

## Features

### Core Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Milestone-Based Escrow** | Locks donations in a smart contract and releases funds only when campaign milestones are verified. |
| 2 | **Proof of Reality & Progress** | Requires receipts, documents, verifier confirmations, and progress updates to prove that the campaign is real and actively moving. |
| 3 | **Donor Voting & Clawback Protection** | Allows donors to pause suspicious or stalled campaigns and refund remaining unspent funds if fraud or misuse is proven. |
| 4 | **On-Chain Donation Proof & Impact Certificates** | Provides donors with verifiable donation records and shareable certificates showing their contribution and supported milestones. |
| 5 | **AI-Assisted Spending & Risk Audit** | Compares requested vs. actual spending, detects suspicious campaign patterns, and flags potential scams for review. |

### Additional Features

- Donor leaderboard — recognition wall, top contributors recognized publicly
- Campaign sharing buttons (Facebook, TikTok, Messenger)
- "Near Me" campaigns using GPS
- Organizer credibility scoring
- Streak rewards for consecutive monthly donors
- Personal impact dashboard (total donated, campaigns helped, lives impacted estimate)
- Volunteer matching — connect donors who want to give time, not money

## Screenshots

Captured from the [live LINGAP app](https://lingap-ledger.vercel.app/). Click a preview to open the full image.

| Home | Discover campaigns |
| --- | --- |
| [<img src="docs/assets/screenshots/home.png" alt="LINGAP home page with verified giving, escrow protection, and campaign highlights" width="400">](docs/assets/screenshots/home.png) | [<img src="docs/assets/screenshots/discover.png" alt="Discover campaigns page with campaign categories and donation cards" width="400">](docs/assets/screenshots/discover.png) |
| **Proof Center** | **Sign in** |
| [<img src="docs/assets/screenshots/proof-center.png" alt="Proof Center showing campaign verification and transparency information" width="400">](docs/assets/screenshots/proof-center.png) | [<img src="docs/assets/screenshots/sign-in.png" alt="LINGAP sign-in page for a trusted donor account" width="400">](docs/assets/screenshots/sign-in.png) |

## Demo

- **Live App:** [[link](https://lingap-ledger.vercel.app/)]
- **Demo Video:** [[YouTube](https://youtu.be/MseHW-G-bkc)]
- **Pitch Deck:** [[Canva link](https://www.canva.com/design/DAHKOM-6DPY/InVZSRGdgDInMo4TDtR4Hw/edit)]

## Deployment

### Testnet
- **Contract / App Address:** `CDZTFM2BHBLYQLIJSSF7UOSWCQMQMOUATXEJTDOHKBIZ6R4DFZKB7DDP`
- Screenshot — Stellar Expert (Testnet)

 <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f9c0ce6d-e86a-44bd-b178-0e8b23a953a7" />


### Mainnet
- **Contract / App Address:** `GXXXX...`
- Screenshot — Stellar Expert (Mainnet)

 <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8b692d6e-7fe2-4e62-874a-30e42582d2eb" />

## How to Run Locally

```bash
git clone https://github.com/wolfsenberg/LINGAP.git
cd LINGAP
docker-compose up --build (make sure docker is running in the background)
```

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Next.js (React), Tailwind CSS, TanStack Query |
| **Backend** | Python, FastAPI, PostgreSQL |
| **Blockchain** | Stellar (Soroban / Horizon API / Stellar SDK) |
| **DevOps** | Docker, Docker Compose |

## Vision

To create a fully transparent, blockchain-powered ecosystem where every peso donated is tracked, verified, and efficiently disbursed to verified beneficiaries — restoring absolute trust in charitable giving.

## Target Users

- **Donors** — Individuals and organizations looking for transparent, verified campaigns to support without fear of fraud.
- **Beneficiaries** — Filipinos in need of medical, educational, or disaster relief assistance.
- **Aid Organizations / NGOs** — Groups needing a reliable, transparent platform to manage campaigns and disburse funds securely.

## Team

| Name | Role | GitHub |
|------|------|--------|
| Jimuelle Patron | Backend Developer | [@Jimuelle07](https://github.com/Jimuelle07) |
| Alexander Nevero | Backend Developer | [@Alexandre-Nevero](https://github.com/Alexandre-Nevero) |
| Melfred Bernabe | Backend Developer | [@caramel-123](https://github.com/caramel-123) |
| Geinel Niño Dungao | Full-Stack Developer | [@wolfsenberg](https://github.com/wolfsenberg) |
| Helena Herero | Graphics Designer | [@Helene-Herero](https://github.com/Helene-Herero) |

## License

This project is licensed under the [MIT License](./LICENSE).
