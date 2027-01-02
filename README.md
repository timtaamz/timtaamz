<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/timtamz-hero.png">
  <img src="./assets/timtamz-hero.webp" width="100%" alt="Timtamz — Trying things. Breaking things. Learning things. Web3, Tools, Notes, Experiments and more.">
</picture>

# Timtamz Notebook

I build small tools for the moments when I have too many tabs open and one question left to answer.

Sometimes it's **"Did I just lose a decimal place?"** Other times it's **"Is this mint free for everyone, or just the allowlist?"** or **"Which network am I actually on, and is this the testnet I meant to use?"** This notebook is where I keep the tools, the guides, the decisions behind them, and the questions I'm still working through.

[**1. Timtamz Website**](https://timtamz.vercel.app) · [**2. Timtamz DevTools**](https://timtaamz-devtools.vercel.app) · [**3. Timtamz Network Guide**](https://timtamz-network.vercel.app) · [**4. Timtamz Mint Notes / Freemint Screener**](https://timtamz-mint.vercel.app) · [**5. Timtamz Bounty Tracker**](https://timtamz-bounty-tracker.vercel.app) · [**6. Timtamz Onchain**](https://timtamz-onchain.vercel.app) · [**7. Timtamz Journal**](https://timtamz-journal.vercel.app)

## Notebook index

| # | Project | What it is for | Website | Source |
| :--- | :--- | :--- | :--- | :--- |
| 1. | **Timtamz Website** | The main index for my projects and experiments | [timtamz.vercel.app](https://timtamz.vercel.app) | — |
| 2. | **Timtamz DevTools** | 14 small developer utilities in one browser workbench | [timtaamz-devtools.vercel.app](https://timtaamz-devtools.vercel.app) | [timtaamz-devtools](https://github.com/timtaamz/timtaamz-devtools) |
| 3. | **Timtamz Network Guide** | Learning networks and testnets through lessons, quizzes and 17 EVM network records | [timtamz-network.vercel.app](https://timtamz-network.vercel.app) | [timtamz-network](https://github.com/timtaamz/timtamz-network) |
| 4. | **Timtamz Mint Notes / Freemint Screener** | Screening free NFT mints before trusting a listing | [timtamz-mint.vercel.app](https://timtamz-mint.vercel.app) | — |
| 5. | **Timtamz Bounty Tracker** | Reviewing published bug bounty policies, program status and changes | [timtamz-bounty-tracker.vercel.app](https://timtamz-bounty-tracker.vercel.app) | [timtamz-bounty-tracker](https://github.com/timtaamz/timtamz-bounty-tracker) |
| 6. | **Timtamz Onchain** | Read-only public address and transaction investigation across EVM, Solana and Bitcoin | [timtamz-onchain.vercel.app](https://timtamz-onchain.vercel.app) | [timtamz-onchain](https://github.com/timtaamz/timtamz-onchain) |
| 7. | **Timtamz Journal** | Daily notes on trying, breaking and learning things | [timtamz-journal.vercel.app](https://timtamz-journal.vercel.app) | [timtamz-journal](https://github.com/timtaamz/timtamz-journal) |

## 1. Timtamz Website

[**Timtamz Website**](https://timtamz.vercel.app) is the main index for my projects and experiments — the front page of this notebook, linking DevTools, the Network Guide, Mint Notes, Bounty Tracker, Onchain and Journal together. These are the questions I'm still working through:

- **Tool discovery** — Can someone who has never heard of an ABI figure out when to use the decoder?
- **Data quality** — When a chain is missing, can I show what the source actually provided and leave the gap visible?
- **Small screens** — Can someone compare two mint stages on a phone without losing sight of the price?

[Open the website](https://timtamz.vercel.app)

## 2. Timtamz DevTools

[**Timtamz DevTools**](https://timtaamz-devtools.vercel.app) brings 14 utilities into one browser workbench. I want to be able to paste a value, inspect it, and get back to what I was building. The tools process input locally in the browser and work without an account.

| When I need to… | I reach for… |
| :--- | :--- |
| Untangle a response or inspect text | JSON Studio, Base64 Studio, Regex Playground |
| Check an Ethereum value or address | Unit Converter, Address Checker, ABI Decoder |
| Compare hashes or read a date | Hash Generator, Timestamp Converter |
| Check contrast or preview a README | Color Studio, Markdown Studio |

> **Margin note · The smallest unit matters**
>
> Try converting `0.000000001 ETH` to wei. The answer is `1,000,000,000`. Now try entering `0.1 wei`. The converter rejects fractional wei because wei has no smaller unit. That's the kind of detail DevTools is there to make obvious, not hide.

[Open DevTools](https://timtaamz-devtools.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtaamz-devtools)

## 3. Timtamz Network Guide

[**Timtamz Network Guide**](https://timtamz-network.vercel.app) is my learning notebook for networks and testnets. I built it because "just switch networks" is easy to say and surprisingly easy to get wrong: the wrong chain, the wrong RPC, or a testnet that looks like mainnet can turn a small experiment into a confusing afternoon.

**What's inside the guide**

- **Lessons** — short, step-by-step lessons that explain what a network is, how mainnets and testnets differ, and what to check before sending a transaction or connecting a wallet.
- **Quizzes** — small checks after the lessons, so I can tell whether I actually understood the concept or only recognised the words.
- **Network reference** — 17 EVM mainnet and testnet records, including Base, with configuration details and official reference links.
- **Practice labs** — fictional transaction, network and wallet exercises to try things first without connecting a wallet or spending funds.

> **Margin note · Testnet first**
>
> If a step can be rehearsed on a testnet, rehearse it there. The lesson is the same; the cost of being wrong is not.

[Open the guide](https://timtamz-network.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-network)

## 4. Timtamz Mint Notes / Freemint Screener

[**Timtamz Mint Notes**](https://timtamz-mint.vercel.app) — the Freemint Screener — is my research desk for NFT drops. I built it because a post saying "free mint" usually leaves out the part that matters: free for whom, at which stage, and until when?

**How the screening works**

- **Collect** — gather the mint details in one place instead of chasing them across posts and tabs.
- **Sort** — separate what is actually free from what only looks free at first glance.
- **Review** — check the stage, timing, and conditions before deciding whether a mint is worth touching.

> **Margin note · Free is a stage, not a price**
>
> A mint can be free for the allowlist, paid for the public, and closed by the time the screenshot reaches you. Always check which stage you are actually in.

[Open Mint Notes](https://timtamz-mint.vercel.app)

## 5. Timtamz Bounty Tracker

[**Timtamz Bounty Tracker**](https://timtamz-bounty-tracker.vercel.app) is my research notebook for self-hosted bug bounty programs. It brings published policies, safe harbour, scope, KYC, rewards and program changes into one place, so I can read the details instead of relying on a list of names.

**What's inside the tracker**

- **Program directory**: the 1 January 2027 snapshot contains 369 programs, with 175 active, 171 visible active, 194 paused and 81 active programs with recorded full safe harbour.
- **Policy review**: search, filter and compare visible records, published reward tables, score explanations, recently added programs and anonymous community flags.
- **Research workspace**: eight tools for browsing programs, reviewing contact format, catalog lookup, formatting drafts, organizing notes and preparing reports. Real account-backed storage and login are not connected.
- **Public data**: program pages, change history, RSS, an API, llms.txt and read-only MCP tools use the approved dataset read at runtime. The interface supports Indonesian and English.

> **Margin note · Read the policy first**
>
> A listing, a published contact or a high score does not establish permission to test. Check the current official policy, scope and reporting channel independently.

[Open Bounty Tracker](https://timtamz-bounty-tracker.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-bounty-tracker)

## 6. Timtamz Onchain

[**Timtamz Onchain**](https://timtamz-onchain.vercel.app) is my read-only investigation notebook for public blockchain addresses and transactions. A successful transaction status tells me that execution was reported, not whether I should trust the contract or recipient.

**What's inside the notebook**

- **Investigate**: paste a public wallet or contract address, transaction hash or supported explorer link to inspect available balances, receipt evidence, event logs and fees.
- **Network coverage**: 37 configured EVM presets (18 mainnets and 19 testnets), a bundled community registry of 2,994 chain records, plus dedicated Solana and Bitcoin views across seven native network environments. Registry entries are not all verified working RPC endpoints.
- **Practice cases**: 148 clearly marked fictional examples for learning transfers, approvals and failed transactions.
- **My Casebook and Field Guide**: save EVM transaction observations locally, export JSON or Markdown, and learn how to interpret status, approvals, fees and other evidence.

No account, wallet connection, signing or transfer is required. Public endpoint data can be incomplete, so use the official explorer to cross-check your findings.

> **Margin note · Evidence over guesses**
>
> A successful status is not a safety verdict. Look at the sender, destination, value and event logs before drawing conclusions.

[Open Onchain](https://timtamz-onchain.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-onchain)

## 7. Timtamz Journal

[**Timtamz Journal**](https://timtamz-journal.vercel.app) is where the projects open up as short personal field notes — six entries on the ideas, experiments and observations behind Timtamz, in their original Explore order.

- **Field notes** — each entry has a short introduction, three titled passages and a closing quote, with its category, status and date.
- **Reading** — search, category filters, previous/next navigation and a darker reading mode.
- **Privacy** — saved notes and the reading preference stay in local browser storage, with no account, wallet or backend.

[Open the journal](https://timtamz-journal.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-journal)

## 8. Closing note

> The notebook stays open. If a tool looks useful, start from the [Timtamz Website](https://timtamz.vercel.app) and follow the index from there. For the process behind the tools, explore the [Timtamz Journal](https://timtamz-journal.vercel.app).

**Talk to me**

[Open on X](https://x.com/Timtamzz_) · [Open my notes](https://timtamz.vercel.app)

<sub>Timtamz · Trying things. Breaking things. Learning things.</sub>
