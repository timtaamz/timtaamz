<p align="center">
  <img src="./assets/notebook.svg" alt="Timtamz">
</p>

# Timtamz Notebook

I build small tools for the moments when I have too many tabs open and one question left to answer.

Sometimes it's **"Did I just lose a decimal place?"** Other times it's **"Is this mint free for everyone, or just the allowlist?"** or **"Which network am I actually on, and is this the testnet I meant to use?"** This notebook is where I keep the tools, the guides, the decisions behind them, and the questions I'm still working through.

[**Timtamz Website**](https://timtamz.vercel.app) · [**Timtamz DevTools**](https://timtamz-devtools.vercel.app) · [**Timtamz Network Guide**](https://timtamz-network.vercel.app) · [**Timtamz Mint Notes**](https://timtamz-mint.vercel.app) · [**Timtamz Journal**](https://timtamz-journal.vercel.app) · [**Timtamz Onchain Detective**](https://timtamz-onchain.vercel.app)

## Notebook index

| # | Project | What it is for | Website | Source |
| :--- | :--- | :--- | :--- | :--- |
| 1. | **Timtamz Website** | The main index for my projects and experiments | [timtamz.vercel.app](https://timtamz.vercel.app) | — |
| 2. | **Timtamz DevTools** | 14 small developer utilities in one browser workbench | [timtamz-devtools.vercel.app](https://timtamz-devtools.vercel.app) | [timtamz-devtools](https://github.com/timtaamz/timtamz-devtools) |
| 3. | **Timtamz Network Guide** | Learning networks and testnets through lessons, quizzes, and Base network data | [timtamz-network.vercel.app](https://timtamz-network.vercel.app) | [timtamz-network](https://github.com/timtaamz/timtamz-network) |
| 4. | **Timtamz Mint Notes / Freemint Screener** | Screening free NFT mints before trusting a listing | [timtamz-mint.vercel.app](https://timtamz-mint.vercel.app) | — |
| 5. | **Timtamz Journal** | Short project notes, experiments and observations behind the notebook | [timtamz-journal.vercel.app](https://timtamz-journal.vercel.app) | [timtamz-journal](https://github.com/timtaamz/timtamz-journal) |
| 6. | **Timtamz Onchain Detective** | Read-only address and transaction investigation across EVM, Solana, and Bitcoin | [timtamz-onchain.vercel.app](https://timtamz-onchain.vercel.app) | [timtamz-onchain](https://github.com/timtaamz/timtamz-onchain) |

## 1. Timtamz Website

[**Timtamz Website**](https://timtamz.vercel.app) is the main index for my projects and experiments — the front page of this notebook, linking DevTools, the Network Guide, Mint Notes, the Journal, and Onchain Detective together. These are the questions I'm still working through:

- **Tool discovery** — Can someone who has never heard of an ABI figure out when to use the decoder?
- **Data quality** — When a chain is missing, can I show what the source actually provided and leave the gap visible?
- **Small screens** — Can someone compare two mint stages on a phone without losing sight of the price?

[Open the website](https://timtamz.vercel.app)

## 2. Timtamz DevTools

[**Timtamz DevTools**](https://timtamz-devtools.vercel.app) brings 14 utilities into one browser workbench. I want to be able to paste a value, inspect it, and get back to what I was building. The tools process input locally in the browser and work without an account.

| When I need to… | I reach for… |
| :--- | :--- |
| Untangle a response or inspect text | JSON Studio, Base64 Studio, Regex Playground |
| Check an Ethereum value or address | Unit Converter, Address Checker, ABI Decoder |
| Compare hashes or read a date | Hash Generator, Timestamp Converter |
| Check contrast or preview a README | Color Studio, Markdown Studio |

> **Margin note · The smallest unit matters**
>
> Try converting `0.000000001 ETH` to wei. The answer is `1,000,000,000`. Now try entering `0.1 wei`. The converter will round down to `0` — because wei has no smaller unit. That's the kind of detail DevTools is there to make obvious, not hide.

[Open DevTools](https://timtamz-devtools.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-devtools)

## 3. Timtamz Network Guide

[**Timtamz Network Guide**](https://timtamz-network.vercel.app) is my learning notebook for networks and testnets. I built it because "just switch networks" is easy to say and surprisingly easy to get wrong: the wrong chain, the wrong RPC, or a testnet that looks like mainnet can turn a small experiment into a confusing afternoon.

**What's inside the guide**

- **Lessons** — short, step-by-step lessons that explain what a network is, how mainnets and testnets differ, and what to check before sending a transaction or connecting a wallet.
- **Quizzes** — small checks after the lessons, so I can tell whether I actually understood the concept or only recognised the words.
- **Base network data** — reference data for the Base network kept next to the lessons, so the facts I need while learning are on the same page as the explanation.
- **Testnet practice** — a safe place to try things first, break them cheaply, and write down what happened before touching a real network.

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

## 5. Timtamz Journal

[**Timtamz Journal**](https://timtamz-journal.vercel.app) is where I keep the short notes behind the projects and experiments in the main notebook. Rather than making another utility, the Journal gives the ideas, decisions, and questions behind the tools a place to live.

**What you will find in the journal**

- **Network Guide and Devtools** — learning networks without a wallet and keeping everyday development utilities together.
- **Freemint Screener and GamaTiles Testnet** — comparing mint evidence and exploring how a testnet experience fits together.
- **itskeiko and Building with AI** — notes on tracking bounty-program changes and turning a sketchbook idea into an interactive site.

Browse by Web3, Tools, or AI, search the notes, save a page in your browser, or switch to a darker reading palette.

> **Margin note · Keep the process**
>
> A finished tool tells you what it does. The notes behind it help you revisit why it was built, what still needs to be understood, and which detail you want to improve next.

[Open the journal](https://timtamz-journal.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-journal)

## 6. Timtamz Onchain Detective

[**Timtamz Onchain Detective**](https://timtamz-onchain.vercel.app) is my read-only notebook for checking a public address or transaction before trusting it. I built it because a green "success" badge tells you a transaction landed, not what it actually did.

**What's inside the notebook**

- **Investigate** — paste a wallet or contract address, a transaction hash, or an explorer link across 37 ready-to-select EVM networks, with a 2,994-record chain registry behind the search.
- **Native chains** — dedicated Solana and Bitcoin views for signatures, accounts, TXIDs, and addresses, mainnet and test networks.
- **Practice cases** — 148 clearly marked fictional examples, so the first approval or failed call you dissect is not a real one.
- **My Casebook** — save transaction notes locally in the browser and export them as JSON or Markdown.
- **Field Guide** — short lessons on status, token events, approvals, gas, and verification.

No wallet connection, no signing, no approvals, no transfers. Just the evidence: status, sender and receiver, value, gas and fees, and event logs.

> **Margin note · Evidence over guesses**
>
> A successful status does not establish trust. Read who sent what to whom, which contract was called, and what the logs say before deciding a transaction was safe.

[Open Onchain Detective](https://timtamz-onchain.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtamz-onchain)

## Closing note

> The notebook stays open. If a tool looks useful, start from the [Timtamz Website](https://timtamz.vercel.app) and follow the index from there. If you are curious about the process behind the tools, open the [Timtamz Journal](https://timtamz-journal.vercel.app).

**Talk to me**

[Open on X](https://x.com/timtamz) · [Open my notes](https://timtamz.vercel.app)

<sub>Timtamz · Trying things. Breaking things. Learning things.</sub>
