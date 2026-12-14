# CreatorOS — AI Copilot for Shorts & Reels
Website:- [CreatorOS](https://dgfijetluk9gt.cloudfront.net/)

> **AI for Bharat Hackathon** | Powered by AWS | Team: TensorTitans | Leader: Aakash Kumawat

---

## What is CreatorOS?

CreatorOS is an AI-powered content copilot dashboard that guides short-form video creators through the entire production workflow — from raw idea to safe, optimized publish — in minutes instead of hours.

```
💡 Idea → 📝 Script → 🎵 Vibe Match → 🛡️ Safety Gate → 🚀 Publish
```

---

## Problem It Solves

| Pain Point | CreatorOS Fix |
|---|---|
| Hours of manual ideation & writing | Fully automated in minutes |
| Guessing viral trends | Data-backed hook & trend optimization |
| High risk of strikes & takedowns | Pre-publish compliance scanning |
| Fragmented tools (captions only) | All-in-one Idea → Publish pipeline |

---

## Core Features

### 🧠 Strategy Engine
- **Smart Ranking** — Personalized video ideas based on your niche history
- **Meme Match** — Context-aware meme & format suggestions
- **Trend Upgrades** — Auto-suggests edits to align with current viral patterns

### 🎨 Creative Studio
- **Hook Generator** — Writes scroll-stopping intros (Curiosity / Shock / Story styles)
- **Beat Sync** — Matches music drop timing to video pacing
- **Caption Studio** — Auto-generates platform-native hashtags & pinned comments

### 🛡️ Safety Shield
- **Risk Scanner** — Checks copyright, platform policy (YT/IG/TikTok), and factual claims
- **Auto-Fix** — One-click resolutions for flagged warnings
- **Fact Assistant** — Flags uncertain claims and surfaces citations

---

## Tech Stack

### Frontend / Backend
- Next.js + React (Dashboard)
- Tailwind CSS
- Python FastAPI (REST APIs)
- Docker + AWS ECS Fargate

### AI / ML
- **Amazon Bedrock LLM** — Hook, caption, and script generation
- **Bedrock Embeddings** — Content + user preference vectors
- **Bedrock Guardrails / Classifiers** — Risk scoring

### Personalization & Search
- Amazon OpenSearch (vector search + ranking)
- Aurora PostgreSQL + pgvector

### Data Storage
- Amazon RDS PostgreSQL (users, projects, reports)
- Amazon S3 (uploads + exports)
- DynamoDB (preferences / sessions)

### Workflow & Pipeline
- AWS Step Functions (orchestration)
- AWS Lambda (S3 triggers + processing)

### Security & Monitoring
- Amazon Cognito (JWT auth)
- AWS IAM (roles & policies)
- Amazon CloudWatch (logs, metrics, alarms)
- AWS X-Ray (distributed tracing)

---

## Architecture Overview

```
Client (Next.js / React)
        │
        ▼
Amazon CloudFront + API Gateway
        │
        ▼
FastAPI Backend (ECS Fargate)
   ├── Content Orchestrator  ──► Bedrock LLM (hooks/captions/scripts)
   ├── Recommendation Service ──► Bedrock Embeddings + OpenSearch
   └── Safety/Policy Service  ──► Bedrock Guardrails + Rules Engine
        │
        ▼
Storage: S3 · RDS PostgreSQL · DynamoDB
Auth: Amazon Cognito   Ops: CloudWatch · IAM · X-Ray
```

---

## Estimated Cost

| Phase | Duration | Estimated Cost |
|---|---|---|
| MVP / Hackathon Prototype | 2–7 days | ₹0 – ₹3,000 |
| Pilot (small creator group) | 1–3 months | ₹10,000 – ₹50,000/month |

**Cost drivers:** LLM generation calls · Speech-to-text minutes · Vector DB query volume · S3 storage + CloudFront bandwidth

---

## USP

> *"Preference-first content copilot + pre-publish safety/fact/copyright gate."*

Unlike generic AI tools that give you trending sounds and nothing else, CreatorOS tells you **what to make next** for your specific channel style — then ensures it's fully optimized and safe before it ever goes live.

---

## Future Roadmap

- [ ] Auto edit suggestions with timestamps (cuts & highlights)
- [ ] A/B testing for hooks/captions with performance learning loop
- [ ] Multi-brand / team approvals dashboard
- [ ] Multilingual localization (Hindi + regional languages)

---

## Problem Statement

**AI for Media, Content & Digital Experiences** — Design an AI-driven solution that helps create, manage, personalize, or distribute digital content more effectively.

---

## Team

**TensorTitans** · AI for Bharat Hackathon · Powered by AWS
