# Genax AI — Intelligent Outreach System

This repository documents a **three-workflow outbound intelligence and email execution system** built in n8n.  
The system is designed to produce **hyper-personalized, safe, human-grade B2B outreach** without spam behavior or over-automation.

The workflows are modular, deterministic, and production-grade.

---

## System Overview

The system is composed of **three distinct workflows**, each with a single responsibility:

1. **Lead Intelligence & Scoring**
2. **Initial Email Intelligence Executor**
3. **Follow-up Email Executor**

Each workflow passes structured data forward.  
No workflow mixes intelligence, writing, and sending logic.

---

## Workflow 1 — Master Lead Pipeline (Lead Intelligence & Scoring)

### Purpose
Transform raw leads into **decision-grade intelligence** and determine whether outreach should happen at all.

### What it does
- Ingests raw leads (name, email, company, domain, LinkedIn, etc.)
- Fetches and analyzes:
  - Company website content
  - Company LinkedIn
  - Lead LinkedIn
- Runs a structured AI analysis to determine:
  - What the company actually does
  - AI maturity level
  - Operational readiness
  - Realistic pain points (only if evidence exists)
  - Buying and timing signals
- Assigns scores:
  - Fit score
  - Readiness score
  - Confidence score
- Produces a final decision:
  - Band (A / B / C / D)
  - Recommended action (direct pitch, exploratory, soft touch, skip)
  - Outreach permission flag

### Output
- Clean, structured lead intelligence
- Explicit `outreach_allowed` decision
- Stored in the **lead intelligence table**

This workflow prevents bad leads, hallucinated assumptions, and wasted outreach.

---

## Workflow 2 — Email Intelligence Executor (Initial Email)

### Purpose
Generate **one high-quality, safe, human-grade first email** for qualified leads only.

### What it does
- Pulls only leads where:
  - `outreach_allowed = true`
  - Band is acceptable
- Normalizes inputs:
  - Trims summaries
  - Selects 1–2 strongest personalization hooks
  - Normalizes tone
  - Applies name fallbacks
- Uses AI agents to:
  - Distill a clear “why now”
  - Construct a calm, operator-style email
- Enforces strict writing constraints:
  - 70–100 words
  - Four-paragraph structure
  - One Genax AI mention (neutral)
  - No hype, urgency, or sales language
- Post-processes email for SES safety:
  - Proper line breaks
  - No em-dashes
  - Clean formatting
- Applies a **Pre-Send Safety Gate**:
  - Word count enforcement
  - Outreach permission check
  - Hallucination risk check
  - Manual review flag for premium leads

### Output
- Final email (subject + body)
- Stored in the **email outreach table** under `email_1_*`
- No email is sent unless all safety rules pass

This workflow produces emails that are safe to forward internally and sound written by a thoughtful human.

---

## Workflow 3 — Follow-up Executor (Follow-ups 1 & 2)

### Purpose
Send **polite, respectful follow-ups** without escalation, pressure, or spam behavior.

### What it does
- Runs on a schedule
- Reads from the same **email outreach table**
- Determines eligibility based on:
  - Previous email sent
  - Follow-up not yet sent
  - Minimum wait period elapsed
- Generates follow-ups using dedicated AI prompts:
  - First follow-up (lighter than initial email)
  - Second follow-up (even lighter, optional)
- Enforces follow-up-specific rules:
  - Shorter length (45–70 words)
  - No new ideas or claims
  - References earlier email only
  - No urgency or escalation
- Reuses post-processing and safety logic
- Sends via SES
- Updates the same row:
  - `email_2_*`, `email_3_*`, etc.

### Output
- Follow-ups are threaded, respectful, and bounded
- Outreach automatically stops once replies occur (future extension)

This workflow mirrors how experienced operators follow up manually.

---

## Data Storage Model

The system uses **one simple, human-readable table** for emails:

- One row per lead
- Columns for:
  - Initial email
  - Up to four follow-ups
  - Status and timestamps

No joins. No over-normalization. Easy to debug and extend.

---

## Design Principles

- Safety before scale
- Observation over assumption
- Intelligence before writing
- Writing before sending
- Sending before follow-ups
- Simple tables over complex schemas
- Deterministic gates over guesswork

---

## What This System Is Not

- Not a mass email blaster
- Not a spam tool
- Not a generic AI copy generator
- Not urgency-driven or hype-based

---

## What This System Enables

- Founder-grade outbound
- Hyper-personalized emails at scale
- Strong deliverability and reputation
- Clear audit trails
- Easy iteration and improvement

---

## Next Possible Extensions

- Reply detection and auto-stop
- Band-based follow-up depth
- Human review queue for premium leads
- Response classification
- Analytics on subject lines and hooks

---

This system is designed to feel **human, thoughtful, and trustworthy** — even when fully automated.
