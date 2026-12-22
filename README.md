# Minsang Kwak

**UI & Frontend Developer · 6 years of experience** · Accessible, component-driven UI for financial services, from planning through operations.

[Portfolio](https://minsangkwak.com/) · [한국어](https://minsangkwak.com/ko/) · [Email](mailto:minsangwork0821@gmail.com)

I'm on the UX/UI team at KFTC (Korea Financial Telecommunications & Clearings Institute), running UI for the website and 22 external services while building new ones. I join at planning and design, bring ideas, and own the screens through QA and operations. I build in whatever stack the service needs: no-framework vanilla JS, jQuery, React, Next.js, and app webviews.

<br />

## Selected results

- **Accessibility built into shared components.** With components that carry the KWCAG rules, the KFTC website passed its web accessibility (WA) recertification audit two years in a row (2025, 2026). [→](https://minsangkwak.com/work/kftc-operations.html)
- **One component set carried across services.** The bank identity UI grew into 44 shared components for AccountInfo; monthly UI change requests from external services fell from 20–30 to 0–5. [→](https://minsangkwak.com/work/accountinfo.html)
- **141 PC screens on a deadline moved up a month.** Repetitive screens came from shared components, and I reviewed every one against the mockups myself while still running 22 services. [→](https://minsangkwak.com/work/accountinfo.html)
- **National tax POS, solo, in 13 days.** 21 screens on a fixed 1024×768 kiosk, built in rem with a high-contrast mode because low-vision users still zoom in. [→](https://minsangkwak.com/work/kftc-pos.html)
- **Only the carrier the user picks.** At NICE Information Service, identity verification stopped loading all seven carriers: API calls went from about 700,000 to under 100,000, LCP from about 3s to around 1s. [→](https://minsangkwak.com/work/nice-auth.html)

<br />

## Side projects

| Project | What it proves |
| :-- | :-- |
| [A11y Lens](#a11y-lens) | An accessibility review loop (find → request fix → recheck) turned into a live product |
| [Design Guide](#design-guide) | 37 component standards whose CSS kit runs three live sites |
| [Korea Jogan](#korea-jogan) | A no-framework daily newspaper with automated, fail-safe publishing |
| [moncamp](#moncamp) | A service I run alone: 524 → 1,057 weekly active users |
| [Spring MVC](#spring-mvc) | How the server reads what the frontend sends, pinned by contract tests |

<a id="a11y-lens"></a>

### [A11y Lens](https://a11y-lens.minsangkwak.com/) · Accessibility review web tool

Finds contrast and accessibility issues in delivered screens, writes the fix request, then rechecks the revision and sorts results into fixed, still open and new. Built from the loop I ran by hand on finance screens and outsourced deliverables.

- Every failure shows its selector, measured value, criterion and a suggested color. One TypeScript rule engine serves the web app and the CLI.
- Inspected documents are parsed in a sandboxed frame and their scripts never run. Public URL inspection has SSRF safeguards.
- The API is documented in OpenAPI 3.1, and a test fails when the spec and the server disagree. 275 web tests pass (Dec 9, 2026).
- Text on translucent glass can't be scored by the scan engine, so I measure it against the real pixels behind it: lowest 5.02:1 across 40 screens.

<sub>`TypeScript` `axe-core` `Cloudflare Workers` `Supabase` `OpenAPI 3.1` `Playwright`</sub><br />
[Service](https://a11y-lens.minsangkwak.com/) · [Write-up](https://minsangkwak.com/projects/a11y-lens.html) · [API docs](https://a11y-lens.minsangkwak.com/developers/) · [Source](https://github.com/MinsangKwak/a11y-lens)

<a id="design-guide"></a>

### [Design Guide](https://design-guide.minsangkwak.com/) · UI component standards used by three live sites

At work, agreeing on when to use a pattern and how to keep it accessible was harder than writing the code. So the rules became the source of the components my sites actually use: change a value once and every site follows.

- 37 components, each with when to use it, when to switch, common mistakes, a props/states/keyboard/ARIA spec and a live WAI-ARIA demo.
- Code in React, Vanilla JS, jQuery and Vue. Forced states, color-blindness simulation, 200% zoom, RTL and a screen reader preview.
- Its CSS kit (`tokens.css`, `components.css`) runs [minsangkwak.com](https://minsangkwak.com/), A11y Lens and Korea Jogan. Surfaces go through material tokens, so the same CSS renders two themes.
- Every PR runs Playwright E2E and axe-core on every page in 2 themes × 2 modes, and one violation blocks it.

<sub>`React` `Vite` `CSS Modules` `Tailwind v4` `Playwright` `axe-core` `GitHub Actions`</sub><br />
[Service](https://design-guide.minsangkwak.com/) · [Write-up](https://minsangkwak.com/projects/design-guide.html) · Source private, access on request by [email](mailto:minsangwork0821@gmail.com)

<a id="korea-jogan"></a>

### [Korea Jogan](https://korea-jogan.com/) · A data newspaper you can trace to the source

A morning paper of IT and general news cards. Answers on political and legal terms link to the articles and rulings behind them, so readers can check for themselves.

- No framework: card pages and an admin screen in HTML, CSS and Vanilla JS on the Design Guide kit, with a self-hosted serif subset of 2,350 Hangul syllables.
- Python validation, static HTML generation and GitHub Actions deploy. Publishing stops on a missing issue, a failed check or a branch conflict.
- Kakao sign-in tracking requests, one vote per person, on the Workers and D1 free tier. The server keeps only an HMAC of the account ID.
- A browser check passed locally but failed on main. Cause: measuring after ResizeObserver but before the requestAnimationFrame update. Fixed the wait condition.

<sub>`HTML` `CSS` `Vanilla JS` `Python` `SQLite` `Cloudflare Workers` `D1` `Playwright` `GitHub Actions`</sub><br />
[Service](https://korea-jogan.com/) · [Write-up](https://minsangkwak.com/projects/korea-jogan.html) · [Source](https://github.com/MinsangKwak/korea-jogan)

<a id="moncamp"></a>

### [moncamp](https://moncamp.kr/) · A live service I run from planning to operations

Pokémon GO lookups connected to candidate comparison and battle prep: what to catch, whom to power up, which team to bring. I handle planning, design, frontend, API, deployment and operations.

<img src="assets/moncamp-versions.svg" width="100%" alt="moncamp version history: 9/3 v2 repo restart, 9/11 v3 design system, 9/14 service name and domain, 9/17 v4 React and TypeScript, 9/23 v5 Next.js, server, and DB, 10/15 move to Cloudflare Pages, 10/17 v6 redesign, 11/1 v7 new design launch, 11/25 API moved to Cloudflare Worker, 11/26 Kakao login. 88 days, 1,236 commits, 336 PRs">

<img src="assets/moncamp-growth.svg" width="100%" alt="moncamp cumulative page views 15,275 (9/24 to 11/29, Korea traffic, self-collected). Daily peak 625 (11/18), daily average 228">

- Weekly active users grew from 524 (10/26–11/01) to 1,057 (11/16–11/22, GA4).
- Profiling picked the targets: raid data from about 160KB to 28KB, three home images from about 444KB to 90KB.
- Shared rules for labels, search keys and modal focus return; light and dark tokens keep long names and tables readable on small screens.

<sub>`React` `Next.js` `TypeScript` `TanStack Query` `Zustand` `Fastify` `PostgreSQL`</sub><br />
[Service](https://moncamp.kr/) · [Write-up](https://minsangkwak.com/projects/moncamp.html) · Source private, access on request by [email](mailto:minsangwork0821@gmail.com)

<a id="spring-mvc"></a>

### [Spring MVC](https://github.com/MinsangKwak/spring-mvc) · Comparing request, validation and response

Send the same value as path, query, form or JSON and compare how the server's normal and error responses differ.

- 6 binding types and 4 HTTP methods from an accessible page; on a validation error, focus moves to the first error and the status is announced.
- A contract test pins how the same invalid input behaves under `@RequestParam` and `@ModelAttribute`.
- Final CI: 53 Java tests, Playwright browser flows and a 512 MB Docker run check.

<sub>`Java 17` `Spring Boot` `Thymeleaf` `JUnit` `MockMvc` `Playwright`</sub><br />
[Web lab](https://spring-mvc-k14y.onrender.com/) · [API docs](https://spring-mvc-k14y.onrender.com/java-swagger) · [Source](https://github.com/MinsangKwak/spring-mvc)
