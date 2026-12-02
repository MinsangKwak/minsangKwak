# Minsang Kwak

**Side projects by Minsang Kwak.**

I take the accessibility reviews and UI work I have done in finance and turn them into tools and services, connected all the way through server, data, and operations.
Detailed write-ups are in my [Notion portfolio](https://kwakminsang.notion.site/overview). A full career description is available on request by [email](mailto:minsangwork0821@gmail.com).

<br />

## Side Projects

| Project | Focus | Key work |
| :-- | :-- | :-- |
| [A11y Lens](#a11y-lens) | Cutting the find → request fix → recheck loop in accessibility reviews | Contrast and rule checks with before/after comparison, no script execution on inspected pages, server tested against its OpenAPI spec |
| [Design Guide](#design-guide) | Comparing one UI across several implementations | Switch between 4 code versions, themes, command palette, URL state, accessibility, CI deploy |
| [Korea Jogan](#korea-jogan) | A reading flow that shows sources, with automated publishing | PC and mobile layouts, data validation, publish and rollback, root-cause fix of a failing check |
| [Spring MVC](#spring-mvc) | Comparing requests and responses through an accessible UI | Semantic HTML, responsive Grid, labels, error focus, status announcements, contract tests |
| [moncamp](#moncamp) | Performance and navigation of a live service | Accessible shared UI, lighter data and images, usage metrics, regression checks, deploy verification |

<a id="a11y-lens"></a>

### [A11y Lens](https://a11y-lens.minsangkwak.com/) · A web checker that shortens the accessibility review loop

> **Why I built it** · Every time I reviewed finance screens or outsourced deliverables, I located issues, wrote fix requests, and rechecked them by hand. I wanted to turn that loop into one flow and bring my work experience into a product.

It finds contrast and accessibility issues in delivered pages, generates a fix request, then rechecks the revised page to confirm the same spots were fixed.

- For each failure it shows the selector, measured value, required value, and a suggested color. Rechecks are grouped into fixed, still failing, and new. The rule engine is written in TypeScript and shared by the web app and the CLI.
- Inspected documents are parsed in a sandboxed frame and their scripts never run. The server API is documented in OpenAPI 3.1, and tests fail when the spec and the server disagree.
- As of 2026.11.30, 188 web tests pass. Public launch is planned for the second week of December.

`TypeScript` `axe-core` `Cloudflare Workers` `Supabase` `OpenAPI 3.1` `Playwright`

[Service](https://a11y-lens.minsangkwak.com/) · [How it's built](https://a11y-lens.minsangkwak.com/about/) · [API docs](https://a11y-lens.minsangkwak.com/developers/) · Source coming soon

<a id="design-guide"></a>

### [Design Guide](https://design-guide.minsangkwak.com/) · A UI guide that shows each component in four implementations

> **Why I built it** · While building finance screens, I rebuilt the same UI in jQuery, Vanilla JS, and React many times. I gathered the implementations I used as references at work in one place and published them so the UI and code can be compared side by side.

A design guide of 14 common UI components, each shown with its rendered UI and four code versions.

- Switch between React, Vanilla JS, jQuery, and Vue code for each component, and copy it directly.
- Light and dark themes, a ⌘K command palette, and search and filters kept in the URL.
- Skip link, focus management, and reduced motion support. GitHub Actions runs lint and build checks, then deploys.

`React` `Vite` `CSS Modules` `Vanilla JS` `jQuery` `Vue` `GitHub Actions`

[Service](https://design-guide.minsangkwak.com/) · [Source](https://github.com/MinsangKwak/design-guide)

<a id="korea-jogan"></a>

### [Korea Jogan](https://github.com/MinsangKwak/korea-jogan) · A data newspaper that shows its sources, with automated publishing

> **Why I built it** · Political news uses terms like "remanded for retrial" that are hard to apply to a real case even when you know the definition. I wanted a newspaper that answers such questions in one sentence and lets readers follow the answer back to the original articles and court rulings.

A newspaper that explains political and legal terms as questions and answers, linking to the original articles and rulings.

- Built without a framework in HTML, CSS, and Vanilla JavaScript: a 1,600px PC front page and a condensed mobile layout. Supports keyboard control, focus return, and pausing auto-rotation.
- Connects Python validation, static HTML generation, and GitHub Actions deployment. Publishing stops when today's issue is missing, a check fails, or a branch conflicts.
- A browser check that passed locally failed on main. I traced it to measuring after ResizeObserver but before the requestAnimationFrame update, and fixed the wait condition.

`HTML` `CSS` `Vanilla JS` `Python` `SQLite` `Playwright` `GitHub Actions`

[Service](https://korea-jogan.com/) · [Source](https://github.com/MinsangKwak/korea-jogan)

<a id="spring-mvc"></a>

### [Spring MVC](https://github.com/MinsangKwak/spring-mvc) · A web lab comparing request, validation, and response

> **Why I built it** · When connecting APIs on the frontend, I wanted to see how the server reads what I send and what errors come back. I focused on one question: why does the same invalid input get a different response depending on the request format?

Send the same value as a path, query, form, or JSON, and compare the normal and error responses.

- Uses a skip link, headings, a main landmark, and native inputs. On a server validation error, focus moves to the first error and the status is announced.
- Covers 6 request binding types, 4 HTTP methods, and a shared error response. Contract tests pin down how the same invalid input is handled differently by `@RequestParam` and `@ModelAttribute`.
- The final CI run passed 53 Java tests, Playwright browser flows, and a 512 MB Docker run check.

`Java 17` `Spring Boot` `Thymeleaf` `JUnit` `MockMvc` `Playwright`

[Web lab](https://spring-mvc-k14y.onrender.com/) · [API docs](https://spring-mvc-k14y.onrender.com/java-swagger) · [Source](https://github.com/MinsangKwak/spring-mvc)

<a id="moncamp"></a>

### [moncamp](https://moncamp.kr/) · A live service I run from planning to operations

> **Why I built it** · I kept hearing about Pokémon GO around me and got curious about building something for it. I wanted to go beyond rankings and answer "What should I catch, who should I power up, and which team should I prepare right now?"

A service I run that connects Pokémon GO lookups to comparing candidates and preparing for battles. I handle planning, design, and markup through frontend, API, deployment, and operations.

<img src="assets/moncamp-versions.svg" width="100%" alt="moncamp version history: 9/3 v2 repo restart, 9/11 v3 design system, 9/14 service name and domain, 9/17 v4 React and TypeScript, 9/23 v5 Next.js, server, and DB, 10/15 move to Cloudflare Pages, 10/17 v6 redesign, 11/1 v7 new design launch, 11/25 API moved to Cloudflare Worker, 11/26 Kakao login. 88 days, 1,236 commits, 336 PRs">

<img src="assets/moncamp-growth.svg" width="100%" alt="moncamp cumulative page views 15,275 (9/24 to 11/29, Korea traffic, self-collected). Daily peak 625 (11/18), daily average 228">

- Shared rules for semantic HTML, input labels, arrow keys and Enter in search, and Escape and focus return in modals. Light and dark tokens and responsive layouts handle long names, small screens, and table readability.
- Used performance diagnostics to pick targets: raid boss data cut from about 160KB to 28KB, and three home images from about 444KB to 90KB.
- Weekly active users grew from 524 (10/26 to 11/01) to 1,057 (11/16 to 11/22, GA4).

`React` `Next.js` `TypeScript` `TanStack Query` `Zustand` `Fastify` `PostgreSQL`

[Service](https://moncamp.kr/) · Source is private, request access by [email](mailto:minsangwork0821@gmail.com)
