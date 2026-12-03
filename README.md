<a href="https://shazmoghaddam.github.io"><img src="assets/banner.png" alt="Shaz Moghaddam. Data scientist building B2B data platforms in Python. London, UK. shazmoghaddam.github.io, linkedin.com/in/shazmoghaddam" width="100%"></a>

# Hi, I'm Shaz

Python Developer · Data Scientist · AI & ML, based in London. I build data platforms that take messy, real-world input and turn it into something deployed, tested and usable: LLM-powered document extraction, ML anomaly detection, and analytics dashboards on FastAPI and Plotly Dash.

Trained through Imperial College London's Data Science Bootcamp (96% average). I also publish open-source tools, including [Bezel Film](https://github.com/ShazMoghaddam/bezel-film), which lets any coding agent make short narrated films in code, and [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts), a charting library for the web and Python, with four packages on npm and one on PyPI. Recent data work includes [Wall Street in Charts](https://github.com/ShazMoghaddam/wall-street-in-charts), six Wall Street giants from their SEC filings with Monte Carlo scenarios to 2035. Looking for ML/AI engineering and data roles in London, remote or internationally.

[Portfolio](https://shazmoghaddam.github.io) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/) · [DEV](https://dev.to/shazmoghaddam) · [Medium](https://medium.com/@shaz.moghaddam) · [Reddit](https://www.reddit.com/user/Aggravating_Pie2373/) · shaz.moghaddam@gmail.com

---

## Featured projects

My commercial products, LedgerLet, PerilMap, VoltEdge, VoltScope, ClinIQ and SalaryAxis, are published under [Moghaddam Labs](https://github.com/Moghaddam-Labs).

### [LedgerLet](https://ledgerlet.onrender.com): Making Tax Digital for UK landlords

Making Tax Digital for Income Tax means many UK landlords now have to keep digital records and send HMRC an update every quarter. LedgerLet keeps their property records and files those cumulative quarterly updates straight to HMRC. Landlords add income and expenses by hand or import a bank statement CSV through a two-step preview that blocks duplicate rows. Every figure is stored as integer pence and mapped to HMRC's property headings, with joint ownership shares and mortgage interest handled the way HMRC requires.

It connects to HMRC over OAuth with encrypted tokens, sends validated fraud prevention headers, checks obligations and deadlines, and keeps an append-only audit trail of every submission. It's a modular monolith with a React and TypeScript frontend whose types are generated from the API, and a CI gate of 600+ automated tests, including browser tests with accessibility checks at phone, tablet and laptop sizes. I also open-sourced its UX documentation approach as [ux-boards](https://github.com/ShazMoghaddam/ux-boards).

600+ tests · Auth0 sign-in (UK region) · [Live demo](https://ledgerlet.onrender.com), running end to end on HMRC's sandbox

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `React` `TypeScript` `Vite` `Auth0` `HMRC MTD API` `Playwright` `GitHub Actions` `Docker`

### [PerilMap](https://perilmap.vercel.app): climate risk around a home, before the insurance quote

Find a postcode, mark a home on the map and see how exposed the area is to flooding from rivers and sea and from surface water, with risk bands, the distance to each flood zone and plain-English explanations. It also covers subsidence and summer heat across London, and says plainly what it doesn't cover, so a gap in the data can never look like a low risk.

The core knows nothing about any real place: each region and peril is a plug-in that must say what its result means, how sure it is, what to do next and where the data came from. It runs on Environment Agency flood data, with a FastAPI service on Google Cloud Run in London and a Next.js site on Vercel. Privacy is designed in: no cookies or tracking, locations never appear in web addresses or logs, and postcode lookups are proxied so the lookup service never sees who's searching. The site follows WCAG 2.2 AA, and every flood level has a name and a pattern as well as a colour.

300+ tests · [Live site](https://perilmap.vercel.app) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`Python` `FastAPI` `NumPy` `rasterio` `Next.js` `React` `TypeScript` `MapLibre` `Bezel Charts` `Google Cloud Run` `Vercel` `Playwright` `GitHub Actions`

### [Wall Street in Charts](https://shazmoghaddam.github.io/wall-street-in-charts/): six Wall Street giants, from SEC filings to 2035

JPMorgan Chase, Goldman Sachs, Morgan Stanley, BlackRock, Vanguard and State Street, told through their SEC filings from 2015 to 2025. One pipeline pulls company results, segment figures, earnings releases and 13F holdings from the SEC, plus rates and market levels from FRED, and builds a one-page report of nine findings and 43 charts in light and dark. JPMorgan's revenue nearly doubled to $182.4bn, BlackRock's assets tripled to $14.0 trillion, and the Big Three now hold 18.6% of all US public company shares, up from 14.9%.

Forecasts to 2030 and 2035 come from simple driver models and 10,000 Monte Carlo runs with a fixed seed, shown as fan charts of bad, middling and good scenarios. In a backtest trained to 2020, what actually happened in 2021 to 2025 fell inside the range 78% of the time. Every figure and sentence is worked out in code, and the tests fail if a data refresh makes a sentence untrue. Not financial advice.

9 findings · 43 charts · [Live report](https://shazmoghaddam.github.io/wall-street-in-charts/) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`Python` `pandas` `SEC EDGAR` `FRED` `Monte Carlo` `Bezel Charts` `pytest` `GitHub Actions`

### [VoltEdge](https://github.com/Moghaddam-Labs/voltedge): energy intelligence platform

Multi-site energy monitoring with per-site isolation forest anomaly detection, causal root-cause analysis using the PC algorithm, Scope 2 emissions reporting, and a Claude assistant that answers questions like "what caused the spike at the London factory last Thursday?" Runs on 90 days of simulated data across four site types.

911 tests · JWT auth with role-based access · [Live demo](https://voltedge-1k6q.onrender.com) (free tier, give it up to a minute to wake up)

`Python` `FastAPI` `Plotly Dash` `scikit-learn` `NetworkX` `Claude API` `Docker`

### [VoltScope](https://github.com/Moghaddam-Labs/voltscope): LLM extraction and validation for UK energy bills

Commercial energy bills arrive as PDFs and phone photos in every layout you can imagine. VoltScope sends each one to Claude for schema-constrained extraction into a fixed Pydantic model, then runs deterministic checks the LLM shouldn't be trusted with: MPAN digit counts, subtotal and VAT reconciliation, duplicate charges, estimated reads and contract renewal windows.

The design principle is simple: the LLM does the reading, plain Python does the checking. 50 golden-file tests on real anonymised supplier bills keep the extraction honest.

`Python` `FastAPI` `Claude API` `Pydantic` `SQLite` `Docker`

### [ClinIQ](https://github.com/Moghaddam-Labs/cliniq): clinical trial site performance

Tracks enrolment velocity, site risk scores and protocol deviations for mid-sized CROs, with an AI insights layer on top. Built in five phases with 496 tests.

`Python` `FastAPI` `Plotly Dash` `SQLAlchemy` `scikit-learn` `spaCy` `Claude API`

### [SalaryAxis](https://github.com/Moghaddam-Labs/salaryaxis): UK salary benchmarks from ONS data

Takes ONS Annual Survey of Hours and Earnings data, adjusts it for CPI inflation, and serves salary benchmarks by region and occupation through a REST API and React dashboard, including gender pay gap trends over time.

`Python` `Flask` `pandas` `SciPy` `React` `Docker`

### [CVLens](https://github.com/ShazMoghaddam/CVLens): NLP CV analyser

Parses PDF and Word CVs, detects sections, extracts skills with spaCy and generates readable quality feedback.

`Python` `spaCy` `PyMuPDF` `python-docx`

### [Lending Club](https://github.com/ShazMoghaddam/Lending_Club_Loan_Project): loan default prediction

Logistic regression model predicting loan default risk on Lending Club data. With balanced class weights it catches 59% of defaults across 451,786 held-out loans, at 21% precision, so it works as a first-pass risk flag rather than an approval decision.

`Python` `pandas` `scikit-learn`

---

## Open source

**[Bezel Film](https://github.com/ShazMoghaddam/bezel-film):** your coding agent can now make narrated films in code. [![npm](https://img.shields.io/npm/v/bezel-film?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-film) Describe a film to any coding agent, such as Claude Code, Cursor or Codex, and it writes each scene in code; Bezel Film adds a natural voiceover, captions, charts, music and sound effects, and renders it. 21 styles, from whiteboard and chalkboard to pop-up book, manga, origami and neon, plus timelines, roadmaps and world maps, with Bezel Charts built in. One command makes every version for TikTok, Reels, Shorts, LinkedIn, X and YouTube, each with its own cover image. Point it at a repo or README and it drafts a film about the project. Everything runs on your own computer after a one-time setup, with no accounts or API keys, and its own promo film was made with it. `npx bezel-film init` · [npm](https://www.npmjs.com/package/bezel-film) · [How I built it](https://dev.to/shazmoghaddam/i-built-bezel-film-your-coding-agent-can-now-make-narrated-films-in-code-1hc)

`Node.js` `TypeScript` `Playwright` `ffmpeg` `Kokoro TTS` `Bezel Charts` `npm`

**[Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts):** charts that look finished the moment you add them. [![npm](https://img.shields.io/npm/v/bezel-charts?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-charts) [![PyPI](https://img.shields.io/pypi/v/bezel-charts?label=PyPI&color=16A884)](https://pypi.org/project/bezel-charts/) Eighteen chart tiles drawn in pure SVG, each one HTML tag: sparklines, lines with real date axes and log scales, fan charts with shaded forecast ranges, areas, bars, bars and a line on two axes, waterfalls, histograms, box plots, a scatter plot with a trend line and Pearson's r, a treemap, a matrix, rings, donuts, gauges, progress bars, bullet charts and an activity heatmap. Build a chart in the Studio from a CSV, Excel or JSON file, paste one line into any site, or export it as a static SVG for a README or slide. Data can be set straight from JavaScript, and clicks on any bar, point or slice fire events, from the mouse or the keyboard. Light and dark themes, any locale, accessible to screen readers, about 35 kB gzipped for all eighteen, with no dependencies.

The same eighteen charts are a Python package: `pip install bezel-charts`, then one line draws a chart straight from a pandas DataFrame, in a notebook or saved as an SVG. The Python output is tested byte for byte against the browser version in CI, npm and PyPI always ship the same version, and releases publish themselves from a Git tag with npm provenance. A shared workflow redraws the charts in the 14 repos that use it whenever it updates. [Live Studio](https://shazmoghaddam.github.io/bezel-charts/site/) · [npm](https://www.npmjs.com/package/bezel-charts) · [PyPI](https://pypi.org/project/bezel-charts/) · [How I built it](https://dev.to/shazmoghaddam/charts-that-look-finished-the-moment-you-add-them-54jd)

`JavaScript` `Web Components` `SVG` `Python` `pandas` `npm` `PyPI`

**[Hunchy](https://github.com/ShazMoghaddam/hunchy):** a free quiz for any get-together. 2,300+ questions in 18 subjects, and every answer shows a short fact and its source: country and science facts are only used where two independent datasets agree, maths is worked out by code, and anything that can change says when it was last checked. Higher or lower, yes or no, or pick one, with a daily ten that's the same for everyone, three lives, and Hunch-off for up to six players on one phone, plus 200 original jokes between rounds. It works offline as an installable web app and updates itself, with dark and light looks, keyboard play and screen reader support, and no accounts or tracking. Automated tests check every question, answer and joke on each pull request. [Play it](https://shazmoghaddam.github.io/hunchy/)

`JavaScript` `HTML` `CSS` `Service Worker` `Python` `pytest` `GitHub Actions`

**[Website Blueprint](https://github.com/ShazMoghaddam/website-blueprint):** a living blueprint for building modern websites for any business, big or small. Eleven chapters cover what visitors see and use, the owner dashboard behind it, modern features for 2026, when a platform like Shopify wins and when a custom build does, UK essentials, the journey from first call to launch, care and maintenance, how to pitch it, and a plain-English glossary of the terms developers and clients use. Three example businesses, a dog care company, a yoga studio and a primary school, run through every chapter, with phone screens in calm, vibrant and experimental styles. Every figure behind its 20 charts has a source, a link and the date it was last checked, and the tests stop an estimate passing as a fact. Built with my own open-source tools: Bezel Charts, Bezel, Orbs and KNOK. [Read it online](https://shazmoghaddam.github.io/website-blueprint/)

`Python` `Markdown` `Bezel Charts` `SVG` `pytest` `GitHub Actions`

**[Bezel](https://github.com/ShazMoghaddam/bezel):** open-source clock, calendar and weather tiles, inspired by Apple's StandBy widgets. [![npm](https://img.shields.io/npm/v/bezel-tiles?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-tiles) Five zero-dependency web components drawn in vectors, so they look the same at 120 px or across a 4K screen, with a Studio to design a tile and share it as a link, automatic dark mode, live weather from Open-Meteo and `.ics` calendar feeds, plus a dual time zone clock with a metal frame and six watch faces, from scrambled numbers to a collage of words. `npm i bezel-tiles`, about 25 KB gzipped. [Live Studio](https://shazmoghaddam.github.io/bezel/site/) · [npm](https://www.npmjs.com/package/bezel-tiles) · [How I built it](https://dev.to/shazmoghaddam/apple-took-a-bite-out-of-theirs-so-i-made-the-whole-apple-bezel-open-source-clock-calendar-and-3o72)

`JavaScript` `Web Components` `SVG` `Container Queries`

**[World Map](https://github.com/ShazMoghaddam/world-map):** an interactive choropleth map of 172 countries across seven data layers, including GDP per capita, HDI, CO₂ per capita, life expectancy and internet use. Filter by region or political group (EU, G20, NATO, BRICS+), import your own CSV or JSON, share a view as a link or embed it with a JavaScript API. One HTML file, no dependencies, full keyboard navigation and dark mode. [Live demo](https://shazmoghaddam.github.io/world-map)

`JavaScript` `SVG` `HTML5`

**[ux-boards](https://github.com/ShazMoghaddam/ux-boards):** turn one YAML file into UX documentation boards (information architecture, navigation by screen size, wireframes and a visual system with WCAG contrast checks), exported as HTML, PDF and PNG. [Live examples](https://shazmoghaddam.github.io/ux-boards/)

`Python` `Jinja2` `Playwright` `GitHub Actions`

**[Orbs](https://github.com/ShazMoghaddam/orbs):** morphing dot animations for the web. [![npm](https://img.shields.io/npm/v/@shazmoghaddam/orbs?label=npm&color=CB3837)](https://www.npmjs.com/package/@shazmoghaddam/orbs) Twenty shapes, from a Fibonacci sphere to a vortex, an iris and a figure of eight, and any shape morphs into any other. Draw them as dots or as glowing lines, make them dance to music or a microphone, and drive them with named states such as thinking, success and error for loaders and AI assistants. Design an orb in the Studio and export it as MP4, GIF or PNG, or open it full screen as a desk display. `npm i @shazmoghaddam/orbs`, with TypeScript types and React and Vue examples. One file, about 11 KB gzipped, no dependencies, with support for reduced motion and keyboard use. [Live Studio](https://shazmoghaddam.github.io/orbs/) · [npm](https://www.npmjs.com/package/@shazmoghaddam/orbs) · [How I built it](https://dev.to/shazmoghaddam/how-i-built-morphing-dot-animations-with-plain-canvas-no-libraries-5-kb-127h)

`JavaScript` `Canvas` `TypeScript` `Web Audio` `npm`

**[Strata Symbol Kit](https://github.com/ShazMoghaddam/strata-symbols):** 183 layered-line symbols, letters and numbers for designers. Adjust the line count, angle and colour in the browser, then export clean SVG, PNG or a full sprite. [Live editor](https://shazmoghaddam.github.io/strata-symbols/)

`JavaScript` `Python` `SVG`

---

## Data projects and community

**[World in Charts](https://github.com/ShazMoghaddam/world-in-charts):** 23 researched top-10 lists of the world's records, from the oldest trees, longest rivers and deepest lakes to volcanoes, ocean trenches, the tallest buildings and the longest bridges, each drawn with a Bezel Charts chart. Every figure has a source, every ranking says exactly how it was measured, and every entry is marked by how sure we can be about it, so disputed records like the Nile and the Amazon say so. It comes with a three-minute film made with Bezel Film, and its data also feeds new questions in Hunchy.

`Python` `pandas` `Bezel Charts` `GitHub Actions`

**[Energy & the Economy](https://github.com/ShazMoghaddam/europe-energy-economy):** a free data challenge about Europe's energy since 2010: what it costs, where it comes from, who pays and how fast it's changing, through Russia's invasion of Ukraine in 2022 and war in the Gulf in 2026. Its State of Europe's Energy report of eleven findings and 25 charts redraws itself: every week a GitHub Actions job downloads the latest Eurostat, FRED and Our World in Data figures, tests them, and opens a pull request when anything changes. At launch it showed Russia's share of the EU's imported gas falling from 41% to 11%, gas at 11.8 times its normal price in August 2022, and wind now making more of the EU's electricity than gas. Every chart is drawn with Bezel Charts. January 2027: two shocks.

`Python` `pandas` `Bezel Charts` `GitHub Actions` `pytest` `Eurostat` `FRED` `Our World in Data`

**[Jobs & the Economy](https://github.com/ShazMoghaddam/uk-jobs-economy):** a free UK data challenge about jobs, unemployment and pay, and the bigger sibling of House Prices. Its State of UK Jobs report of eight findings redraws itself: every week a GitHub Actions job downloads 33 ONS series and HMRC payroll data, tests it, and opens a pull request with fresh charts after each ONS release. At launch it showed long-term sickness up 620,000 since Covid, youth unemployment at 15.6%, and survey and payroll data pointing in opposite directions. Every chart is drawn with Bezel Charts. December 2026: where did the workers go?

`Python` `pandas` `Bezel Charts` `GitHub Actions` `pytest` `ONS` `HMRC`

**[House Prices & the Economy](https://github.com/ShazMoghaddam/uk-house-prices-economy):** a free monthly UK data challenge on how house prices rise and fall with jobs, pay, interest rates and the cost of living. Each month brings one plain-English question, free government data and three levels from beginner to expert. Anyone can take part by opening a pull request. November 2026: booms and busts.

`Python` `pandas` `matplotlib` `UK House Price Index` `ONS`

**[Top 50 Universities 2027](https://github.com/ShazMoghaddam/top-universities-2027):** the world's top 50 universities from the THE World University Rankings 2027, with each one's location, score and what it's best known for. One Python script turns a CSV into a designed PDF carousel for LinkedIn and 1080×1350 slides for Instagram, and a check script confirms every figure in the PDF matches the data.

`Python` `Playwright` `SVG` `GitHub Actions`

---

## Writing

**Technical, on [DEV](https://dev.to/shazmoghaddam)**

- [I built Bezel Film: your coding agent can now make narrated films in code](https://dev.to/shazmoghaddam/i-built-bezel-film-your-coding-agent-can-now-make-narrated-films-in-code-1hc)
- [Charts that look finished the moment you add them: Bezel Charts](https://dev.to/shazmoghaddam/charts-that-look-finished-the-moment-you-add-them-54jd)
- [Apple took a bite out of theirs, so I made the whole apple: Bezel, open-source clock, calendar and weather web components](https://dev.to/shazmoghaddam/apple-took-a-bite-out-of-theirs-so-i-made-the-whole-apple-bezel-open-source-clock-calendar-and-3o72)
- [How I built morphing dot animations with plain canvas, no libraries (5 KB)](https://dev.to/shazmoghaddam/how-i-built-morphing-dot-animations-with-plain-canvas-no-libraries-5-kb-127h)

**Personal essays, on [Medium](https://medium.com/@shaz.moghaddam)**

Reflections on becoming, connection, and the things that stay with you.

- [Co-Evolving](https://medium.com/@shaz.moghaddam/co-evolving-5e9567d9bcfb): on AI, socialising, and the quiet search for connection
- [The Weight of Enough](https://medium.com/@shaz.moghaddam/the-weight-of-enough-c338ef1df0e2): on consumption, pace, and what it means to have enough
- [One Ear, Two Kids, and Fifty Pints of Gratitude](https://medium.com/@shaz.moghaddam/one-ear-two-kids-and-fifty-pints-of-gratitude-328e444b2126): on hearing loss, fatherhood, and counting what counts
- [The Road Is Always Calling](https://medium.com/@shaz.moghaddam/the-road-is-always-calling-252fc652420f): on riding, growing up, and the things we pass on
- [Building Resilience in the Face of Change](https://medium.com/@shaz.moghaddam/building-resilience-in-the-face-of-change-d2f7bc777314): continuing forward when life doesn't go to plan
- [The Art of Unlearning](https://medium.com/@shaz.moghaddam/the-art-of-unlearning-1b14d5be3985): letting go of what no longer fits
- [The Art of Becoming](https://medium.com/@shaz.moghaddam/the-art-of-becoming-440d736a68fc): growth, identity, and the person you're still becoming

---

## What I work with

`Python` `pandas` `NumPy` `Matplotlib` `Jupyter` `scikit-learn` `Monte Carlo simulation` `spaCy` `SQL` `PostgreSQL` `SQLite` `SQLAlchemy` `Alembic` `FastAPI` `Flask` `Plotly Dash` `Next.js` `Streamlit` `Bezel Charts` `Pydantic` `JavaScript` `TypeScript` `Node.js` `React` `Kotlin` `Flutter` `Docker` `ffmpeg` `Git` `pytest` `GitHub Actions` `Playwright` `Claude API` `Google Cloud Run` `Vercel` `Render` `Railway`

---

## Android apps

Seven apps published on Google Play, all free:

| App | What it does |
|---|---|
| [SearchWars](https://play.google.com/store/apps/details?id=com.searchwars.app) | Higher-or-lower game: which gets more Google searches? 3,187 questions across 11 categories. Built in Flutter |
| [World Builders](https://play.google.com/store/apps/details?id=com.shazmoghaddam.worldbuilders) | Open sandbox for shaping and growing a world at your own pace |
| [Math Adventure](https://play.google.com/store/apps/details?id=com.shazmoghaddam.mathadventure) | Story-led maths challenges for children aged 3 to 11 |
| [Bingo Maths](https://play.google.com/store/apps/details?id=com.ShazMoghaddam.bingomaths) | Maths practice with bingo mechanics |
| [Split Flap World Clock](https://play.google.com/store/apps/details?id=com.ShazMoghaddam.splitflapworldclock) | A split-flap departure board of live world clocks, 300+ cities |
| [Animated Month Wallpaper](https://play.google.com/store/apps/details?id=com.ShazMoghaddam.animatedmonthwallpaper) | Minimal live wallpaper showing the month, with a live clock |
| [Animated Weekday Wallpaper](https://play.google.com/store/apps/details?id=com.ShazMoghaddam.animatedweeklywallpaper) | Minimal live wallpaper showing the day of the week, with a live clock |

`Kotlin` `Java` `Flutter` `Android`

---

## Also built

A developer field kit with a live site: [dev, decoded.](https://shazmoghaddam.github.io/dev-decoded/) brings plain-English guides to tech acronyms, HTTP status codes and headers and Python errors together with cron and regex explainers and ten printable cheat sheets ([source](https://github.com/ShazMoghaddam/dev-decoded)).

I also design and sell digital products, including generative artwork like KNOK Matrix and Typography Digits, on [Gumroad](https://shazmogh.gumroad.com/), Envato and Lemon Squeezy: 29 digital products and 60+ projects in all. Everything is on [my website](https://shazmoghaddam.github.io).

---

Open to full-time, contract and freelance work. If you're building something with data or LLMs, I'd like to hear about it.

---

Created by **Shaz Moghaddam** · London\
[Website](https://shazmoghaddam.github.io/) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/)
