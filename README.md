# Zephyr IP PURE

[English](README.md) | [简体中文](README.zh-CN.md)

A free IP purity checker that cross-references up to 12 data sources to tell you how "clean" an IP address looks — datacenter or residential, blacklisted or not, how it routes, and what it exposes.

**Live site: https://pure.kurisu0721.dpdns.org**

No sign-up, no ads. It checks your current exit IP on load, or any IP you type in.

![Zephyr IP PURE](https://pure.kurisu0721.dpdns.org/og.png)

## What it checks

- **Identity** — VPN / proxy / datacenter detection, native vs. broadcast (announced) IP, ASN and ISP
- **Reputation** — DNSBL blacklists (multiple lists), AbuseIPDB report history
- **Routing** — BGP prefix and ASN neighbours, RPKI validation status, routing history (via RIPEstat)
- **Exposure** — Shodan InternetDB: open ports and known vulnerability tags for the IP
- **Registration** — RDAP lookup for registrar and netblock ownership
- **Browser side** — WebRTC leak detection, system timezone vs. IP geolocation consistency
- **AI-service reachability** — connectivity checks to services like Claude / OpenAI (see the honesty note below)

Results roll up into a 5–99 purity score with a per-signal deduction breakdown, plus history, favourites, side-by-side IP comparison ("PK"), and report export.

## How the score works

Identity signals (VPN + proxy + datacenter) often describe the same underlying fact, so they are merged into one penalty capped at −45 instead of stacking. Blacklists, abuse reports, and routing anomalies are independent signals and scored separately. The final score is clamped to 5–99. When some sources are unavailable, the page labels the result low-confidence rather than faking precision.

> **Honesty note — connectivity ≠ unlocking.** The AI-service panel only measures whether your network can reach those services. Browser CORS restrictions make a 403 indistinguishable from a 200 in a `no-cors` probe, so no front-end tool can truly verify "unlocking" for Claude/Netflix/etc. This site labels it connectivity, because that's what it is.

## Data sources

| Source | What it provides | Access |
|---|---|---|
| IP2Location (.io) | Geolocation, ISP, proxy flags | Via Worker relay (key hidden) |
| AbuseIPDB | Abuse report history, confidence score | Via Worker relay (key hidden) |
| IPQualityScore | Fraud / VPN score | Via Worker relay (key hidden; may be inactive — page degrades gracefully) |
| ipapi.is | VPN / proxy / datacenter / threat flags | Public API |
| RIPEstat | BGP routing status/history, RPKI validation, ASN neighbours | Public API |
| Shodan InternetDB | Open ports, hostnames, vulnerability tags | Public API |
| RDAP (rdap.org) | Registration and netblock data | Public API |
| DNSBL lists | Blacklist membership | DNS-over-HTTPS |
| ip.sb / GeoJS | Geolocation cross-check | Public API |
| Browser | WebRTC leak, timezone consistency | Local |

Individual sources run on free tiers and can rate-limit; the page shows how many sources actually responded for each check.

## Tech stack

- **Front end**: a single HTML file with a liquid-glass UI, hosted on Cloudflare Pages
- **Relay**: a Cloudflare Worker proxies the keyed APIs so API keys stay in Worker environment variables, never in the page; includes 1-hour edge caching, per-IP rate limiting, and an Origin allowlist
- Everything else is called directly from the browser against public, keyless APIs

## Privacy

- The IP you query is sent to the third-party APIs listed above — that is inherent to how IP lookup works, and the page says so.
- History and favourites are stored only in your browser's `localStorage`. There is no database of query records on the server side (requests relayed through the Worker still produce Cloudflare's standard edge logs).

## About

Built and maintained by **KuriSu**, an independent developer / student. Feedback on scoring weights is very welcome — if an IP you trust scores badly (or vice versa), open an issue with the IP and the score.
