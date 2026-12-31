<p align="center">
  <img src="./assets/notebook.svg" width="100%" alt="Trying things. Breaking things. Learning things.">
</p>

# Timtaamz

I build small tools for the moments when I have too many tabs open and one question left to answer.

Sometimes it’s *“Did I just lose a decimal place?”* Other times it’s *“Is this mint free for everyone, or just the allowlist?”* This notebook is where I keep the tools, the decisions behind them, and the questions I’m still working through.

[**Timtaamz Website**](https://timtamz.vercel.app) · [**Timtaamz DevTools**](https://timtaamz-devtools.vercel.app) · [**Free Mint Screener**](https://timtamz-mint.vercel.app)

## 01　Developer tools

[**Timtaamz DevTools**](https://timtaamz-devtools.vercel.app) brings ten utilities into one browser workbench. I want to be able to paste a value, inspect it, and get back to what I was building. The tools process input locally and work without an account.

| When I need to… | I reach for… |
| :--- | :--- |
| Untangle a response or inspect text | JSON Studio, Base64 Studio, Regex Playground |
| Check an Ethereum value or address | Unit Converter, Address Checker, ABI Decoder |
| Compare hashes or read a date | Hash Generator, Timestamp Converter |
| Check contrast or preview a README | Color Studio, Markdown Studio |

> **Margin note · The smallest unit matters**
>
> Try converting `0.000000001 ETH` to wei. The answer is `1,000,000,000`. Now try entering `0.1 wei`. The converter rejects it because wei must be a whole number. Rounding it to zero would hide the mistake.

[Read the source](https://github.com/timtaamz/timtaamz-devtools/blob/main/src/core.mjs) · [See the test cases](https://github.com/timtaamz/timtaamz-devtools/blob/main/tests/core.test.mjs) · [Report a bug](https://github.com/timtaamz/timtaamz-devtools/issues)

## 02　Web3 research

[**Free Mint Screener**](https://timtamz-mint.vercel.app) is my research desk for NFT drops. I built it around a detail that’s easy to miss when scrolling through announcements. One collection can have several mint stages, each with its own price and access rules.

**How a listing gets into the notebook**

1. **Collect.** A scheduled scan checks OpenSea Drops and posts on X every two hours.
2. **Sort.** The screener filters out paid-only drops. A post claiming a free mint enters the list as an unverified lead.
3. **Review.** Verification is manual. I check the price, destination link, and contract against the project’s official site.

> **Margin note · Read the stage**
>
> If the allowlist stage costs zero and the public stage is paid, the first question is whether you qualify for the allowlist. That’s the detail I want visible before anyone opens another tab.

## 03　Open pages

[**Timtaamz Website**](https://timtamz.vercel.app) is the index for my projects and experiments. These are the questions I’m taking into the next round of work.

- **Tool discovery** — Can someone who has never heard of an ABI figure out when to use the decoder?
- **Data quality** — When a chain is missing, can I show what the source actually provided and leave the rest open?
- **Small screens** — Can someone compare two mint stages on a phone without losing sight of the price or deadline?

---

**Found an edge case?** Send me the smallest example that breaks, what you expected, and what happened instead. A made-up input that reproduces the problem is perfect.

[Talk to me on X](https://x.com/Timtamzz_) · [Explore the DevTools repository](https://github.com/timtaamz/timtaamz-devtools)
