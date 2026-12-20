---
title: "Obscura: A Headless Browser for AI Agents That Runs Without Chrome"
date: "2026-12-21"
description: "Lightpanda built a light engine without Chromium first; the new part is one Apache-2.0 bundle. The memory savings hold up (about 1/8 in an independent test), but the 10x speed comes from the project's own test pages, and real sites loaded slower than in Chrome. Claims of unchanged Playwright code and bot-detection evasion are overstated."
tags:
  - "AI agents"
  - "X post"
source: "https://x.com/jiege2288/status/2134600195836973215"
repo: "https://github.com/h4ckf0r0day/obscura"
lang: "en"
---

![[obscura.en.mp4]]

[Source](https://x.com/jiege2288/status/2134600195836973215) · [Repo](https://github.com/h4ckf0r0day/obscura) · [한국어](https://neocello-ku.github.io/ko/trends/obscura)

## Summary

Obscura is a headless browser engine written in Rust, with V8 for JavaScript. It first shipped in April 2026, and this X post reintroduces it at v0.2.9. It is the Apache-2.0 option that came after Lightpanda in the move away from headless Chrome for agents.

The verdict: the technique is not new, but the license and the bundle are. The post's numbers come from the project's own test pages. On real sites, Obscura was slower than Chrome. New to these terms? Start with the 'If you are new' section below.

## Where it fits: why this matters now

More AI agents use the web now. An agent usually starts headless Chrome through Playwright. Chrome is a browser for people, so one session can use hundreds of MB of memory.

So engines made only for agents started to appear. They drop the parts of Chrome that people need and keep reading and control.

```mermaid
%%{init: {'themeVariables': {'cScale0': '#2F6FDB', 'cScaleLabel0': '#FFFFFF', 'cScale1': '#11806F', 'cScaleLabel1': '#FFFFFF', 'cScale2': '#5B6878', 'cScaleLabel2': '#FFFFFF', 'cScale3': '#2F6FDB', 'cScaleLabel3': '#FFFFFF', 'cScale4': '#11806F', 'cScaleLabel4': '#FFFFFF', 'cScale5': '#5B6878', 'cScaleLabel5': '#FFFFFF', 'cScale6': '#2F6FDB', 'cScaleLabel6': '#FFFFFF', 'cScale7': '#11806F', 'cScaleLabel7': '#FFFFFF', 'cScale8': '#5B6878', 'cScaleLabel8': '#FFFFFF', 'cScale9': '#2F6FDB', 'cScaleLabel9': '#FFFFFF', 'cScale10': '#11806F', 'cScaleLabel10': '#FFFFFF', 'cScale11': '#5B6878', 'cScaleLabel11': '#FFFFFF'}}}%%
timeline
  Dec 2010 : PhantomJS (headless WebKit)
  May 2017 : Puppeteer (controls Chrome over CDP)
  Nov 2019 : Playwright (many browsers, one API)
  Jul 2024 : Lightpanda (AI engine without Chromium, AGPL)
  Apr 2026 : Obscura released (Rust + V8, Apache-2.0)
  Aug 2026 : Cloudflare Kitesurf (first prototype ported Obscura)
  Dec 2026 : Obscura v0.2.9 and this X post
```

This X post sits at the last step. It reintroduces a project that already has more than 40,000 GitHub stars, eight months after release.

### What is new here

| What | How new | Why |
| --- | --- | --- |
| A light engine without Chromium (technique) | Low | PhantomJS had the idea first. For AI use, Lightpanda did it first in 2024. |
| One Apache-2.0 bundle: CDP + MCP + stealth + rendering (product) | Medium | Lightpanda uses AGPL, which is a burden inside a service. Obscura fills the same slot under Apache-2.0. |
| Reuse of existing Playwright code (infrastructure) | Medium | You change only the connection address. But compatibility is partial. |

Obscura packages an older idea with an easy license and a set of tools. Cloudflare used it as the starting point for Kitesurf, so the bundle has found real use.

## If you are new: what is this about?

### A browser with no screen

Think of the Chrome you use every day. It gets a page, runs its scripts, and draws it on the screen. A headless browser skips the last step and shows nothing.

A program controls the browser instead. It opens pages, clicks buttons, and reads text. AI agents use the web in this way.

### A tour bus and a delivery scooter

Headless Chrome is like a tour bus. It carries seats, air conditioning, and a speaker system. The whole bus moves even for one passenger.

Obscura is like a delivery scooter. It has one cargo box and it starts fast. But on a big load or a difficult road, it can do worse than the bus.

### Why it helps

- One session uses less memory, so one server can run more sessions.
- One program starts it. You do not install Chrome or Node.js.
- The Apache-2.0 license lets a company put it inside a service without publishing its own code.

### Where people use it

- Pulling text or links out of many web pages
- Giving an AI agent a web page as Markdown
- Running an existing Playwright script on a lighter engine

### Terms in this guide

| Term | Plain meaning |
| --- | --- |
| Headless browser | A browser with no screen that a program controls. |
| V8 | The engine that runs JavaScript in Chrome. Obscura uses it too. |
| CDP | Chrome DevTools Protocol. The rules a program uses to control a browser. |
| Playwright, Puppeteer | Libraries that control a browser over CDP. |
| MCP | A standard that lets an AI agent use outside tools. |
| Stealth mode | A feature that changes browser traces to avoid bot detection. Obscura's `--stealth`. |
| Fingerprint | Data such as screen size, GPU, and fonts that a site uses to recognize a browser. |
| Cold start | The time from starting the program to getting the first page. |

## How it works

Obscura rebuilds only part of Chrome. It reads HTML, runs scripts with V8, and returns the result. The rendering build draws the page on the CPU to make screenshots and PDFs.

```mermaid
flowchart LR
  A["Agent / script"] -->|CDP| S["obscura serve"]
  A -->|MCP| M["obscura mcp"]
  C["One command"] --> F["obscura fetch / scrape"]
  S --> E["Engine: HTML parser + V8 + network"]
  M --> E
  F --> E
  E --> R["Rendering build: CPU drawing"]
  E --> O1["HTML / text / links / Markdown"]
  R --> O2["Screenshot / PDF"]
```

There are four builds. They differ in rendering and stealth. The default archive has rendering and no stealth.

| Archive suffix | Rendering | Stealth |
| --- | --- | --- |
| none | Yes | No |
| `-stealth` | Yes | Yes |
| `-no-render` | No | No |
| `-no-render-stealth` | No | Yes |

## What you need and how to run it

### Requirements

| Item | Requirement |
| --- | --- |
| OS | Linux (glibc 2.35 or later), macOS, Windows x86_64 |
| GPU | Not needed. Rendering runs on the CPU. |
| Memory and CPU | Not in the README. The production guide uses a 4 GB limit per process as an example. |
| Source build | Stable Rust. The first build takes about 5 minutes. |

### Step 1. Download the binary

```bash
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz
tar xzf obscura-x86_64-linux.tar.gz
./obscura fetch https://example.com --eval "document.title"
```

If you see the page title, the install is complete. The archive holds `obscura` and `obscura-worker`. Keep both files in the same folder.

### Step 2. Pull text from a page

```bash
obscura fetch https://example.com --dump links
obscura fetch https://example.com --dump text --output page.txt
obscura fetch https://example.com --wait-until networkidle0
```

`--dump` takes `html`, `text`, `links`, `markdown`, `assets`, or `original`. For dynamic pages, wait with `--wait-until networkidle0`.

### Step 3. Fetch many pages at once

```bash
obscura scrape url1 url2 url3 ... \
  --concurrency 25 \
  --eval "document.querySelector('h1').textContent" \
  --format json
```

Results come back in input order. The default concurrency is 10.

### Step 4. Connect Playwright

First, start the CDP server.

```bash
obscura serve --port 9222
```

In Playwright, use `connectOverCDP`. Do not use `connect`, because it speaks Playwright's own protocol, which Obscura does not accept.

```javascript
import { chromium } from 'playwright-core';

const browser = await chromium.connectOverCDP({ endpointURL: 'ws://127.0.0.1:9222' });
const page = await browser.newContext().then(ctx => ctx.newPage());
await page.goto('https://en.wikipedia.org/wiki/Web_scraping');
console.log(await page.title());
await browser.close();
```

### Step 5. Connect an AI agent over MCP

```bash
obscura mcp
```

In an MCP client such as Claude Desktop, add `"command": "obscura", "args": ["mcp"]`. There are 14 tools, such as `browser_navigate`, `browser_snapshot`, and `browser_click`.

### Cautions

- To open a local dev server, add `--allow-private-network`. Obscura blocks private IPs by default.
- If you run it in Docker, set `OBSCURA_CDP_TOKEN`. Publish the port only on `127.0.0.1`.
- Before you use stealth mode, read the terms of the target site.

## Fact check

| Claim in the post | What we found | Verdict |
| --- | --- | --- |
| 40.8K GitHub stars | 42,228 on 2026-12-21. | Matches |
| Cloudflare Kitesurf's first prototype was a port of it | Cloudflare's blog calls it the "initial inspiration." The team tried to port it to Workers, then built its own design. | Matches (starting point only) |
| About 30 MB of memory, under 1/10 of Chrome | 30 MB is the project's own number on test pages without rendering. Its own data gives 27 MB vs 190 MB, about 1/7. | Overstated |
| Cold start under 50 ms | Not in the README. An independent test measured 146 ms to the first page (Chrome: 340 ms). | No evidence |
| 57 MB Docker image | Matches the compressed size in the README. | Matches |
| Static HTML 51 ms, JS page 84 ms (Chrome 10 times slower) | Matches the README table, measured on the project's test pages. On 98 real pages, the median was 5.2 s, slower than Chrome's 2.1 s. | Conditional |
| Thousands of isolated sessions on a small server | No record measures thousands. The project's own test stops at 8 workers. | No evidence |
| Stealth: BoringSSL, random fingerprints, 3,520 tracker domains blocked | In the README. But you need the separate `-stealth` build. | Matches (separate build) |
| (Implied) It gets past bot detection | The docs say it cannot pass Cloudflare challenges or CAPTCHAs. An independent test passed 2 of 5 sites (Chrome: 3). | Overstated |
| No need to change Playwright or Puppeteer code | CDP is there. In an independent test, it passed only 10 of 17 Playwright tests. | Overstated |
| Screenshots, PDF, Markdown | In the rendering build. PDFs are images, so you cannot select the text. | Matches (PDF limit) |
| Free under Apache 2.0 | The LICENSE file is Apache-2.0. | Matches |

### Comparison with independent tests from the same period

All speed numbers in the post are the project's own measurements. Most come from test pages without rendering. We compared them with two independent tests from the same period.

The jacar.es test (2026-09-28, Obscura 0.2.3) confirmed the memory gap. With 8 sessions, Obscura used 132 MiB and Chrome used 1,038 MiB. That is about 1/8.

In the same test, all five real pages loaded slower than in Chrome. A GitHub repository page took 3,600 ms vs 477 ms. A Wikipedia article took 1,400 ms vs 447 ms.

Compatibility also differed. Of 17 Playwright tests, Chrome passed 17 and Obscura passed 10. A Shadow DOM click failed with no error. The tester concluded that the figures "confirm the direction, not the multipliers."

The GoLogin test (2026-11, Obscura 0.2.6) measured the rendering build. On 30 real pages, peak memory was 378 MB. The build without rendering used 137 MB. GoLogin sells browser profiles, so it has a commercial interest.

The memory claim holds up. The 10x speed holds only on test pages, and the "no code changes" claim goes too far.

## When to use what

| Situation | Use |
| --- | --- |
| You only pull text and links from many pages | Obscura (`scrape`, `--dump`) |
| Your agent clicks, types, and selects | Headless Chrome. With Obscura, check the result of each action |
| It goes inside a service and the license matters | Obscura (Apache-2.0). Lightpanda is AGPL |
| You need exact screenshots | Headless Chrome. Obscura's rendering can differ from Chromium |
| You do not want to run servers yourself | A hosted browser such as Cloudflare Browser Run (Kitesurf) |

## Sources

- [Original X post (jiege2288, 2026-12-20)](https://x.com/jiege2288/status/2134600195836973215)
- [Obscura GitHub repository](https://github.com/h4ckf0r0day/obscura)
- [Obscura benchmark repository](https://github.com/h4ckf0r0day/obscura-benchmark)
- [Obscura docs: Use with Playwright](https://github.com/h4ckf0r0day/obscura/blob/main/docs/Use-with-Playwright.md)
- [Cloudflare blog: Introducing Kitesurf (2026-08-06)](https://blog.cloudflare.com/kitesurf/)
- [jacar.es: Lightpanda vs Obscura benchmark (2026-10-21)](https://jacar.es/en/lightpanda-vs-obscura-headless-browser-benchmark/)
- [GoLogin: Obscura review (2026-11-12)](https://gologin.com/blog/obscura-review/)
- [wavect.io: Obscura analysis (2026-09-02)](https://wavect.io/blog/obscura-rust-browser-ai-agents/)
- [Lightpanda GitHub repository](https://github.com/lightpanda-io/browser)

## Related

- [[trends/strix|Strix: An Open-Source Team of AI Agents That Attacks Your Own App]]
- [[trends/google-ax|AX: Declare One Agent Task in a Single YAML File]]
- [[trends/openai-dots|OpenAI dots: an always-on agent inside the subscription]]

