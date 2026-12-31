<p align="center">
  <img src="./assets/notebook.svg" width="100%" alt="Trying things. Breaking things. Learning things.">
</p>

# Timtamz

I build small tools for the moments when I have too many tabs open and one question left to answer.

Sometimes it's *"Did I just lose a decimal place?"* Other times it's *"Is this mint free for everyone, or just the allowlist?"* or *"Which network am I actually on, and is this the testnet I meant to use?"* This notebook is where I keep the tools, the guides, the decisions behind them, and the questions I'm still working through.

[**Timtamz Website**](https://timtamz.vercel.app) · [**Timtamz Network Guide**](https://timtamz-network.vercel.app) · [**Timtamz DevTools**](https://timtaamz-devtools.vercel.app) · [**Timtamz Mint Notes**](https://timtamz-mint.vercel.app)

## Notebook index

| Project | What it is for | Website | Source |
| :--- | :--- | :--- | :--- |
| **Timtamz Network Guide** | Learning networks and testnets through lessons, quizzes, and Base network data | [timtamz-network.vercel.app](https://timtamz-network.vercel.app) | [timtaamz-network](https://github.com/timtaamz/timtaamz-network) |
| **Timtamz DevTools** | 14 small developer utilities in one browser workbench | [timtaamz-devtools.vercel.app](https://timtaamz-devtools.vercel.app) | [timtaamz-devtools](https://github.com/timtaamz/timtaamz-devtools) |
| **Timtamz Mint Notes / Freemint Screener** | Screening free NFT mints before trusting a listing | [timtamz-mint.vercel.app](https://timtamz-mint.vercel.app) | — |
| **Timtamz Website** | The main index for my projects and experiments | [timtamz.vercel.app](https://timtamz.vercel.app) | — |

## 01　Timtamz Network Guide

[**Timtamz Network Guide**](https://timtamz-network.vercel.app) is my learning notebook for networks and testnets. I built it because "just switch networks" is easy to say and surprisingly easy to get wrong: the wrong chain, the wrong RPC, or a testnet that looks like mainnet can turn a small experiment into a confusing afternoon.

**What's inside the guide**

- **Lessons** — short, step-by-step lessons that explain what a network is, how mainnets and testnets differ, and what to check before sending a transaction or connecting a wallet.
- **Quizzes** — small checks after the lessons, so I can tell whether I actually understood a concept or only recognised the words.
- **Base network data** — reference data for the Base network kept next to the lessons, so the facts I need while learning are on the same page as the explanation.
- **Testnet practice** — a safe place to try things first, break them cheaply, and write down what happened before touching a real network.

> **Margin note · Testnet first**
>
> If a step can be rehearsed on a testnet, rehearse it there. The lesson is the same; the cost of being wrong is not.

[Open the guide](https://timtamz-network.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtaamz-network)

## 02　Timtamz DevTools

[**Timtamz DevTools**](https://timtaamz-devtools.vercel.app) brings 14 utilities into one browser workbench. I want to be able to paste a value, inspect it, and get back to what I was building. The tools process input locally in the browser and work without an account.

| When I need to… | I reach for… |
| :--- | :--- |
| Untangle a response or inspect text | JSON Studio, Base64 Studio, Regex Playground |
| Check an Ethereum value or address | Unit Converter, Address Checker, ABI Decoder |
| Compare hashes or read a date | Hash Generator, Timestamp Converter |
| Check contrast or preview a README | Color Studio, Markdown Studio |

> **Margin note · The smallest unit matters**
>
> Try converting `0.000000001 ETH` to wei. The answer is `1,000,000,000`. Now try entering `0.1 wei`. The converter rejects it because wei must be a whole number. Rounding it to zero would hide the mistake.

[Open DevTools](https://timtaamz-devtools.vercel.app) · [Explore the repository](https://github.com/timtaamz/timtaamz-devtools)

## 03　Timtamz Mint Notes / Freemint Screener

[**Timtamz Mint Notes**](https://timtamz-mint.vercel.app) — the Freemint Screener — is my research desk for NFT drops. I built it because a post saying "free mint" usually leaves out the part that matters: free for whom, at which stage, and until when?

**How the screening works**

1. **Collect.** A scheduled scan checks OpenSea Drops and posts on X every two hours.
2. **Sort.** The screener filters out paid-only drops. A post claiming a free mint enters the list as a lead, not as a fact.
3. **Review.** Verification is manual. I check the price, destination link, and contract against the project's own pages before a listing earns a place in the notes.

> **Margin note · Read the stage**
>
> If the allowlist stage costs zero and the public stage is paid, the first question is whether you qualify for the allowlist. The price alone doesn't tell you that.

[Open Mint Notes](https://timtamz-mint.vercel.app)

## 04　Timtamz Website

[**Timtamz Website**](https://timtamz.vercel.app) is the main index for my projects and experiments — the front page of this notebook, linking the Network Guide, DevTools, and Mint Notes together. These are the questions I'm still working through:

- **Tool discovery** — Can someone who has never heard of an ABI figure out when to use the decoder?
- **Data quality** — When a chain is missing, can I show what the source actually provided and leave the gap visible?
- **Small screens** — Can someone compare two mint stages on a phone without losing sight of the price?

---

**Found an edge case?** Send me the smallest example that breaks, what you expected, and what happened instead.

[Talk to me on X](https://x.com/Timtamzz_) · [Visit the main website](https://timtamz.vercel.app)
