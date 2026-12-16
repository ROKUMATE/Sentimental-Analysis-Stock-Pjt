# Checkpoint 3 — Final Submission

---

## 1. Project One-Liner

A real-time financial sentiment analysis platform that ingests social media posts, runs a 3-agent LLM pipeline with ArmorIQ security, detects whale activity, and executes trades on Indian stock markets via Zerodha Kite Connect.

---

## 2. Final MVP Features

- **Social Media Ingestion** — polls Twitter/Reddit channels every 30s via BullMQ job queue
- **NLP Sentiment Scoring** — keyword-based scoring (-1 to 1), impact score (0-100), confidence, category (SOCIAL_BUZZ, NEWS, RUMOR, WHALE_ACTIVITY)
- **Whale Alert Detection** — detects high-follower/high-engagement posts with whale-specific keywords
- **Deep LLM Analysis** — single GPT-4o-mini call per post: summary, sentiment, risk level, reasoning, key themes, recommendation
- **3-Agent Multi-Agent Pipeline** — sequential agents: SentimentAgent (Gemini) → RiskAgent (OpenAI) → ExplanationAgent (Gemini), with ArmorIQ policy gate blocking Agent 3 on HIGH risk + pump signals
- **ArmorIQ Security Layer** — per-agent IntentToken lifecycle, policy decisions, audit trail, hallucination detection, consistency checks, circuit breaker
- **Strategy Config** — user-defined trading rules: sentiment/impact/confidence thresholds, keyword lists, category filters
- **AI Strategy Generation** — GPT-4o-mini generates 3 strategies from a post analysis + investor profile
- **7-Day Backtest Engine** — replays historical posts through agents, simulates BUY/SELL signals, reports win rate, projected gain, best/worst trade
- **Real-Time WebSocket Events** — pushes new-post, new-sentiment, new-alert to connected clients instantly
- **In-App & Email Alerts** — threshold-triggered alerts sent via Nodemailer and in-app notification feed
- **Investor Profile Onboarding** — risk tolerance (1–10), investment horizon (SHORT/MEDIUM/LONG_TERM), capital in INR
- **Social Channel Subscriptions** — follow default or custom Twitter/Reddit channels as data sources
- **Zerodha Kite Connect Integration** — auto-fetch holdings, funds, positions; place MARKET/LIMIT orders with confirmation step and audit log
- **Portfolio Page** — live holdings table with P&L, day change %, BUY/SELL buttons per stock
- **Trade from Analysis** — BUY/SELL buttons on post detail page pre-filled with the analysed stock symbol

---

## 3. Final Tech Stack

| Layer | Technology |
|---|---|
| Frontend Framework | Next.js 16 + React 19 + TypeScript |
| UI Components | Shadcn/ui + Radix UI + Tailwind CSS 4 |
| State / HTTP | Zustand + Axios |
| Real-Time (client) | socket.io-client |
| Backend Framework | NestJS 11 + Express + TypeScript |
| Database | PostgreSQL + Prisma ORM 7 (pg adapter) |
| Job Queue | BullMQ 5 (Redis-backed) |
| Cache | Redis (ioredis) |
| Real-Time (server) | Socket.io WebSocket gateway |
| Auth | JWT + Passport (local + JWT strategies) + bcryptjs |
| LLM — Analysis | OpenAI GPT-4o-mini |
| LLM — Agents | Google Gemini 2.0 Flash + OpenAI GPT-4o-mini |
| Agent Security | ArmorIQ SDK |
| Broker Integration | Zerodha Kite Connect REST API v3 |
| Price Data | Yahoo Finance (yahoo-finance2) |
| Email | Nodemailer |
| Scheduler | @nestjs/schedule |

---

## 4. High-Level Architecture (PlantUML)

```plantuml
@startuml
skinparam backgroundColor #676767
skinparam defaultFontColor #0d0d0d
skinparam ArrowColor #7c83fd
skinparam componentBorderColor #444

actor User

package "Frontend (Next.js)" {
  [Dashboard / Posts / Alerts]
  [Portfolio Page]
  [Backtest / Strategies]
  [Post Detail (Analysis)]
}

package "Backend (NestJS)" {
  package "Ingestion" {
    [FetcherService] --> [BullMQ Queue]
    [BullMQ Queue] --> [PostWorker]
    [PostWorker] --> [SentimentWorker]
  }

  package "Analysis Engine" {
    [DeepAnalysisService] --> [OpenAI GPT-4o-mini]
    [MultiAgentPipeline] --> [SentimentAgent (Gemini)]
    [SentimentAgent (Gemini)] --> [RiskAgent (OpenAI)]
    [RiskAgent (OpenAI)] --> [PolicyGate (ArmorIQ)]
    [PolicyGate (ArmorIQ)] --> [ExplanationAgent (Gemini)]
    [MultiAgentPipeline] --> [ArmorIQClient]
  }

  package "Trading" {
    [ZerodhaService] --> [Kite Connect API]
    [ZerodhaService] --> [TradeOrder DB]
  }

  package "Core Services" {
    [AuthService]
    [AlertsService]
    [BacktestService]
    [StrategiesService]
    [EventsGateway (WebSocket)]
  }
}

database "PostgreSQL" {
  [Users, Assets, Posts]
  [SentimentResult, Alerts]
  [Strategy, TradeOrder]
}

database "Redis" {
  [BullMQ Jobs]
}

cloud "External" {
  [Twitter API]
  [Reddit API]
  [Yahoo Finance]
  [Zerodha Kite]
  [OpenAI]
  [Google Gemini]
  [ArmorIQ]
}

User --> [Dashboard / Posts / Alerts]
User --> [Portfolio Page]
User --> [Post Detail (Analysis)]

[Dashboard / Posts / Alerts] --> [EventsGateway (WebSocket)] : WebSocket
[Post Detail (Analysis)] --> [DeepAnalysisService]
[Post Detail (Analysis)] --> [MultiAgentPipeline]
[Portfolio Page] --> [ZerodhaService]

[FetcherService] --> [Twitter API]
[FetcherService] --> [Reddit API]
[BacktestService] --> [Yahoo Finance]
[ZerodhaService] --> [Zerodha Kite]

[PostWorker] --> [PostgreSQL]
[SentimentWorker] --> [PostgreSQL]
[AlertsService] --> [PostgreSQL]
[BullMQ Queue] --> [Redis]

[EventsGateway (WebSocket)] --> [Dashboard / Posts / Alerts] : push events
@enduml
```

---

## 5. Technologies Used

- **Next.js 16**, React 19, TypeScript 5.7
- **NestJS 11**, Node.js, Express
- **PostgreSQL**, Prisma ORM 7 (pg adapter)
- **Redis**, BullMQ 5 (async job queue)
- **Socket.io** (WebSocket real-time events)
- **OpenAI API** (GPT-4o-mini — deep analysis + risk agent + strategy generation)
- **Google Gemini API** (Gemini 2.0 Flash — sentiment agent + explanation agent)
- **ArmorIQ SDK** (multi-agent security, policy gating, audit trail)
- **Zerodha Kite Connect API v3** (Indian stock trading — holdings, orders)
- **Yahoo Finance** (historical price data for backtesting)
- **JWT + Passport** (authentication)
- **Nodemailer** (email alerts)
- **Tailwind CSS 4**, Shadcn/ui, Radix UI
- **Zustand** (frontend state management)
- **Axios** (HTTP client, frontend + backend)
- **bcryptjs** (password hashing)
- **Zod**, class-validator (schema validation)
