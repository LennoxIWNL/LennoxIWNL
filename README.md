<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Lennox" src="assets/banner-light.svg" width="100%">
</picture>

I build things other people depend on: a roleplay city with a framework of its own, an online shop, and the tools that run
behind both. Most of the code is private, so here is how it works instead.

**[State of Mind RP](#state-of-mind-rp)** &nbsp;·&nbsp; **[420 Oasis](#420-oasis)** &nbsp;·&nbsp; **[Open source](#open-source)** &nbsp;·&nbsp; **[Contact](#contact)**

## State of Mind RP

<img src="assets/state-of-mind.jpg" alt="State of Mind RP" width="100%">

A roleplay city in FiveM on **SOM**, a framework written for it from the ground up. No QBCore, no ESX, no wanted level and no
reputation bar: what happens in the city happens between people.

| 74 | 82,000 | 171 | 11,000+ |
|:---:|:---:|:---:|:---:|
| own modules | lines of Lua | database tables | automatic checks per update |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/som-architecture-dark.svg">
  <img alt="How SOM works: the player's game asks, som-core decides, MariaDB remembers" src="assets/som-architecture-light.svg" width="100%">
</picture>

**What is in it:** a phone with banking and apps, police with evidence and courts, medics, a fire department, jobs, shops and
restaurants run by players, homes, cars, gangs, a newspaper, and a Discord bot for everything around it.

### Decisions I would defend

- **The server decides, the game only asks.** Price, distance, job and ownership are worked out again on the server, every time.
- **Money has one door.** Every change goes through one function and is written down with its reason. The ledger is the truth, not a
  reconstruction.
- **Claim first, then pay.** Whoever changes the row in the database gets the reward. Pressing twice at the same moment gets it once.
- **The city can be played without the game.** The tests press every button with a server that answers, refuses or stays silent, and
  send it what a cheater would send.
- **One file for the database, one for the settings.** The first is safe to run again on a live server, and only the secrets stay outside.

**Where it stands:** V0.9, the dress rehearsal. Built, being tested, not open to the public yet.

`Lua` `JavaScript` `React` `MariaDB` `Node` `GitHub Actions`

## 420 Oasis

**The shop** &nbsp;·&nbsp; [420oasis.de](https://420oasis.de)

A shop for premium accessories on the German market. An own Shopify theme with product discovery on a single page, an age gate,
and a motion layer that respects reduced motion. The cart runs on its own script: if the animations fail, buying still works.

`Liquid` `JavaScript` `GSAP` `Shopify`

**The office behind it** &nbsp;·&nbsp; internal

Accounts, support tickets with email, finance with invoices as PDF, time tracking, calendar, stock and a sync with the shop.
Installs on a phone like an app.

`Cloudflare Workers` `KV` `JavaScript` `Service Workers`

## Open source

| Project | What it does |
|---|---|
| **[Aippy Multiplayer](https://github.com/LennoxIWNL/Aippy-Multiplayer)** | A backend to copy and a full guide for real multiplayer in games built on Aippy. One Cloudflare Worker, a key value store, no accounts needed |
| **[Twitch Channel Points Miner](https://github.com/LennoxIWNL/LennoxTwitchMiner)** | A desktop app that watches several streams, claims bonuses, keeps streaks alive and reports to Discord |

## Contact

[420oasis.de](https://420oasis.de) &nbsp;·&nbsp; [@420oasis.de](https://instagram.com/420oasis.de) &nbsp;·&nbsp; support@420oasis.de
