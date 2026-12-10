<img src="abdalrahman.png" width="132" align="right" alt="Abdalrahman Bani Younes speaking at an IEEE Computer Society JUST event" />

# Abdalrahman Bani Younes

Full-Stack Software Engineer. Computer science student at Jordan University of Science and Technology, shipping production software alongside the degree.

Based in Irbid, Jordan, and open to remote work. Arabic is my native language.

[abdbyounes06@gmail.com](mailto:abdbyounes06@gmail.com) · <a href="https://www.linkedin.com/in/abdalrahmanyounes" target="_blank" rel="noopener noreferrer">LinkedIn</a> · <a href="https://github.com/a2mby" target="_blank" rel="noopener noreferrer">GitHub</a>

<br clear="right" />

[Selected work](#selected-work) · [Aman-n](#aman-n) · [Apixa](#apixa) · [ASquare](#asquare) · [Zaynoon](#zaynoon) · [More work](#more-work) · [Study and teaching](#study-and-teaching)

## Selected work

| | Project | What it is |
| --- | --- | --- |
| Aug 2026 – now | **[Aman-n](#aman-n)** | Five-screen public-health dashboard. One timeline drives the charts and the ArcGIS maps. |
| Oct – Dec 2026 | **[Apixa](#apixa)** | Open-source TypeScript SDK. One resource definition produces the typed client, the mock, and the cache. |
| Aug – Oct 2026 | **[ASquare](#asquare)** | Internal operations system, and the public company site. |
| Oct – Nov 2025 | **[Zaynoon](#zaynoon)** | Grocery marketplace. I built the admin catalog, product images, and cart. |

## Aman-n

Web UI Developer, part-time, August 2026 – present. I designed the UI in Figma.

A public-health dashboard for one decision: what is happening now, what happens if nothing is done, and what an intervention would cost. The operator switches disease (COVID-19, Mpox, or Other) and zooms the map from Global to Regional to Tactical. The five screens follow the original ArcGIS workbook, under product names.

Charts and maps share one day. Click a day on a trend chart and the map moves to that day, so a chart and its map stay on the same date. Map zoom keeps working when the timeline panel is collapsed, and clicks pass through a collapsed overview to the map.

Built with Motaz Younes and Almutaz Younes. 163 of the repository's 369 commits, and 78 merged pull requests, from October to November 2026.

TypeScript, Next.js 16, React, ArcGIS, Framer Motion, AWS Lambda. There is no application server in the repository. Live Puls reads ArcGIS from the browser. Decision Lab and Impact Lens post to Lambda URLs. The forecast model is trained elsewhere. This is the dashboard that presents it. A later commit adds Apixa as a dependency.

<details>
<summary>The five screens</summary>

1. **Live Puls.** What is happening now. Patients, beds, ICU, vaccines, mobility, and staff from ArcGIS portal layers. Hotspot arcs, with the daily active hotspot as the headline number.
2. **Risk Horizon.** What happens if nothing is done. 7-day and 14-day forecast cards, a projection chart, and ZIP outlines on the map.
3. **Decision Lab.** What if we intervene. A strategy form posts to analysis Lambdas. Benefit and cost gauges first, totals under them, and the balance drawn as budget variance.
4. **Impact Lens.** Who the intervention affects. Susceptible, exposed, recovered, and deceased, from a map Lambda.
5. **Command Lab.** How the forecast compares. A predicted curve next to actuals. Clicking the chart sets the day on the map.

</details>

<details>
<summary>What I built</summary>

- Decision Compare as a versus layout, and Command Lab in a glass shell
- Colored KPI numbers and risk labels, a moving balance meter, and an info control on every KPI card
- The disease filter wired into Decision Lab
- ZIP outlines on Risk Horizon, Impact Lens, and Command Lab
- Hotspot arcs on Live Puls
- Sidebar in sheet order, wordmark, light and dark logos, and the favicon
- A glass homepage with a logo intro, and sign-in through Esri
- Skeleton loaders that respect a collapsed panel
- Schools and area-of-interest markers kept above the rate fill, and a recenter control beside the map

App routes only compose a page. Each screen owns a folder under `features/`. Shared chrome, the API client, and the disease store live in `shared/`.

</details>

## Apixa

Open-source TypeScript SDK. Sole human author, October – December 2026. MIT, ESM, Node.js 22+. The version in git is 3.0.0-rc.1.

<a href="https://github.com/a2mby/apixa" target="_blank" rel="noopener noreferrer">github.com/a2mby/apixa</a>

Application code keeps rewriting the same four things for every resource: URL builders, request types, response parsers, and cache keys. One resource definition produces the typed client, the mock, and the TanStack Query cache. Installing the package does not install React. Vue and Angular entry points are planned, and are not implemented.

TypeScript, React 18 or 19, TanStack Query 5, Zod 4, Node.js.

| Entry | What it is |
| --- | --- |
| `apixa` | Definitions, client, and fetch |
| `apixa/mocking` | Mock store, datasets, and register |
| `apixa/validation` | Zod 4 schemas, if you import it |
| `apixa/react` | Hooks on React and TanStack Query |

<details>
<summary>Client, mock, and cache</summary>

**Client.** `defineApi` and `defineApis`, nested resources, and custom operations added, removed, or overridden. URL and query building, fetch, middleware hooks, per-operation schemas, pagination, retry, and transforms.

**Mock.** Configured on the same definition as the live resource, with an in-memory store, transactions, dataset ids, and typed inline data. Custom operations apply to the mock too.

**Cache.** `useResource`, `useResourceQuery`, and `useResourceMutation` on TanStack Query, with a provider, hydration, prefetch, infinite queries, and a server-safe client for SSR. If TanStack Query is not installed, the hooks are typed as `ApixaMissingPeer_Install_tanstack_react_query`, so the first property read is a compile error.

</details>

<details>
<summary>Optimistic updates, cache keys, and files</summary>

A failed mutation should leave no list half-updated. Optimistic data is a set of layers over the server's value.

1. Each mutation owns layers. What the user sees is the base with every layer applied in order.
2. `begin` works out the new value for every targeted query before it writes a single one.
3. A committed layer stays until fresh server data replaces the base.
4. A failure rolls back as a unit.

Cache keys are built in a framework-neutral module, then used by React. Unsafe key parts are rejected. The infinite-query helper takes request options as its first argument, so two different calls cannot share a key. A stale fetch cannot replace data a mutation has already confirmed.

Files cover multipart upload, content-disposition filenames, and downloads as blob, ArrayBuffer, or text. Opt-in limits on size, count, MIME type, and extension fail before the request is sent. Those limits are a developer check. Transfer progress, streaming, integrity, and checkpoints are included. Binaries are left out of dehydrated server state. The mock serializes files under the same contract as the live client.

</details>

## ASquare

Full-Stack Software Engineer, August 2026 – October 2026. A major author of both products, alongside Zaid, Salsabeel, Gaith, and Omar.

<a href="https://a-square.org" target="_blank" rel="noopener noreferrer">a-square.org</a>

One product is used by employees all day: an ASP.NET Core system with three Next.js apps, three workers, PostgreSQL, and ClamAV. The other is the public site, with a CMS that lets the company edit it in place. I wrote 94 of the public site's 164 commits. The internal system is 117 commits across the same months.

C#, ASP.NET Core, .NET 10, Next.js, React, TypeScript, Express, PostgreSQL, SignalR, Docker, ClamAV, Azure.

<details>
<summary>Internal system</summary>

Locally, one Compose file runs the .NET host, three Next.js apps, three workers, Postgres, and ClamAV.

**Files and submissions.** One store, one scanner, one writer. Every upload, chat attachments included, goes through that path. A test runs the production pipeline and submission scanning against a real ClamAV. Submissions can be listed, read, moved between statuses, and downloaded with their attachments. Files later moved to object storage, together with the meeting-details model.

**Chat.** Real-time in-app chat over SignalR: messages, search, mentions, pins, emoji reactions, presence, and group pictures. The hub takes identity from the signed-in user. An authorization grid is tested over both HTTP and the hub.

**Employment portal.** Employees have a real employment status. Someone who is not active is sent to login, and their session ends before the redirect. Leave, career opportunities, avatars, and usernames. Activation email on hire, with a resend that only the CEO role can use. Administrators can suspend and restore an employee's credentials. Sign-in includes MFA enrollment and sessions that rotate and detect reuse, capped at 30 days. The organization module owns the employment tables. The portal does not write them itself.

**Meetings, calendar, and audit.** Audit rows cover MFA enroll and disable, recovery codes, password resets, and worker secrets and machine clients, where the actor is not an employee.

**The edge of the host.** CSRF header check and a CORS allowlist, forwarded headers and HSTS, machine-identity routes through an edge gateway path, an OpenAPI document that generates the frontend's API types, and a development boot that needs no production secrets in the tree.

**Frontend.** I replaced a legacy page switch with feature folders. Each feature keeps its config, content, data, hooks, types, and utils together, and opens through one page and modal shell. Reports, chat, the dashboard, calendar, and employees were rebuilt this way.

</details>

<details>
<summary>Public website</summary>

Next.js, React, and TypeScript, with an Express backend-for-frontend and a .NET public API in the same repository. The browser only talks to the BFF, and the BFF proxies to the system.

**CMS.** Home, contact, and departments carry stable node ids, so the CMS can address any block. Editors work on a draft in an inspector with a device preview, then publish. Draft API types, a store, a frame bridge, and responsive overrides. The content security policy only allows the preview as a same-origin frame. Backgrounds are editable from the CMS.

**Careers and requests.** The careers form submits through a BFF route. Service-request errors come back in a shape the page can show, through one shared helper. An internal API host receives submissions. A worker scans each one and sends the notification.

**Build and storage.** Azure settings and blob cleanup, which no longer embeds a storage key. CI covers lint, types, tests, and audit. Docker Compose includes a production smoke file, updated when the internal system moved to its own repository.

</details>

## Zaynoon

E-commerce and payments, October – November 2025. A grocery marketplace, built with Tariq Domi and Almutaz Younes. Live at <a href="https://zaynoon.com" target="_blank" rel="noopener noreferrer">zaynoon.com</a>.

A shopper builds a cart, picks a delivery window, and pays by card. After payment the order moves through the people who shop the stores, the drivers who deliver it, and the admins who run catalog, pricing, shortages, and payroll. Roles in the product: shopper, in-store shopper, driver, delivery manager, vendor, influencer, and admin.

My commits are on the admin side and the cart, where the catalog the shopper browses gets built.

PHP 8.2, Laravel 12, Inertia.js 2, Vue 3.5, TypeScript, Pinia, PrimeVue, Tailwind CSS 4, Laravel Scout, Stripe.

<details>
<summary>My part: the admin catalog</summary>

**MVP, October 2025**

- The admin shell, with dynamic admin fields and a sticky sidebar
- Product create, update, and delete
- Image preview and replace, and category icons drawn from slugs
- Cart quantity control, and an admin link on the product page
- Date formatting in admin tables

**Marketplace, November 2025**

- An admin image picker, with images shown across product, brand, and category forms
- Fast-add for products, and the product controller behind it

</details>

<details>
<summary>How the shopper moves, and how the product takes money</summary>

The shopper's path: browse the catalog, open a product, build the cart (line items, quantity, a tip for the driver), add an address, choose a delivery date from the dates that are actually available, apply or remove a discount code, take store credit off the total, pay by card, then a success page and a confirmation email once the order exists. A shopper adding a first address is returned straight to checkout.

Checkout prices the cart on the server and takes the card through Stripe. The secret key stays on the server, and the server decides the amount.

1. `CheckoutService` builds the amount from cart lines, delivery, driver tip, discount, and store credit. Checkout routes require a signed-in, verified user, and a feature flag that turns payments on.
2. `StripeService` creates one PaymentIntent with an idempotency key. If the amount, address, or tip changes, the existing intent is updated.
3. `PaymentSecurityService` compares the intent's amount in cents with the cart total after credit, and checks the address and delivery date against the cart being paid for. A mismatch is rejected.
4. The Vue checkout page confirms the card with Stripe Elements. Only the publishable key reaches the browser.
5. `POST /webhook/stripe` has no session. It verifies the raw body against the `Stripe-Signature` header, then handles success, failure, refunds, and disputes.
6. On success, the cart is found by its PaymentIntent id and marked paid only if it is not already. A replayed event returns the existing order.
7. Stripe fee calculation can fail and still let the webhook finish. A scheduled job retries it. Writing the order id back to Stripe goes through an outbox with its own retry job.

Refunds can go back to the card or to store credit, with polling for disputes. The same product also has in-store purchase sessions, a store-credit ledger, discount codes, driver payroll, vendor price-change requests, and bookkeeping views over Stripe amounts. Sandbox or live is whichever keys are in the environment.

</details>

## More work

Three smaller products: a campus ride-sharing pilot, the IEEE student websites, and a career exploration app.

### Juni

Scheduled campus ride groups. Fares, seat holds, and captain assignment are PostgreSQL functions. 24 of 30 commits, November 2026, with Salma.

<a href="https://github.com/Salma-ja/juni" target="_blank" rel="noopener noreferrer">github.com/Salma-ja/juni</a>

Students along one Irbid corridor (JUST, Yarmouk University, and Irbid National University) book a shared car the night before. Up to four students ride together, in a girls-only or boys-only car. Each student pays by their own pickup distance, and the four shares add up to the fare to the last 0.01 JD. A group is confirmed only when a named, licensed captain accepts. Cancel more than 12 hours ahead and the seat reopens with a refund. Later than that, the refund is forfeited.

Express calls the functions. It does not reimplement the money or the seat. `core.start_checkout` is idempotent. A 5-minute hold, with row locks in `core.pay()`, keeps a seat from being sold twice. `core.allocate_group_fares` splits by distance with largest-remainder rounding.

The client is a mobile web app with a PWA manifest and service worker, Android asset links for a packaged build, and a Render blueprint with the database closed off from the public internet. Cash at pickup is a real payment method.

PostgreSQL, TypeScript, Express, React, Expo.

<details>
<summary>The functions</summary>

- `core.start_checkout` returns the stored result for the same key
- `core.pay()` takes row locks for the hold
- `core.allocate_group_fares` splits by distance
- `core.assign_captain`, `captain_confirm`, and `captain_decline`
- `core.cancel_booking` for the 12-hour rule, and `core.pref_ok` for the car preference
- A settlement view (80% captain, 20% platform) and a demand view of weekly hotspots and class slots

A rehearsal path simulates checkout so the pilot can be judged without production accounts.

</details>

### IEEE JUST

The student-branch website and the Computer Society site. Both Laravel, both written by me. Vice Chair and Webmaster of the IEEE Computer Society, JUST chapter, March – October 2026.

**Branch site.** October 2026, 40 of 41 commits. One branch, any number of society sites, each with inner pages that can load their own stylesheet. The society rail grows with the number of societies. Each society has team groups and officers. Home has its own mobile layout. Society pages have an accent color and a logo. Achievement pages, global search, and the main-layout footer. A three-step join flow: IEEE membership with a tutorial video, the society, then the chapter form. An admin for every record, and `ieee:sync-seed-exports` to write the database back to seed files. Hover effects fall back to a simple fade when reduced motion is preferred.

**Computer Society site.** 59 commits, all mine, through July 2026. Majors and sections with subject prerequisites, a curriculum seeded from the official JUST catalog by scripts that fetch the university's plan pages, career paths per major, quizzes, and admin analytics.

Laravel, Inertia, TypeScript, Tailwind, PostgreSQL, Pest, GSAP.

### Try the Job

A career product of clusters, roles, projects, tasks, and a quiz. 95 of 105 commits, September 2025.

A person explores career clusters, opens a role, and works through a project's ordered tasks before submitting a link to their work. A quiz stores their answers and the role they matched. Next.js middleware keeps signed-out users off task pages. On the API side, a Django authentication class reads the bearer token, loads Clerk's JWKS, matches the key id, and verifies the RS256 signature before loading the user.

Django, Django REST framework, Next.js, TypeScript, Clerk, TanStack Query.

<details>
<summary>The data model</summary>

- Clusters, skills, companies, roles, projects, tasks, and hints
- Task order unique per project, and at most one hint of each kind on a task
- Progress unique per user and task, with started and completed times
- A dashboard of matched role, matched cluster, completed projects, and quiz attempts
- Quiz answers saved in session storage, so a refresh keeps them

</details>

## Study and teaching

B.Sc. Computer Science, Jordan University of Science and Technology, 2024–2027. GPA 3.49. Harvard CS50x and CS50 Web, including the Python and SQL work in that track.

**Instructor.** I teach Intro to Programming with C++ and Arduino.

**Vice Chair and Webmaster.** IEEE Computer Society, JUST chapter, March – October 2026.

**Organizer.** AI Modeling Hackathon 2.0, with 600+ participants in 121 teams.

Networking, system design, and databases are three separate subjects. The first and third come from my own study notes. The second is where they meet the software I have shipped.

<details>
<summary>Networking</summary>

From 242 pages of notes, starting at packets. Reverse proxies, load balancing, API gateways, CDNs, TLS termination, rate limiting, and the failure modes of retries. Nginx as the usual reverse proxy. A service mesh is the sidecar step beyond one gateway.

- **Reachability.** ICMP and TTL, DNS, NAT and port forwarding, STUN and TURN when a direct path fails
- **Routing.** Longest-prefix match. Why DNS round-robin drifts, and global load balancing as the fix
- **Proxies.** Forward versus reverse. Hiding backends, header routing, canary splits, TLS in one place
- **Load balancing.** Why a slow server is worse than a dead one, health checks that lie, sticky sessions and their cost
- **Gateways.** One front door for user, order, and payment services, with tokens, keys, and rate limits in one place
- **CDNs.** Edge, mid-tier, and origin. Cache keys, stampedes, coalescing, origin shields, pull versus push
- **HTTP caching.** Private versus shared caches, strong and weak ETags, `Vary` and key fragmentation
- **Rate limiting.** Token and leaky buckets, 429 versus slowing down, centralized versus distributed counters
- **Failure.** Timeouts from a p99 budget, retry storms, cascading failure, queue redelivery
- **Protocols.** HTTP, TLS trust chains, SMTP, IMAP, SSH, WebSockets, and gRPC streaming with Protobuf

</details>

<details>
<summary>System design</summary>

How those pieces compose, and how the products above are composed.

- More servers raise capacity, and shared bottlenecks remain
- Caching is one of the largest levers, and it creates stampedes and hot keys
- A queue absorbs bursts and adds latency. It cannot speed up a saturated consumer
- A gateway, a load balancer, and a CDN are three different boxes
- Timeouts, retries, and backpressure are design choices that can amplify load

In the software: Zaynoon checks the card amount against the cart, and a replayed webhook returns the existing order. ASquare's browser talks to a BFF, and every file goes through one scanner. Aman-n's maps and charts share one selected day. Apixa's one definition is the client, the mock, and the cache key, and optimistic updates are planned before any write. Juni's API calls `core.start_checkout` instead of reimplementing fares and holds.

</details>

<details>
<summary>Databases</summary>

From 96 pages of notes, and from PostgreSQL in the products. Fare allocation, seat holds, and idempotent checkout are PostgreSQL functions in Juni. PostgreSQL holds ASquare's employees, files, chat, and submissions. Zaynoon, IEEE, and Try the Job use relational models.

- **Isolation.** Dirty reads, lost updates, and why a double-spend needs a lock or an atomic update
- **Durability.** The write-ahead log, and committing once the log is durable
- **Idempotency.** Giving an operation an identity the schema can enforce
- **Storage and plans.** Row versus column storage, when Postgres ignores an index, reading `EXPLAIN`
- **Connections.** Pools, bulk statements versus driver batches versus transactions
- **Caching.** Write-through, hot keys, stampedes, and what is worth caching
- **Schema change.** Expand and contract, and the locks some `ALTER TABLE` forms take
- **Tenancy.** Shared schema, schema per tenant, database per tenant, and hybrids

</details>

---

Abdalrahman Bani Younes · Irbid, Jordan · [abdbyounes06@gmail.com](mailto:abdbyounes06@gmail.com)
