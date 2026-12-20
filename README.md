![Rtx OSINT Dashboard](assets/banner.svg)

# Rtx OSINT Dashboard

**by Rtx**

An all-in-one, public-source OSINT (open-source intelligence) dashboard for
reconnaissance on **domains, IP addresses, usernames, email addresses**, plus a
**search-dork generator**. It runs entirely in your browser as a single
`index.html` file — no build step, no server, no API keys, no tracking.

Paste a target into the smart search box and it auto-detects the type, or pick
a module tab (Domain / IP / Username / Email / Dorks) yourself. Every result
card names its source, and if a source fails, times out, or rate-limits the
check, the card says **“unknown”** — it never guesses or invents a result.

## Features

- **Smart search** — auto-detects domain / IP / email / username input.
- **Domain recon**
  - Live DNS records (A, AAAA, MX, NS, TXT, CNAME, SOA) via Cloudflare
    DNS-over-HTTPS
  - Registration data (registrar, created/expires, status, nameservers,
    DNSSEC) via RDAP
  - Certificate-transparency lookup (certificates, subdomains, issuers) via
    crt.sh, with a manual-check link when the browser is blocked
  - Manual-check links: urlscan.io, Wayback Machine, Security Headers,
    SSL Labs, VirusTotal, Shodan, Google Safe Browsing
- **IP recon**
  - Geolocation, ASN, ISP/organisation and timezone via ipwho.is
  - Reverse DNS (PTR) via DNS-over-HTTPS
  - Network registration and abuse contact via RDAP
  - Manual-check links: Shodan, VirusTotal, AbuseIPDB, GreyNoise, Censys,
    urlscan.io
- **Username recon**
  - Confirmed-existence checks via the public GitHub, dev.to and
    Hacker News (Algolia) APIs — found / not found / unknown
  - Clearly-labelled verify-manually profile links for 24 more platforms
    (GitLab, X, Instagram, Reddit, YouTube, TikTok, Twitch, Steam, Medium,
    Keybase, Telegram, Pinterest, Spotify, SoundCloud, Behance, Dribbble,
    LinkedIn, Facebook, Threads, Snapchat, Bluesky, Codepen, Replit,
    Product Hunt)
- **Email recon**
  - Format validation
  - Domain mail setup: MX, SPF and DMARC records via DNS-over-HTTPS
  - Gravatar presence check (SHA-256 hash of the normalised address)
  - Breach/exposure manual-check links (Have I Been Pwned, Firefox Monitor,
    Epieos, Hunter) — no breach result is claimed without checking
- **Dork generator** — 16 ready-to-run Google/Bing/DuckDuckGo queries for a
  domain or keyword (indexed pages, subdomains, login pages, exposed files,
  config/backup files, email addresses, code mentions, cloud buckets, …)
  with open and copy buttons.
- **History** — investigations are saved in your browser's `localStorage`
  (click to re-run, delete individually or clear all). Nothing leaves your
  machine except the queries to the public APIs named on each card.
- **Markdown export** — copy or download a `.md` report of any investigation.

## Run it locally

No installation or build step. Either:

- Open `index.html` directly in your browser, **or**
- Serve the folder (recommended, so all browser features behave normally):

  ```bash
  cd rtx-osint-dashboard
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
   The included workflow (`.github/workflows/pages.yml`) then deploys the
   site automatically on every push to `main` — or run it manually from the
   **Actions** tab.
4. Your dashboard will be live at
   `https://<your-username>.github.io/<repo-name>/` within a minute or two.

Prefer no Actions? Choose **Deploy from a branch** instead, select your
default branch (e.g. `main`) and the `/ (root)` folder, then save.

Because the app is a single static file, it also works on any static host
(Netlify, Vercel, Cloudflare Pages, a plain web server, …).

## Data sources

| Module   | Source                                                                 |
|----------|------------------------------------------------------------------------|
| DNS      | Cloudflare DNS-over-HTTPS — `cloudflare-dns.com/dns-query`             |
| Domain/IP registration | RDAP — `rdap.org`                                        |
| Certificates/subdomains | crt.sh certificate-transparency logs                    |
| IP geolocation/ASN | ipwho.is                                                     |
| Username checks | GitHub API, dev.to API, Hacker News Algolia API                 |
| Email    | DNS-over-HTTPS (MX/SPF/DMARC), Gravatar                                |
| Dorks    | Generated locally; opened on Google / Bing / DuckDuckGo                |

All sources are free and keyless. Some services (crt.sh in particular) may
block browser requests via CORS or rate limits; in that case the dashboard
reports the failure honestly and gives you a link to check manually.

## Responsible use

This tool only queries **public sources**: DNS, RDAP/WHOIS, certificate
transparency, public APIs and search engines. Use it only on targets you own
or have a legitimate reason to research (your own infrastructure, authorised
security testing, journalism, academic research, …), and respect the terms of
service of each source. A matching username, a generated dork result, or a
profile link is a lead to verify — not proof of identity or wrongdoing. Do not
use this tool to harass, stalk, or dox anyone.

## Licence

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Rtx.
