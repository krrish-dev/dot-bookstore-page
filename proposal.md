# Dot Bookstore: Website Overhaul Proposal

Author: Kerols Badr · Group 1 · 1 January 2027

## 1. Today’s site

The shop’s manually updated book list is out of date. Readers cannot order or request alerts. The lab page has a greeting and footer but an empty `<main>`. The live audit found a missing meta description, a broken icon request and a stylesheet that delays the first paint.

## 2. Lighthouse audit

[Live homepage](https://krrish-dev.github.io/dot-bookstore-page/) · Mobile · Chrome Incognito · Lighthouse 13.9.1 · 1 January 2027

| Category | Score | Top finding | Fix or follow-up |
| --- | ---: | --- | --- |
| Performance | 99 | `style.css` blocks rendering (100 ms potential saving). The hero `<h1>` painted at 1.1 s. | Test inlining the small hero styles and deferring nonessential CSS. |
| Accessibility | 100 | Footer text in `style.css` passes contrast checks. | Keep the contrast and test form labels manually. |
| Best Practices | 96 | The browser requests `/favicon.ico` and gets HTTP 404. | Add an icon to the project and link it in `index.html` with `href="./favicon.ico"`. |
| SEO | 90 | `index.html` has no meta description in `<head>`. | Add a short summary of the shop and catalogue. |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- With covers loaded, reach 90+ in Mobile Performance and keep Largest Contentful Paint (LCP) ≤ 2.5 s.
- Raise homepage SEO from 90 to 100.
- Within five minutes of restock, send one email to each active subscriber for that edition. Send none to opted-out readers or subscribers to other editions.

## 4. Proposed site

Keep About static because shop details rarely change. Use a full-stack app for title and author searches, orders and **Notify me**. All three need current stock.

## 5. Tools

Serve HTML, CSS and JavaScript on GitHub Pages. Host a separate Node.js API over HTTPS with PostgreSQL.

## 6. Plan

1. Launch a readable mobile homepage and About page over HTTPS.
2. Import verified stock. Launch search and give each edition a stable ID.
3. Link orders and alerts to those IDs. Test restocking and unsubscribe.

## 7. How we work

Branch from an updated `main`. A teammate reviews the code and tests each pull request on mobile. The author pushes fixes to the branch. The maintainer merges after approval and passing checks.

## 8. Risks

- **Stale stock.** Recheck stock on the server before confirming orders.
- **Exposed emails.** Enforce sales-only access in the API and delete expired alerts.

## Part A answers

### 1. Static or full-stack?

A static site serves ready-made HTML and CSS, so GitHub Pages is enough for About. A full-stack app connects a front end to an API and a database. The catalogue needs that connection so a search shows the latest stock without staff editing pages. The Notify me form can appear on a static page, but `POST /api/leads` must validate the email and link it to the book ID. The server can then send a single alert when that edition returns.

### 2. Which three problems come first?

The old-site figures in the brief describe a different page from the live audit above. First, HTTP (Best Practices 75) exposes customers’ details in transit, so enforce HTTPS for pages, forms and assets. Second, pale text and unlabelled covers (Accessibility 72) exclude low-vision and screen-reader users, so darken the text and add meaningful alt text to informative covers. Third, the 2.4 MB hero photo contributes to a 7.8 s LCP on phones (Performance 38), so serve smaller responsive WebP images. I would fix the missing description (SEO 80) next to help readers recognise the shop in search results.

### 3. What ships first, and how does the team work?

First, build a secure mobile layout so every page inherits readable text and accessible navigation. Second, connect search to verified stock so each result identifies the right edition. Third, attach orders and alerts to those records so customers get the book they chose. Developers work on separate branches from an updated `main` and open small pull requests so teammates can spot overlapping changes. After the author resolves conflicts and pushes fixes, the maintainer merges the reviewed branch once tests pass.
