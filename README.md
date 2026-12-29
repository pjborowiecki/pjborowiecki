# Hi 👋, I'm Piotr.
**Full-Stack Software Engineer · Payments & ISO 20022**

I build software across enterprise systems and independent product development. At **IBM**, I work in the **Financial Transaction Manager (FTM)** team. FTM is a payment-processing platform that financial institutions use to orchestrate and monitor their payments. My main area is payment message entry and repair, across both the user interface and the backend-for-frontend services.

Alongside IBM, I build [my own projects](#own-projects) in public. Before IBM, I freelanced full-time, designing and delivering complete products for clients and owning everything from architecture and data modelling to backend, interface, deployment and support.

In all of these settings, most of my work has been about handling complexity: large forms with strict validation, data-heavy tables and filtering, booking and checkout flows, and payment data that has to be exactly right. I care about accessibility, performance and code that's still maintainable years later. The projects I enjoy most have a complex domain behind them: financial data, detailed standards, real-time updates, and workflows where small mistakes are expensive.

<br>

### Technical Ecosystem

| | Core | Regular | Familiar |
|---|---|---|---|
| **Languages** | `TypeScript` `JavaScript` | `Go` `Python` `Java` | `Kotlin` `C++` |
| **Frontend** | `React` `TanStack Start` `TanStack Router` `TanStack Query` `TanStack Table` `TanStack Form` `Next.js` `React Router (Remix)` `Carbon Design System` `Tailwind CSS` | `Angular` `Analog` `Spartan` | `Vue` `Nuxt` |
| **Backend** | `Node.js` `Bun` `Express` `REST` `tRPC` `oRPC` `Better Auth` `PostgreSQL` `SQLite` `Drizzle ORM` `Cloudflare D1` | `NestJS` `GraphQL` `gRPC` `Microservices` | `Spring Boot` `Kafka` `Redis` `MongoDB` |
| **Infra & Testing** | `Cloudflare Workers` `Git` `GitHub Actions` `Vitest` `React Testing Library` `Playwright` |  `Docker`  | `AWS` `Kubernetes` |

**Domain & practices:** ISO 20022 (pain, pacs) · payment message entry and repair · XML ⇄ JSON mapping · accessibility (WCAG) · i18n and time zones · WebSockets · auth and billing integrations · AI-assisted and agentic development · machine learning with PyTorch (deep learning, reinforcement learning, time-series forecasting)

<br>

### Open Source

I fix bugs upstream in the libraries I build with.

**Merged**

* **[Video.js](https://github.com/videojs/video.js)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/videojs/video.js?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#9765](https://github.com/videojs/video.js/pull/9765): thumbnails stopped loading with HLS media adapters, because the track lookup rejected any media that wasn't an HTML element. Shipped in `@videojs/utils` 10.5.0.
* **[Fumadocs](https://github.com/fuma-nama/fumadocs)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/fuma-nama/fumadocs?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#3826](https://github.com/fuma-nama/fumadocs/pull/3826): the MDX client loader typed every page's `frontmatter` and `default` exports as `unknown`, a type regression for all of its users. Shipped in `fumadocs-mdx` 15.6.1.
  * [#3856](https://github.com/fuma-nama/fumadocs/pull/3856): with TanStack Router, `usePathname()` gave components that mount during a navigation the next page's path, causing React hydration mismatches. Shipped in `fumadocs-core` 16.19.3.
  * [#3857](https://github.com/fuma-nama/fumadocs/pull/3857): every code block rendered an unnamed region landmark, so any page with two or more failed axe-core's `landmark-unique` accessibility rule. Shipped in `fumadocs-ui` 16.19.3.
  * [#3996](https://github.com/fuma-nama/fumadocs/pull/3996): on a phone, a docs page whose content was still loading lost its server-rendered HTML right after hydration and showed the loading fallback, because `useMediaQuery()` switched the sidebar to drawer mode in a synchronous render. Merged with a follow-up commit from the maintainer. Shipped in `fumadocs-core` 16.20.0.
  * [#4092](https://github.com/fuma-nama/fumadocs/pull/4092): in `@fumadocs/base-ui`, the inline table of contents' chevron never turned when the list opened. Shipped in `@fumadocs/base-ui` 16.20.5.
  * [#4104](https://github.com/fuma-nama/fumadocs/pull/4104): since `fumadocs-mdx` 16, the Vite plugin failed to compile an MDX page that another Vite plugin serves as a virtual module, because it read the modification time of a path that only exists in memory. Shipped in `fumadocs-mdx` 16.1.3.
* **[Takumi](https://github.com/kane50613/takumi)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/kane50613/takumi?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#2560](https://github.com/kane50613/takumi/pull/2560): in the Rust rendering core, a font registered as `Geist` was hidden by the built-in, Latin-only Geist, so Cyrillic and Latin Extended text rendered as missing-glyph boxes, including through `googleFonts(["Geist"])`. Merged with follow-up commits from the maintainer. Shipped in Takumi 2.21.0.
* **[Cloudflare Workers SDK](https://github.com/cloudflare/workers-sdk)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/workers-sdk?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#17779](https://github.com/cloudflare/workers-sdk/pull/17779): with `@cloudflare/vite-plugin` 2, `vite dev` could not load a Worker that imports a module `cloudflare.config.ts` also imports, because the plugin's file-access deny list covered that module, so a value both need, such as the Worker's name, had to be copied into the config. Ships in the next `@cloudflare/vite-plugin` release.
* **[ZBSearch](https://github.com/micheleriva/zbsearch)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/micheleriva/zbsearch?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#97](https://github.com/micheleriva/zbsearch/pull/97): once an index was frozen, a search for a word that is also a property of every JavaScript object, such as `constructor`, returned an extra hit with no document, so code that reads each hit's document threw. Shipped in `zbsearch` 4.0.6.

**Fixed by the maintainer after my report and patch**

* **[Motion](https://github.com/motiondivision/motion)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/motiondivision/motion?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#4089](https://github.com/motiondivision/motion/issues/4089): `LazyMotion` turned a failed async `features` import into an unhandled promise rejection. The repository only accepts pull requests from collaborators, so I posted a fix with a test on a branch, and the maintainer landed the same approach in [#4093](https://github.com/motiondivision/motion/pull/4093). Shipped in `motion` 15.0.0.
* **[Better Auth](https://github.com/better-auth/better-auth)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/better-auth/better-auth?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#12873](https://github.com/better-auth/better-auth/pull/12873): with the `haveIBeenPwned()` plugin enabled, `password.hash` threw "No auth context found" when called outside a request, such as in a seed or migration script. The maintainer landed the same change in [#13136](https://github.com/better-auth/better-auth/pull/13136), with me as co-author. Shipped in `better-auth` 1.7.31.
* **[TanStack Router](https://github.com/TanStack/router)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/TanStack/router?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#8933](https://github.com/TanStack/router/issues/8933) (issue with a reproduction, and a tested fix in [#8934](https://github.com/TanStack/router/pull/8934)): with SSR scroll restoration, the first render after hydration scrolled the window back to the top, undoing any scrolling a visitor did while the page hydrated. A maintainer fixed it as part of a rewrite of the scroll code in [#9416](https://github.com/TanStack/router/pull/9416), which closed my report. Ships in the next `@tanstack/router-core` release.

**Traced to Node.js**

* **[undici](https://github.com/nodejs/undici)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/nodejs/undici?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#6463](https://github.com/nodejs/undici/issues/6463) (issue with a reproduction, and a tested fix in [#6464](https://github.com/nodejs/undici/pull/6464)): cancelling a `Response` body that nobody had read left its Node.js stream open, and Node.js 26 ends the process when it collects the open file. The cause is a regression in Node.js 14.10, not in undici, so both are closed there and the fix belongs in Node.js.

**In review**

* **[Better Auth](https://github.com/better-auth/better-auth)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/better-auth/better-auth?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#13648](https://github.com/better-auth/better-auth/pull/13648): the cookie plugin for TanStack Start kept the bundler from merging small files, so an app on Cloudflare Workers was built into more files than needed.
* **[Video.js](https://github.com/videojs/video.js)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/videojs/video.js?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#10067](https://github.com/videojs/video.js/issues/10067) (issue with a [tested fix on a branch](https://github.com/videojs/video.js/compare/main...pjborowiecki:video.js:fix/detached-media-text-tracks), since pull requests are limited to the team, which has opened [#10075](https://github.com/videojs/video.js/pull/10075) based on it): replacing the video while its chapters or subtitles changed in the same React update crashed the player.
* **[Sonner](https://github.com/emilkowalski/sonner)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/emilkowalski/sonner?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#827](https://github.com/emilkowalski/sonner/pull/827): an entry without the injected stylesheet. The injection makes the browser recalculate the style of the whole page just before hydration, and a strict Content Security Policy blocks it, which leaves toasts unstyled.
* **[SonarJS](https://github.com/SonarSource/SonarJS)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/SonarSource/SonarJS?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#8671](https://github.com/SonarSource/SonarJS/pull/8671): the rule against hardcoded IP addresses reported documentation IPv6 addresses written in full (`2001:0db8:`) or in upper case, although it accepts the short form.
* **[Base UI](https://github.com/mui/base-ui)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/mui/base-ui?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#6709](https://github.com/mui/base-ui/issues/6709) (issue with a reproduction and measurements): hydrating a Scroll Area made the browser restyle the whole page, because it registers its CSS properties from JavaScript.
* **[React Spectrum](https://github.com/adobe/react-spectrum)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/adobe/react-spectrum?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#11094](https://github.com/adobe/react-spectrum/issues/11094) (issue with a proposed fix, under discussion with the maintainers): loading `react-aria` made the browser recalculate styles and layout synchronously, because its keyboard module measured the visual viewport while it was imported, lengthening the task that hydrates a server-rendered page.
  * [#11200](https://github.com/adobe/react-spectrum/issues/11200) (issue with a proposed fix): loading `react-aria` also read the browser's locale, which creates the first `Intl` objects of the page, even in apps that provide their own locale.
* **[TanStack Router](https://github.com/TanStack/router)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/TanStack/router?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#9083](https://github.com/TanStack/router/pull/9083): in WebKit browsers such as Safari, leaving a page while it was still hydrating could mark the next page's hydration data as used or delete it, so the next page could fail to hydrate. The root cause is in WebKit, which I reported as [bug 335145](https://bugs.webkit.org/show_bug.cgi?id=335145).
  * [#9315](https://github.com/TanStack/router/pull/9315): a URL with a literal `$name` in it, such as `/docs/$slug`, was redirected to `/docs/undefined`, on the server and in the browser, because the router read the requested path as a route template.
  * [#9316](https://github.com/TanStack/router/pull/9316): `useBlocker` did not protect unsaved changes in the first moments after its component appeared through a Suspense reveal or a transition, so closing the tab or navigating away went through.
  * [#9355](https://github.com/TanStack/router/pull/9355): a page's loading skeleton (`pendingComponent`) that is split into its own chunk was shown before that chunk had loaded, so the parent layout's skeleton replaced the header and sidebar already on screen.
  * [#9382](https://github.com/TanStack/router/issues/9382) (issue with the change on a branch): the TanStack Start guides and agent skills said that a module cannot read `process.env` on Cloudflare Workers, which has not been true since compatibility date 2025-04-01.
* **[WebKit](https://github.com/WebKit/WebKit)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/WebKit/WebKit?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [Bug 335145](https://bugs.webkit.org/show_bug.cgi?id=335145) (bug report with a reduced test case, since confirmed by other developers, one of whom found the same fault with CSS transitions): `fetch()` callbacks of a page that has been replaced can still run, with `window` already pointing at the next page, so the old page's code reads and changes the new page's globals.
  * [Bug 336786](https://bugs.webkit.org/show_bug.cgi?id=336786) (bug report with a reduced test case): when scroll anchoring adjusts the position during a smooth `window.scrollTo()`, WebKit fires `scrollend` before the scroll has finished, then a second one at the target; Chromium fires one. On a long page the same adjustment sometimes stopped a smooth scroll to the top halfway.
* **[Cloudflare Workers SDK](https://github.com/cloudflare/workers-sdk)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/workers-sdk?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#16230](https://github.com/cloudflare/workers-sdk/issues/16230#issuecomment-8101234204) (a tested fix on a branch, since pull requests are limited to registered collaborators; another developer has confirmed that it also fixes Cloudflare's Vitest plugin): on a busy machine, a local D1 `batch()` could fail with `AssertionError: false == true`, because Miniflare freed its statements while the call was still on its way.
  * [#17863](https://github.com/cloudflare/workers-sdk/issues/17863) (issue with a reproduction): local development keeps a trace of every request, so the store on disk grows without a limit.
* **[Cloudflare Skills](https://github.com/cloudflare/skills)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/skills?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#331](https://github.com/cloudflare/skills/issues/331) (issue with a proposed fix): the review skill for Workers asked for the `nodejs_compat` flag, which is on by default since compatibility date 2026-08-04.
* **[React Doctor](https://github.com/millionco/react-doctor)** <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/millionco/react-doctor?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">
  * [#2885](https://github.com/millionco/react-doctor/issues/2885) (issue with a reproduction): a rule about browser globals reported code that TanStack Router's `useHydrated` already protects.

<br>

### Experience

**IBM – Software Engineer, Financial Transaction Manager** · *Jul 2024 – present*

* **Message entry and repair:** I build the flows for creating, viewing and repairing pain.001, pacs.008, pacs.009 and other ISO 20022 messages, on both the UI and the backend-for-frontend, working closely with other engineers. Recently I've focused mostly on repair, where operators fix payments that couldn't be processed automatically.
* **Core data table:** I was entrusted with, and responsible for, replacing the deprecated Carbon for IBM Products Datagrid, one of the most important components in the product. I built the new table from scratch on TanStack Table with Carbon Design System components, following Carbon's recommended migration path, and other engineers have extended it since.
* **Time zones and formatting:** responsible for time-zone handling and locale-aware formatting of dates, numbers and currency amounts across the application. These were handled inconsistently from screen to screen, so I built one shared approach and moved a large part of the application onto it.
* **Backend-for-frontend:** parsing and generating ISO 20022 XML, transforming and validating JSON payloads, and mapping deeply nested message structures in both directions.
* **AI-assisted development:** daily use of AI coding tools and agents within enterprise standards for code review, security and quality.
* **Enterprise-scale quality:** large multi-section forms with standard-driven validation, plus accessibility, performance and maintainability in a large, long-lived codebase.

**Freelance – Software Engineer** · *Mar 2022 – Jun 2024*

* Sole engineer for small businesses, from the first conversation to deployment and support.
* **Veterinary clinic:** a website with online booking, where the clinic confirms or rejects each request and the customer gets an email. I later rebuilt it in Next.js and PostgreSQL as [open source](https://github.com/pjborowiecki/ARKA-Veterinary-Clinic-Page-and-Appointment-Booking-System) <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/pjborowiecki/ARKA-Veterinary-Clinic-Page-and-Appointment-Booking-System?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">.
* **Jewellery brand:** a bilingual online shop with its own back office, since rebuilt on TanStack Start and Cloudflare, with [public source code](https://github.com/pjborowiecki/martebizuteria.pl) <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/pjborowiecki/martebizuteria.pl?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a">.

<br>

### Education

**BSc (Hons) Computer Science, Durham University (UK)** · *2019 – 2023* <br />
Dissertation: *Probabilistic Time Series Forecasting with Diffusion*. <br />
Modules included Reinforcement Learning (98%, the top result in my year) and Deep Learning.

<br>

### Own Projects

**[SaaSy Land](https://github.com/saasyland/saasyland.com)** · *Oct 2023 – present* · <img align="absmiddle" alt="GitHub stars" src="https://img.shields.io/github/stars/saasyland/saasyland.com?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> <img align="absmiddle" alt="GitHub forks" src="https://img.shields.io/github/forks/saasyland/saasyland.com?style=flat&label=forks&labelColor=57606a&color=57606a">

* An open-source foundation for production-ready SaaS apps, with accounts, payments, an admin console and documentation in nine languages. Built on TanStack Start and Cloudflare Workers.

**[reactprojects.com](https://reactprojects.com)** and **[angularprojects.com](https://angularprojects.com)** · *in progress*

* Project-based courses on building complete full-stack apps.

<br>

### Interests
* **Modern web development** <br />
I built my first websites at 16, for the bands I played drums in, and local businesses were soon asking me to build theirs. I still spend a lot of my own time on modern full-stack web development: building projects, trying new tools and following where the ecosystem is heading.
* **Markets** <br />
Outside of work, I trade and invest actively, and markets have been a big interest of mine for years, including the quantitative side.
* **AI-assisted engineering** <br />
I work with AI coding agents every day, and in my experience the results depend less on the model than on what surrounds it: a well-built harness, clear guardrails, solid tests, and an engineer's judgement about what to accept and what to throw away.

<br>

### Let's Connect
**[LinkedIn](https://www.linkedin.com/in/pjborowiecki/)** | **[Email](mailto:hello@pjborowiecki.com)**
