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

| Project | What was broken | Pull request | Released in |
| :-- | :-- | :-- | :-- |
| **[Video.js](https://github.com/videojs/video.js)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/videojs/video.js?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | Thumbnails did not load with HLS media adapters | [#9765](https://github.com/videojs/video.js/pull/9765) | `@videojs/utils` 10.5.0 |
| **[Fumadocs](https://github.com/fuma-nama/fumadocs)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/fuma-nama/fumadocs?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The MDX client loader typed the exports of every page as `unknown` | [#3826](https://github.com/fuma-nama/fumadocs/pull/3826) | `fumadocs-mdx` 15.6.1 |
|  | With TanStack Router, `usePathname()` already returned the next page during a navigation, which caused hydration mismatches | [#3856](https://github.com/fuma-nama/fumadocs/pull/3856) | `fumadocs-core` 16.19.3 |
|  | Pages with two or more code blocks failed an axe-core accessibility rule | [#3857](https://github.com/fuma-nama/fumadocs/pull/3857) | `fumadocs-ui` 16.19.3 |
|  | On phones, a docs page that was still loading lost its server-rendered content after hydration | [#3996](https://github.com/fuma-nama/fumadocs/pull/3996) | `fumadocs-core` 16.20.0 |
|  | The arrow of the inline table of contents never turned when the list opened | [#4092](https://github.com/fuma-nama/fumadocs/pull/4092) | `@fumadocs/base-ui` 16.20.5 |
|  | The Vite plugin could not compile an MDX page that another plugin serves from memory | [#4104](https://github.com/fuma-nama/fumadocs/pull/4104) | `fumadocs-mdx` 16.1.3 |
| **[Takumi](https://github.com/kane50613/takumi)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/kane50613/takumi?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | A font registered as `Geist` was hidden by the built-in one, so Cyrillic and extended Latin letters became empty boxes (Rust) | [#2560](https://github.com/kane50613/takumi/pull/2560) | Takumi 2.21.0 |
| **[Cloudflare Workers SDK](https://github.com/cloudflare/workers-sdk)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/workers-sdk?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | `vite dev` could not load a Worker that shares a module with `cloudflare.config.ts` | [#17779](https://github.com/cloudflare/workers-sdk/pull/17779) | Next release |
| **[ZBSearch](https://github.com/micheleriva/zbsearch)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/micheleriva/zbsearch?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | In a frozen index, a search for a word such as `constructor` returned a hit without a document | [#97](https://github.com/micheleriva/zbsearch/pull/97) | `zbsearch` 4.0.6 |

**Fixed by the maintainer after my report and patch**

| Project | What was broken | My report and patch | Their fix | Released in |
| :-- | :-- | :-- | :-- | :-- |
| **[Motion](https://github.com/motiondivision/motion)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/motiondivision/motion?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | `LazyMotion` turned a failed import into an unhandled promise rejection | [#4089](https://github.com/motiondivision/motion/issues/4089) | [#4093](https://github.com/motiondivision/motion/pull/4093) | `motion` 15.0.0 |
| **[Better Auth](https://github.com/better-auth/better-auth)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/better-auth/better-auth?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | With the `haveIBeenPwned()` plugin, `password.hash` failed in scripts, outside a request | [#12873](https://github.com/better-auth/better-auth/pull/12873) | [#13136](https://github.com/better-auth/better-auth/pull/13136), with me as co-author | `better-auth` 1.7.31 |
| **[TanStack Router](https://github.com/TanStack/router)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/TanStack/router?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The first render after hydration scrolled the page back to the top | [#8933](https://github.com/TanStack/router/issues/8933), [#8934](https://github.com/TanStack/router/pull/8934) | [#9416](https://github.com/TanStack/router/pull/9416) | Next release |

**In review**

| Project | What is broken | Link | Status |
| :-- | :-- | :-- | :-- |
| **[Video.js](https://github.com/videojs/video.js)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/videojs/video.js?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | Replacing the video while its chapters or subtitles change crashes the player | [#10067](https://github.com/videojs/video.js/issues/10067) | The team's [#10075](https://github.com/videojs/video.js/pull/10075), based on my branch and with me as co-author, is approved |
| **[TanStack Router](https://github.com/TanStack/router)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/TanStack/router?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | In Safari, leaving a page while it hydrates can break the hydration of the next one | [#9083](https://github.com/TanStack/router/pull/9083) | Pull request |
|  | A URL with a literal `$name` is redirected to `/undefined` | [#9315](https://github.com/TanStack/router/pull/9315) | Pull request |
|  | `useBlocker` does not protect unsaved changes in the first moments | [#9316](https://github.com/TanStack/router/pull/9316) | Pull request |
|  | A page's loading skeleton replaces the header and the sidebar | [#9355](https://github.com/TanStack/router/pull/9355) | Pull request |
|  | The docs give an outdated reason for not reading `process.env` in a module on Cloudflare Workers | [#9382](https://github.com/TanStack/router/issues/9382) | Issue, with the change on a branch |
| **[WebKit](https://github.com/WebKit/WebKit)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/WebKit/WebKit?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | `fetch()` callbacks of a page that has been replaced still run, inside the next page | [Bug 335145](https://bugs.webkit.org/show_bug.cgi?id=335145) | Bug report, confirmed by other developers |
|  | `scrollend` fires before a smooth scroll has finished | [Bug 336786](https://bugs.webkit.org/show_bug.cgi?id=336786) | Bug report |
| **[Cloudflare Workers SDK](https://github.com/cloudflare/workers-sdk)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/workers-sdk?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | A local D1 `batch()` can fail at random on a busy machine | [#16230](https://github.com/cloudflare/workers-sdk/issues/16230#issuecomment-8101234204) | Tested fix on a branch |
|  | Local development keeps every trace, so its store grows without a limit | [#17863](https://github.com/cloudflare/workers-sdk/issues/17863) | Issue |
| **[Better Auth](https://github.com/better-auth/better-auth)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/better-auth/better-auth?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The cookie plugin for TanStack Start splits an app on Cloudflare into more files than needed | [#13648](https://github.com/better-auth/better-auth/pull/13648) | Pull request |
| **[Sonner](https://github.com/emilkowalski/sonner)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/emilkowalski/sonner?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The injected stylesheet restyles the page before hydration, and a strict Content Security Policy blocks it | [#827](https://github.com/emilkowalski/sonner/pull/827) | Pull request |
| **[SonarJS](https://github.com/SonarSource/SonarJS)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/SonarSource/SonarJS?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The rule on hardcoded IP addresses reports documentation addresses | [#8671](https://github.com/SonarSource/SonarJS/pull/8671) | Pull request |
| **[React Spectrum](https://github.com/adobe/react-spectrum)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/adobe/react-spectrum?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | Loading `react-aria` forces the browser to recalculate styles and layout | [#11094](https://github.com/adobe/react-spectrum/issues/11094) | Issue with a proposed fix, in discussion |
|  | Loading `react-aria` reads the browser's locale, even when the app provides one | [#11200](https://github.com/adobe/react-spectrum/issues/11200) | Issue with a proposed fix |
| **[Base UI](https://github.com/mui/base-ui)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/mui/base-ui?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | Hydrating a Scroll Area restyles the whole page | [#6709](https://github.com/mui/base-ui/issues/6709) | Issue with measurements |
| **[Cloudflare Skills](https://github.com/cloudflare/skills)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/cloudflare/skills?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | The review skill for Workers asks for a flag that is on by default | [#331](https://github.com/cloudflare/skills/issues/331) | Issue with a proposed fix |
| **[React Doctor](https://github.com/millionco/react-doctor)**<br><br><img alt="GitHub stars" src="https://img.shields.io/github/stars/millionco/react-doctor?style=flat&label=%E2%98%85&labelColor=57606a&color=57606a"> | A rule reports code that `useHydrated` already protects | [#2885](https://github.com/millionco/react-doctor/issues/2885) | Issue |
|  | A rule takes a `POST` server function for a `GET` when its method is a constant | [#2889](https://github.com/millionco/react-doctor/issues/2889) | Issue |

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
