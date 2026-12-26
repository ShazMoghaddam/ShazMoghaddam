<a href="https://shazmoghaddam.github.io"><img src="assets/banner.png" alt="Shaz Moghaddam. Data scientist building B2B data platforms in Python. London, UK. shazmoghaddam.github.io, linkedin.com/in/shazmoghaddam" width="100%"></a>

# Hi, I'm Shaz

Python Developer · Data Scientist · AI & ML, based in London. I build data platforms that take messy, real-world input and turn it into something deployed, tested and usable: LLM-powered document extraction, ML anomaly detection, climate risk mapping and analytics dashboards on FastAPI, Plotly Dash and Next.js.

Trained through Imperial College London's Data Science Bootcamp (96% average). Alongside my commercial work under [Moghaddam Labs](https://github.com/Moghaddam-Labs), I publish open-source tools on npm and PyPI, learning apps for children, and data reports where every figure is worked out in code and checked by tests.

[![Portfolio](https://img.shields.io/badge/Portfolio-shazmoghaddam.github.io-111827?style=flat-square)](https://shazmoghaddam.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shazmoghaddam-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shazmoghaddam/)
[![DEV](https://img.shields.io/badge/DEV-shazmoghaddam-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/shazmoghaddam)
[![Medium](https://img.shields.io/badge/Medium-essays-000000?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@shaz.moghaddam)
[![Reddit](https://img.shields.io/badge/Reddit-u%2FAggravating__Pie2373-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/user/Aggravating_Pie2373/)
[![Email](https://img.shields.io/badge/Email-shaz.moghaddam%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:shaz.moghaddam@gmail.com)

**At a glance:** 70+ projects · 7 apps on Google Play · 5 open-source packages on npm and PyPI · 30+ digital products

Have a look around. If something here helps with your own project, a star is always appreciated, and if you spot something I could do better, [please tell me](#get-involved).

---

## Contents

[Featured projects](#featured-projects) · [Open source](#open-source) · [Android apps](#android-apps) · [Data projects](#data-projects-and-community) · [Writing](#writing) · [What I work with](#what-i-work-with) · [Get involved](#get-involved)

---

## Featured projects

LedgerLet, PerilMap, VoltEdge and VoltScope are commercial products published under [Moghaddam Labs](https://github.com/Moghaddam-Labs).

### [LedgerLet](https://ledgerlet.onrender.com) · Making Tax Digital for UK landlords

Making Tax Digital for Income Tax means many UK landlords now have to keep digital records and send HMRC an update every quarter. LedgerLet keeps their property records and files those quarterly updates straight to HMRC. Landlords add income and expenses by hand or import a bank statement CSV through a two-step preview that blocks duplicate rows. Every figure is stored as integer pence and mapped to HMRC's property headings, with joint ownership shares and mortgage interest handled the way HMRC requires.

It connects to HMRC over OAuth with encrypted tokens, sends validated fraud prevention headers, checks obligations and deadlines, and keeps an append-only audit trail of every submission. A React and TypeScript frontend gets its types generated from the API, and a CI gate of 600+ tests includes browser tests with accessibility checks at phone, tablet and laptop sizes. Its UX documentation approach is open source as [ux-boards](https://github.com/ShazMoghaddam/ux-boards).

**600+ tests** · Auth0 sign-in (UK region) · [Live demo](https://ledgerlet.onrender.com), running end to end on HMRC's sandbox

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `React` `TypeScript` `Vite` `Auth0` `HMRC MTD API` `Playwright` `GitHub Actions` `Docker`

### [PerilMap](https://perilmap.vercel.app) · climate risk around a home, before the insurance quote

Find a postcode, mark a home on the map and see how exposed the area is to flooding from rivers, sea and surface water, with risk bands, the distance to each flood zone and plain-English explanations. It also covers subsidence and summer heat across London, and says plainly what it doesn't cover, so a gap in the data can never look like a low risk.

The core knows nothing about any real place: each region and peril is a plug-in that must say what its result means, how sure it is, what to do next and where the data came from. It runs on Environment Agency flood data, with a FastAPI service on Google Cloud Run in London and a Next.js site on Vercel. No cookies or tracking, locations never appear in web addresses or logs, and postcode lookups are proxied so the lookup service never sees who's searching. The site follows WCAG 2.2 AA, and every flood level has a name and a pattern as well as a colour.

**300+ tests** · [Live site](https://perilmap.vercel.app) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`Python` `FastAPI` `NumPy` `rasterio` `Next.js` `React` `TypeScript` `MapLibre` `Bezel Charts` `Google Cloud Run` `Vercel` `Playwright` `GitHub Actions`

### [Wall Street in Charts](https://shazmoghaddam.github.io/wall-street-in-charts/) · six Wall Street giants, from SEC filings to 2035

JPMorgan Chase, Goldman Sachs, Morgan Stanley, BlackRock, Vanguard and State Street, told through their SEC filings from 2015 to 2025. One pipeline pulls company results, segment figures, earnings releases and 13F holdings from the SEC, plus rates and market levels from FRED, and builds a one-page report of nine findings and 40+ charts in light and dark. JPMorgan's revenue nearly doubled to $182.4bn, BlackRock's assets tripled to $14.0 trillion, and the Big Three now hold 18.6% of all US public company shares, up from 14.9%.

Forecasts to 2030 and 2035 come from simple driver models and 10,000 Monte Carlo runs with a fixed seed, shown as fan charts of bad, middling and good scenarios. In a backtest trained to 2020, what actually happened in 2021 to 2025 fell inside the range 78% of the time. Every figure and sentence is worked out in code, and the tests fail if a data refresh makes a sentence untrue. Not financial advice.

**9 findings · 40+ charts** · [Read the report](https://shazmoghaddam.github.io/wall-street-in-charts/) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`Python` `pandas` `SEC EDGAR` `FRED` `Monte Carlo` `Bezel Charts` `pytest` `GitHub Actions`

### [Global Aviation in Charts](https://shazmoghaddam.github.io/global-aviation-in-charts/) · thirty years of flying, and where it goes next

Who flies, where, on which airlines, and what it costs the climate, told in ten chapters styled as an airport departures board. One pipeline brings together open data from the World Bank, Eurostat, the OECD, the SEC and national aviation authorities, plus hand-collected airport and airline figures where every row has a source. Flying per person more than doubled from 1995 to 2019. CO2 per passenger-km fell 47% over the same years, yet aviation's total CO2 still rose 81%.

Scenarios to 2035 and 2045 are shown as ranges, not promises: about 8.4 billion passengers in 2035 in the central case. Each finding says what the data shows, what it doesn't and what's uncertain. Missing years stay missing, and the build stops if the text says something the data no longer supports.

**10 chapters · 40+ charts** · [Read the report](https://shazmoghaddam.github.io/global-aviation-in-charts/) · [Code and one-minute film](https://github.com/ShazMoghaddam/global-aviation-in-charts) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`Python` `World Bank` `Eurostat` `OECD` `SEC EDGAR` `Forecasting` `Bezel Charts` `pytest` `GitHub Actions`

### Three to play in your browser

Free, no sign-up, and they work on any screen. Pick a picture to open one.

<p align="center">
  <a href="https://shazmoghaddam.github.io/mathling/"><img src="https://raw.githubusercontent.com/ShazMoghaddam/mathling/main/docs/social-preview.png" alt="Open Mathling: maths practice that explains every mistake" width="32%"></a>
  <a href="https://shazmoghaddam.github.io/hunchy/"><img src="https://raw.githubusercontent.com/ShazMoghaddam/hunchy/main/assets/social-preview.png" alt="Play Hunchy: a free quiz for any get-together" width="32%"></a>
  <a href="https://shazmoghaddam.github.io/hifi-arcade/"><img src="https://raw.githubusercontent.com/ShazMoghaddam/hifi-arcade/main/media/social-preview.jpg" alt="Play Hi-Fi Arcade: retro games in a car dash, a woodgrain TV and a pocket handheld" width="32%"></a>
</p>

### [Mathling](https://github.com/ShazMoghaddam/mathling) · maths practice for Key Stage 2 that explains every mistake

A free web app covering the whole Key Stage 2 maths curriculum, Years 3 to 6, built to follow the National Curriculum in England: 210+ skills across place value, the four operations, fractions, decimals and percentages, measurement, shape and angles, statistics, ratio and algebra, and problem solving, plus a Times tables screen. When an answer isn't right, Mathling explains the mistake the child actually made ("you counted each step as 10"), gives a hint and another go, then walks through the method. Right answers get a short line on why, so a lucky guess still teaches something.

Every skill quotes its programme of study statement word for word, and the DfE's ready-to-progress criteria come up more often in practice. On every pull request the tests generate 3,000+ questions per skill and work each answer out again a second, separate way. Up to 40 players on one device for a classroom, a grown-up corner for parents and teachers, WCAG AA contrast checked by the tests, works offline, and nothing leaves the device. The README explains each design decision and why.

**210+ skills · v1.0.0** · [Open Mathling](https://shazmoghaddam.github.io/mathling/) · charts drawn with [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts)

`JavaScript` `HTML` `CSS` `Service Worker` `Bezel Charts` `Node.js` `GitHub Actions`

### [Hunchy](https://github.com/ShazMoghaddam/hunchy) · a free quiz for any get-together

2,300+ questions in 18 subjects, and every answer shows a short fact and its source: country and science facts are only used where two independent datasets agree, maths is worked out by code, and anything that can change says when it was last checked. Higher or lower, yes or no, or pick one, with a daily ten that's the same for everyone, three lives, and Hunch-off for up to six players on one phone, plus original jokes between rounds. It works offline as an installable web app and updates itself, with dark and light looks, keyboard play and screen reader support, and no accounts or tracking. Automated tests check every question, answer and joke on each pull request.

**2,300+ questions** · [Play it](https://shazmoghaddam.github.io/hunchy/) · sibling app to Mathling

`JavaScript` `HTML` `CSS` `Service Worker` `Python` `pytest` `GitHub Actions`

### [Hi-Fi Arcade](https://github.com/ShazMoghaddam/hifi-arcade) · bring back the 70s

Four small, Atari-style games that live inside retro hardware: a 70s car dashboard, a woodgrain TV and a pocket handheld. Tune the FM radio, turn the channel knob or press GAME to choose between Lane Runner, Brick Burst, Moon Hop and Chopper, switch looks mid-game, and share your score as a card in the look you played in.

The games are simple on purpose, because the design is the point: each device has its own fonts, layout and colours. Underneath it's modern, plain JavaScript with no dependencies. It installs like an app, plays offline and fits any screen, and automated tests check the games are fair, including an autopilot that lands on 30 different moons.

**4 games · 3 looks** · [Play it](https://shazmoghaddam.github.io/hifi-arcade/) · free, in your browser

`JavaScript` `Canvas` `HTML` `CSS` `Service Worker` `Node.js` `GitHub Actions`

### [VoltEdge](https://github.com/Moghaddam-Labs/voltedge) · energy intelligence platform

Multi-site energy monitoring with per-site isolation forest anomaly detection, causal root-cause analysis using the PC algorithm, Scope 2 emissions reporting, and a Claude assistant that answers questions like "what caused the spike at the London factory last Thursday?" Runs on 90 days of simulated data across four site types.

**900+ tests** · JWT auth with role-based access · [Live demo](https://voltedge-1k6q.onrender.com) (free tier, give it up to a minute to wake up)

`Python` `FastAPI` `Plotly Dash` `scikit-learn` `NetworkX` `Claude API` `Docker`

### [VoltScope](https://github.com/Moghaddam-Labs/voltscope) · LLM extraction and validation for UK energy bills

Commercial energy bills arrive as PDFs and phone photos in every layout you can imagine. VoltScope sends each one to Claude for schema-constrained extraction into a fixed Pydantic model, then runs deterministic checks the LLM shouldn't be trusted with: MPAN digit counts, subtotal and VAT reconciliation, duplicate charges, estimated reads and contract renewal windows. The design principle is simple: the LLM does the reading, plain Python does the checking.

**50+ golden-file tests** on real anonymised supplier bills keep the extraction honest.

`Python` `FastAPI` `Claude API` `Pydantic` `SQLite` `Docker`

---

## Open source

Free, MIT-licensed tools I build and maintain. I use them in my own projects first, which is how most of their best features started.

### [Bezel Film](https://github.com/ShazMoghaddam/bezel-film) · your coding agent can now make narrated films in code

[![npm](https://img.shields.io/npm/v/bezel-film?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-film)

Describe a film to any coding agent, such as Claude Code, Cursor or Codex, and it writes each scene in code; Bezel Film adds a natural voiceover, captions, charts, music and sound effects, and renders it. 20+ styles, from whiteboard and chalkboard to pop-up book, manga, origami and neon, plus timelines, roadmaps and world maps, with Bezel Charts built in. One command makes every version for TikTok, Reels, Shorts, LinkedIn, X and YouTube, each with its own cover image. Point it at a repo or README and it drafts a film about the project. Everything runs on your own computer after a one-time setup, with no accounts or API keys, and its own promo film was made with it.

`npx bezel-film init` · [npm](https://www.npmjs.com/package/bezel-film) · [How I built it](https://dev.to/shazmoghaddam/i-built-bezel-film-your-coding-agent-can-now-make-narrated-films-in-code-1hc)

`Node.js` `TypeScript` `Playwright` `ffmpeg` `Kokoro TTS` `Bezel Charts` `npm`

### [Bezel Charts](https://github.com/ShazMoghaddam/bezel-charts) · charts that look finished the moment you add them

[![npm](https://img.shields.io/npm/v/bezel-charts?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-charts) [![PyPI](https://img.shields.io/pypi/v/bezel-charts?label=PyPI&color=16A884)](https://pypi.org/project/bezel-charts/)

20+ chart types drawn in pure SVG, each one HTML tag: sparklines, lines with real date axes and log scales, fan charts with shaded forecast ranges, bars, waterfalls, histograms, box plots, scatter plots with a trend line and Pearson's r, treemaps, donuts, gauges, bullet charts, activity heatmaps and more. Build a chart in the Studio from a CSV, Excel or JSON file, paste one line into any site, or export it as a static SVG for a README or slide. Light and dark themes, any locale, accessible to screen readers and keyboard users, with no dependencies.

The same charts are a Python package: `pip install bezel-charts`, then one line draws a chart straight from a pandas DataFrame. The Python output is tested byte for byte against the browser version in CI, npm and PyPI always ship the same version, and releases publish themselves from a Git tag with npm provenance. A shared workflow redraws the charts in the 10+ repos that use it whenever it updates.

[Live Studio](https://shazmoghaddam.github.io/bezel-charts/site/) · [npm](https://www.npmjs.com/package/bezel-charts) · [PyPI](https://pypi.org/project/bezel-charts/) · [How I built it](https://dev.to/shazmoghaddam/charts-that-look-finished-the-moment-you-add-them-54jd)

`JavaScript` `Web Components` `SVG` `Python` `pandas` `npm` `PyPI`

### [Bezel Diagram](https://github.com/ShazMoghaddam/bezel-diagram) · a diagram of your repo you can actually trust

[![npm](https://img.shields.io/npm/v/bezel-diagram?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-diagram)

Turns a repo into one clear picture of how it fits together, with a line of real code behind every arrow. Describe the repo in a short YAML file, or let Claude write the first draft for you to check. It draws the diagram in light and dark for your README, with a plain-English version for screen readers.

As a GitHub Action, it redraws the picture in the same pull request when the YAML changes, and warns you when the diagram may be out of date. Checking and drawing use no AI and send your code nowhere. LedgerLet, PerilMap, VoltEdge and VoltScope all use it.

`npx bezel-diagram` · [See an example](https://github.com/ShazMoghaddam/bezel-diagram#an-example) · [npm](https://www.npmjs.com/package/bezel-diagram)

`TypeScript` `Node.js` `SVG` `YAML` `Claude API` `GitHub Actions` `npm`

### [Orbs](https://github.com/ShazMoghaddam/orbs) · morphing dot animations for the web

[![npm](https://img.shields.io/npm/v/@shazmoghaddam/orbs?label=npm&color=CB3837)](https://www.npmjs.com/package/@shazmoghaddam/orbs)

20+ shapes, from a Fibonacci sphere to a vortex, an iris and a figure of eight, and any shape morphs into any other. Draw them as dots or glowing lines, make them dance to music or a microphone, and drive them with named states such as thinking, success and error for loaders and AI assistants. Design an orb in the Studio and export it as MP4, GIF or PNG, or open it full screen as a desk display. One file, about 11 KB gzipped, with TypeScript types, React and Vue examples, and support for reduced motion and keyboard use.

`npm i @shazmoghaddam/orbs` · [Live Studio](https://shazmoghaddam.github.io/orbs/) · [npm](https://www.npmjs.com/package/@shazmoghaddam/orbs) · [How I built it](https://dev.to/shazmoghaddam/how-i-built-morphing-dot-animations-with-plain-canvas-no-libraries-5-kb-127h)

`JavaScript` `Canvas` `TypeScript` `Web Audio` `npm`

### [Bezel](https://github.com/ShazMoghaddam/bezel) · clock, calendar and weather tiles, inspired by Apple's StandBy widgets

[![npm](https://img.shields.io/npm/v/bezel-tiles?label=npm&color=CB3837)](https://www.npmjs.com/package/bezel-tiles)

Five zero-dependency web components drawn in vectors, so they look the same at 120 px or across a 4K screen. A Studio to design a tile and share it as a link, automatic dark mode, live weather from Open-Meteo and `.ics` calendar feeds, plus a dual time zone clock with a metal frame and six watch faces, from scrambled numbers to a collage of words. About 25 KB gzipped.

`npm i bezel-tiles` · [Live Studio](https://shazmoghaddam.github.io/bezel/site/) · [npm](https://www.npmjs.com/package/bezel-tiles) · [How I built it](https://dev.to/shazmoghaddam/apple-took-a-bite-out-of-theirs-so-i-made-the-whole-apple-bezel-open-source-clock-calendar-and-3o72)

`JavaScript` `Web Components` `SVG` `Container Queries`

### More open source

| Project | What it is | Try it |
|---|---|---|
| **[Split-Flap World Clock](https://github.com/ShazMoghaddam/split-flap-world-clock)** | An airport departure board for the time in up to ten of 290 cities. Real two-half flap animations, synthesised flap sounds, a tint that warms through the evening, and a screen that stays awake. One file, works offline. | [Open the clock](https://shazmoghaddam.github.io/split-flap-world-clock/clock/) |
| **[Animated Weekdays](https://github.com/ShazMoghaddam/animated-weekdays-live-wallpaper)** | A live wallpaper of today's name in heavy letters that breathe. Seven languages including Persian, Japanese and Hebrew, five fonts, any colours. Works with Plash on Mac and Lively on Windows. | [Open the wallpaper](https://shazmoghaddam.github.io/animated-weekdays-live-wallpaper/wallpaper/) |
| **[Animated Months](https://github.com/ShazMoghaddam/animated-months-live-wallpaper)** | The sibling wallpaper for the month's name, with the same breathing letters, languages and setup. | [Open the wallpaper](https://shazmoghaddam.github.io/animated-months-live-wallpaper/wallpaper/) |
| **[Website Blueprint](https://github.com/ShazMoghaddam/website-blueprint)** | A living blueprint for building modern websites for any business: eleven chapters, three example businesses, 20 sourced charts, from the owner dashboard to pitching and launch. | [Read it online](https://shazmoghaddam.github.io/website-blueprint/) |
| **[World Map](https://github.com/ShazMoghaddam/world-map)** | An interactive choropleth of 170+ countries across seven data layers, with region and group filters, CSV or JSON import, shareable views and an embed API. One HTML file. | [Live demo](https://shazmoghaddam.github.io/world-map) |
| **[ux-boards](https://github.com/ShazMoghaddam/ux-boards)** | Turn one YAML file into UX documentation boards (information architecture, navigation, wireframes, visual system with WCAG contrast checks) as HTML, PDF and PNG. | [Live examples](https://shazmoghaddam.github.io/ux-boards/) |
| **[Strata Symbol Kit](https://github.com/ShazMoghaddam/strata-symbols)** | 180+ layered-line symbols, letters and numbers. Adjust lines, angle and colour, then export SVG, PNG or a full sprite. | [Live editor](https://shazmoghaddam.github.io/strata-symbols/) |

---

## Android apps

Seven apps on Google Play, all free with no ads. Here are my four favourites:

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ShazMoghaddam/searchwars"><img src="https://raw.githubusercontent.com/ShazMoghaddam/searchwars/main/assets/readme/banner.png" alt="SearchWars" width="100%"></a>
      <p><b><a href="https://github.com/ShazMoghaddam/searchwars">SearchWars</a></b><br>Which gets more Google searches? 3,000+ questions in 11 categories, a daily challenge, 2-player mode and a global leaderboard. Built in Flutter.</p>
      <a href="https://play.google.com/store/apps/details?id=com.searchwars.app"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="56"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ShazMoghaddam/world-builders"><img src="https://raw.githubusercontent.com/ShazMoghaddam/world-builders/main/assets/readme/banner.png" alt="World Builders" width="100%"></a>
      <p><b><a href="https://github.com/ShazMoghaddam/world-builders">World Builders</a></b><br>A learning game where every right answer earns bricks to grow your town. 420 questions across maths, reading, science and life skills, plus Daily Bingo. Built in Flutter.</p>
      <a href="https://play.google.com/store/apps/details?id=com.shazmoghaddam.worldbuilders"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="56"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ShazMoghaddam/Math-Adventure"><img src="https://raw.githubusercontent.com/ShazMoghaddam/Math-Adventure/main/assets/readme/banner.png" alt="Math Adventure" width="100%"></a>
      <p><b><a href="https://github.com/ShazMoghaddam/Math-Adventure">Math Adventure</a></b><br>Help Benny the bunny hop home through six worlds, from counting to division, with adaptive difficulty and review mode. Also <a href="https://shazmoghaddam.github.io/Math-Adventure/">plays in the browser</a>.</p>
      <a href="https://play.google.com/store/apps/details?id=com.shazmoghaddam.mathadventure"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="56"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ShazMoghaddam/bingo-maths"><img src="https://raw.githubusercontent.com/ShazMoghaddam/bingo-maths/main/assets/readme/banner.png" alt="Bingo Maths" width="100%"></a>
      <p><b><a href="https://github.com/ShazMoghaddam/bingo-maths">Bingo Maths</a></b><br>Times tables bingo: questions read aloud, tap the answer, complete a line. Three difficulty levels, timed and 2-player modes. Also <a href="https://shazmoghaddam.github.io/bingo-maths/">plays in the browser</a>.</p>
      <a href="https://play.google.com/store/apps/details?id=com.ShazMoghaddam.bingomaths"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="56"></a>
    </td>
  </tr>
</table>

`Flutter` `Dart` `Kotlin` `JavaScript` `PWA` `Firebase` `Android`

---

## Data projects and community

| Project | What it is |
|---|---|
| **[World in Charts](https://github.com/ShazMoghaddam/world-in-charts)** | 20+ researched top-10 lists of the world's records, from the oldest trees and longest rivers to the tallest buildings, each with a source and a note on how sure we can be. Comes with a film made with Bezel Film, and feeds new questions into Hunchy. |
| **[Energy & the Economy](https://github.com/ShazMoghaddam/europe-energy-economy)** | A free data challenge on Europe's energy since 2010. Its report redraws itself every week from Eurostat, FRED and Our World in Data, opening a pull request when anything changes. |
| **[Jobs & the Economy](https://github.com/ShazMoghaddam/uk-jobs-economy)** | A free UK data challenge on jobs, unemployment and pay. A weekly job downloads 30+ ONS series and HMRC payroll data, tests it and redraws the report after each release. |
| **[House Prices & the Economy](https://github.com/ShazMoghaddam/uk-house-prices-economy)** | A monthly UK data challenge on how house prices move with jobs, pay, interest rates and the cost of living, with beginner to expert levels. Anyone can take part with a pull request. |
| **[Top 50 Universities 2027](https://github.com/ShazMoghaddam/top-universities-2027)** | The THE World University Rankings top 50 turned into a designed LinkedIn PDF carousel and Instagram slides by one Python script, with a check that every figure matches the data. |

---

## Writing

**Technical, on [DEV](https://dev.to/shazmoghaddam)**

- [I built Bezel Film: your coding agent can now make narrated films in code](https://dev.to/shazmoghaddam/i-built-bezel-film-your-coding-agent-can-now-make-narrated-films-in-code-1hc)
- [Charts that look finished the moment you add them: Bezel Charts](https://dev.to/shazmoghaddam/charts-that-look-finished-the-moment-you-add-them-54jd)
- [Apple took a bite out of theirs, so I made the whole apple: Bezel, open-source clock, calendar and weather web components](https://dev.to/shazmoghaddam/apple-took-a-bite-out-of-theirs-so-i-made-the-whole-apple-bezel-open-source-clock-calendar-and-3o72)
- [How I built morphing dot animations with plain canvas, no libraries (5 KB)](https://dev.to/shazmoghaddam/how-i-built-morphing-dot-animations-with-plain-canvas-no-libraries-5-kb-127h)

**Personal essays, on [Medium](https://medium.com/@shaz.moghaddam)**: reflections on becoming, connection, and the things that stay with you.

- [Co-Evolving](https://medium.com/@shaz.moghaddam/co-evolving-5e9567d9bcfb): on AI, socialising, and the quiet search for connection
- [The Weight of Enough](https://medium.com/@shaz.moghaddam/the-weight-of-enough-c338ef1df0e2): on consumption, pace, and what it means to have enough
- [One Ear, Two Kids, and Fifty Pints of Gratitude](https://medium.com/@shaz.moghaddam/one-ear-two-kids-and-fifty-pints-of-gratitude-328e444b2126): on hearing loss, fatherhood, and counting what counts
- [The Road Is Always Calling](https://medium.com/@shaz.moghaddam/the-road-is-always-calling-252fc652420f): on riding, growing up, and the things we pass on
- [Building Resilience in the Face of Change](https://medium.com/@shaz.moghaddam/building-resilience-in-the-face-of-change-d2f7bc777314): continuing forward when life doesn't go to plan
- [The Art of Unlearning](https://medium.com/@shaz.moghaddam/the-art-of-unlearning-1b14d5be3985): letting go of what no longer fits
- [The Art of Becoming](https://medium.com/@shaz.moghaddam/the-art-of-becoming-440d736a68fc): growth, identity, and the person you're still becoming

---

## What I work with

| Area | Tools |
|---|---|
| **Data and ML** | `Python` `pandas` `NumPy` `Matplotlib` `Jupyter` `scikit-learn` `spaCy` `Monte Carlo simulation` `Bezel Charts` |
| **AI** | `Claude API` `Pydantic` `LLM extraction and validation` |
| **Back end** | `FastAPI` `Flask` `Plotly Dash` `Streamlit` `SQL` `PostgreSQL` `SQLite` `SQLAlchemy` `Alembic` |
| **Front end** | `JavaScript` `TypeScript` `React` `Next.js` `Node.js` `Web Components` `SVG` `Canvas` |
| **Mobile** | `Flutter` `Kotlin` `PWA` |
| **Quality and delivery** | `pytest` `Playwright` `GitHub Actions` `Docker` `Git` `ffmpeg` |
| **Hosting** | `Google Cloud Run` `Vercel` `Render` `Railway` `GitHub Pages` |

---

## Also built

A developer field kit with a live site: [dev, decoded.](https://shazmoghaddam.github.io/dev-decoded/) brings plain-English guides to tech acronyms, HTTP status codes and headers and Python errors together with cron and regex explainers and ten printable cheat sheets ([source](https://github.com/ShazMoghaddam/dev-decoded)).

I also design and sell digital products, including generative artwork like KNOK Matrix and Typography Digits, on [Gumroad](https://shazmogh.gumroad.com/), Envato and Lemon Squeezy. Everything is on [my website](https://shazmoghaddam.github.io).

---

## Get involved

Everything here is meant to be read, used and improved, so please dig into the code.

- **Found it useful?** Give the repo a star, or share it with someone it could help. It also helps other people find it.
- **Spotted something I missed?** A bug, a wrong figure or an unclear explanation: open an issue on that repo. Small things count too.
- **Know a better way?** Suggestions are welcome, whether it's a new feature or a cleaner approach. For the open-source projects, you can send a pull request too. Each repo's contributing guide explains how.
- **Want to build something together?** I'm open to collaborating. [Email me](mailto:shaz.moghaddam@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/).

For a security problem, please follow the repo's security policy instead of opening a public issue.

---

**Open to full-time, contract and freelance work, in London, remote or internationally.** If you're building something with data or LLMs, I'd like to hear about it.

---

Created by **Shaz Moghaddam** · London\
[Website](https://shazmoghaddam.github.io/) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/)
