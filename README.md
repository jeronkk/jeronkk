### Hi, I'm Jeron 👋

Founding Software Engineer at **[Creo.Farm](https://creo.farm)**, a Singapore event-technology startup.
I design, build and run the platforms behind live events: real-time indoor maps, NFC identity cards,
registration and check-in, and on-stage activities. NUS graduate (B.Eng. with a Second Major in Computer Science).

The product code is private company work. Each project below links to a page with its architecture and results.

---

#### 🗺️ [Blitz](https://github.com/jeronkk/blitz-event-platform): live event platform for Hypergrowth Summit 2026 (Suntec)
Live indoor map, matchmaking and badge-tap networking for **540 registrants**. On event day **135 smart badges** went live and attendees made **213 verified connections**.
- Venue **edge bridge** decoding a BLE indoor-positioning vendor's binary protocol into a typed message contract, plus a deterministic **hardware simulator**, so the cloud stack was tested before the devices arrived
- Live positions over **Cloudflare Durable Object WebSockets**, load-tested with 500 concurrent viewers
- PostgreSQL with row-level security on every table, 129 forward-only migrations, 580+ test files (Vitest, pgTAP)

```mermaid
flowchart LR
  B[BLE badges + anchors] --> E[Edge bridge<br/>venue mini-PC]
  E -->|normalised contract| G[Live gateway<br/>CF Worker + Durable Object]
  G -->|per-viewer WebSocket| W[Attendee web app<br/>Next.js on Cloudflare]
  W --> S[(Supabase Postgres<br/>RLS)]
  G --> S
```

#### 🪪 [link.creo.farm](https://github.com/jeronkk/creo-nfc-cards): NFC identity cards and events
Multi-tenant platform with server-side NTAG424 tap verification: **867 cards across 5 white-label brands** (Solana Summit, Hypergrowth, Mapletree, Global Connect Nexus, Creo.farm), **600+ accounts** and **2,500+ taps**.
Registration, QR check-in and live organiser dashboards. For example, *Hot Palette Dinner & Dance* checked in **246 of 269 guests (91%)** by phone scanner.

#### 🎉 [Firefly](https://github.com/jeronkk/firefly-event-activities): lucky draw, photo wall and voting
Server-authoritative lucky draws that stay consistent across stage, projector and staff devices. Used at **10+ client events**, including **HDB Family Fiesta 2026** (1,125 attendees, 292 guest photos).

#### 🧠 [Final Year Project](https://github.com/jeronkk/eeg-bci-pipeline-comparison): ML pipeline for brain-computer interfaces
Reproducible Python pipeline comparing five EEG classification pipelines (incl. CSP and PSD bands) with time-window sweeps, grouped cross-validation, held-out testing and sanity baselines. **Code is public.**

---

**Stack:** TypeScript · React · Next.js · Remix · PostgreSQL / Supabase · Cloudflare Workers, Durable Objects, R2 · Vitest · pgTAP · Playwright · k6 · Python

**How I work:** I write the spec and acceptance criteria, then build with AI coding agents (Claude Code, Codex). Every change is reviewed, tested and shipped as a staged release with a rollback plan.

📫 [LinkedIn](https://www.linkedin.com/in/jeronkor/)
