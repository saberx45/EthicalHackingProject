# Project 24 — ZENTRA Red Team Story

An interactive, scroll-driven website that tells the story of the **ZENTRA Red Team Engagement** — a university cybersecurity capstone. It walks through the full attack path, from an unauthenticated web flaw to full Active Directory domain compromise, with an animated network map, a stage-by-stage kill chain, and plain-English "floating" explainers.

## ⚠️ Scope & ethics

This documents an **authorized engagement against an isolated lab** that the team built from scratch. No production systems were involved. All credentials, hashes, and payloads shown on the site are **illustrative and masked** — nothing on this page is a working exploit or a real secret.

## What it covers

- **Lab architecture** — 5 virtual machines across two isolated segments (DMZ / CORE), with a dual-homed web server as the only bridge.
- **Kill chain** — Recon → web foothold → credential exposure → network pivot → file-share loot → domain escalation.
- **Findings register** — the vulnerabilities behind each step, with severity ratings.
- **Remediation roadmap** — how to break the chain at every link.

## Running it

It's a single self-contained `index.html`. Just open it in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Tech

Vanilla HTML/CSS/JS with GSAP + ScrollTrigger (scroll animation) and Lenis (smooth scroll), loaded from CDN. Fully responsive, with a reduced-motion fallback.

---

*Built as part of an academic ethical-hacking capstone. For educational use.*
