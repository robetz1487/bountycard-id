# BountyCard ID

**EN** — A virtual card suite for Indonesian crypto earners, built by
[Robetz1487](https://github.com/robetz1487) (solo smart-contract security researcher) for the
[Vibed Hackathon](https://vibed.cards/hackathon) on Solana ($25,000 USDC prize pool; building,
submissions, and voting end 7 January 2027).

**ID** — Suite virtual card untuk pencari penghasilan crypto Indonesia, dibangun oleh
[Robetz1487](https://github.com/robetz1487) (peneliti keamanan smart contract solo) untuk
[Vibed Hackathon](https://vibed.cards/hackathon) di Solana (hadiah $25.000 USDC; pembangunan,
submit, dan voting berakhir 7 Januari 2027).

## What it is / Tentang proyek

Bug bounty hunters, freelancers, and creators in Indonesia often get paid in USDC but have no
credit card to spend it with. BountyCard ID wraps Vibed's white-label card infrastructure in a
Bahasa Indonesia product with transparent fees and a security-researcher safety layer.

Bug bounty hunter, freelancer, dan kreator Indonesia sering dibayar USDC tapi tidak punya kartu
kredit untuk membelanjakannya. BountyCard ID membungkus infrastruktur kartu white-label Vibed
menjadi produk berbahasa Indonesia dengan biaya transparan dan lapisan keamanan dari sudut
pandang peneliti keamanan.

## Phases / Fase

| Phase | Product | Vibed white-label | Status |
| --- | --- | --- | --- |
| A | **BountyCard ID** — Telegram card bot + Bahasa Indonesia landing page | Telegram card bot | Live: [@BountyCardIDBot](https://t.me/BountyCardIDBot), join link https://vibed.cards/join/bountycardid, builder fee 1% |
| B | **ShieldCard** — disposable online cards for subscriptions/trials, freeze anytime | Cards API | Planned |
| C | **Terminal Aman** — trading terminal with token safety scores | Trading terminal | Planned |

## Fees (Phase A, as published on the landing page)

- Virtual card creation: **$20** one-time
- Load / top-up fee (card provider): **5%**
- BountyCard ID builder fee: **1%**
- Monthly fee: **$0**

Fees follow the card provider's terms and may change; the bot shows final amounts before payment.

## This repository / Repo ini

Static landing page, ready for GitHub Pages. No build step, no dependencies, no external assets.

Landing page statis, siap GitHub Pages. Tanpa build step, tanpa dependensi, tanpa aset eksternal.

```
index.html            Landing page (Bahasa Indonesia)
assets/logo-256.png   Logo 256×256
README.md             This file
```

### Run locally / Jalankan lokal

```bash
cd bountycard-id
python3 -m http.server 8000
# open http://localhost:8000
```

Or simply open `index.html` in a browser.

### Live links / Link resmi

- Telegram bot: [@BountyCardIDBot](https://t.me/BountyCardIDBot) — live since 31 December 2026
- Join link: https://vibed.cards/join/bountycardid
- Builder fee: **1%** of each load, set in the Vibed partner panel

Only these links are official. Check the bot username spelling before sending USDC.

Hanya link di atas yang resmi. Periksa ejaan username bot sebelum mengirim USDC.

## Hackathon status / Status hackathon

- Application submitted and accepted (31 December 2026).
- Phase A landing page built 31 December 2026.
- Telegram bot @BountyCardIDBot created via BotFather and connected to the Vibed partner
  panel (Live, 31 December 2026); builder fee set to 1%; join link active.
- Landing page CTA links filled with the real bot and join links; no placeholders remain.
- Next: publish this repo with GitHub Pages, soft launch announcement, submit the live
  product link on the hackathon page before 7 January 2027, then Phase B (ShieldCard).

## Disclaimer

Informational only, not financial advice. BountyCard ID is not a bank or card issuer; card
infrastructure is provided by Vibed as a white-label. Card and load fees are comparatively
expensive — read the fee section before creating a card.
