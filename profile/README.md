<div align="center">

# 🏓 Pickleball Rally Decoder

### Automated Match Intelligence from a Single Camera

**Turning raw pickleball footage into court-calibrated tracking, shot analysis, and player performance insights—no specialized hardware required.**

</div>

---

## The Problem

Pickleball is growing rapidly across recreational clubs, academies, and competitive circuits, yet match analytics remain stuck between two extremes: expensive multi-camera court installations or hours of manual video tagging. Players and coaches record matches on phones and fixed cameras every day, but that footage sits unanalyzed.

## The Solution

**Pickleball Rally Decoder** is a software-first computer vision and web analytics platform that transforms standard single-camera MP4 match video into structured, rally-by-rally intelligence.

- **Zero hardware lock-in:** Works with existing fixed-camera or phone footage.
- **Court-calibrated spatial tracking:** Maps every player and ball position onto a standardized top-down 2D court view.
- **Actionable performance data:** Moves beyond raw video to surface shot patterns, positioning, and match-winning metrics.

## MVP Architecture & Current Progress

We are building a two-part system designed for rapid user feedback and scalable cloud processing:

| Component | Purpose | Key Stack & Capabilities |
|-----------|---------|--------------------------|
| **CV Analysis Engine** | Core tracking & spatial analytics | Local Python / CPU-first pipeline, fixed-camera MP4 ingestion, 4-point court calibration, player identity tracking, and top-down court plot replay |
| **PickleVision Web App** | Hosted user experience & feedback loop | React, TypeScript, TanStack Router, Vite, Tailwind/shadcn, direct-to-S3 presigned multipart video uploads, async outbox dispatch to the analysis service, and automated unit/integration testing via GitHub Actions CI |

## Product Roadmap

1. **Phase 1 — Core MVP (Current):** Single-camera MP4 upload, 4-point court calibration, player and ball tracking, top-down replay visualization, and the PickleVision web app for early user testing.
2. **Phase 2 — Shot & Rally Decoding:** Automated hit and bounce detection, shot-type classification (serve, return, dink, drive, drop, volley, lob, smash), and rally-level stats (third-shot success, kitchen-line control, winners, unforced errors).
3. **Phase 3 — Coaching & Scale:** Multi-match player progression, coach and club dashboards, automated highlight reels, and self-serve subscription tiers for players, academies, and tournaments.

## Why Now

- **Explosive participation:** Millions of new players are actively investing in lessons, paddles, and training tools.
- **Mature edge & cloud vision:** Modern object detection and tracking models make single-camera sports analytics viable at consumer price points for the first time.
- **Clear path to monetization:** Freemium player analysis, pro subscriptions for competitive players, and B2B plans for clubs and coaches.

---

<div align="center">

**Interested in partnering, investing, or joining the early beta?**  
Reach out via GitHub or connect with the DecodeRally team.

</div>
