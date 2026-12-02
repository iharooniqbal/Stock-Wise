# StockWise
### Inventory reorder & expiry alerts for small retailers

StockWise tells a shop owner two things every week, in plain language:
**what to reorder now**, and **what to discount before it expires** —
either through a browser dashboard or (eventually) plain WhatsApp texts.

This project now has three parts, from simplest to most real:

```
StockWise/
├── browser_demo/        <- The original single-file demo (no setup, no backend)
│   └── index.html          Open directly in a browser — good for a quick pitch
│
├── backend/              <- THE REAL PRODUCT: real database, real auth,
│   ├── app/                  real ML pipeline on real transaction history
│   ├── dashboard.html        A dashboard that calls the live backend API
│   ├── requirements.txt
│   └── README.md             <- Full details on what's real vs. what's next
│
├── offline_model/        <- The original class-project Decision Tree
│   ├── src/                  (data generation + training scripts)
│   ├── results/               kept as the "offline benchmark" model
│   └── FMCG_Project_Proposal.docx
│
└── docs/
    ├── business_plan.md
    ├── demo_script.md
    └── pitch_deck.html
```

## Which one should I open?

- **Want to see it in 10 seconds, no setup?** → `browser_demo/index.html`
- **Want the real thing — real login, real database, real predictions
  from actual sales history?** → `backend/README.md` (takes 2 minutes to
  run on your own machine)
- **Need the class assignment materials (Decision Tree + proposal)?** →
  `offline_model/`
- **Presenting this to someone?** → `docs/pitch_deck.html` and
  `docs/demo_script.md`

## The Honest Status
- Real backend, real database, real authentication, real multi-tenant
  security (tested: a user cannot access another store's data — confirmed
  returning 403/401 as it should)
- Real ML pipeline computing forecasts and risk scores from actual
  transaction history, not typed-in averages
- Real expiry-batch tracking with FEFO (first-expired-first-out) logic
- Alert generation logic is real and working
- **Production-hardened**: environment-based config, real Alembic
  migrations, input validation, explicit overselling policy, restricted
  CORS, and 93 automated tests — all passing on SQLite **and verified
  against real PostgreSQL** (see `backend/README.md`)
- **Commercial-readiness pass**: a real admin role (CLI-promoted, not
  self-serve), a scheduler split into a separate worker process so it's
  safe to run multiple API instances, rate limiting on login/signup
  (proven with a real 429 test), structured JSON logging, and a backup
  script that was actually tested end-to-end — including restoring the
  backup and confirming the data came back correctly
- **Real POS + bulk import**: a working point-of-sale checkout screen
  (`backend/pos.html`) with atomic multi-item carts, and a CSV/Excel
  bulk product importer with smart column matching — both tested with
  automated tests and verified live against the running server
- **Employee roles, profit analytics, dead-stock detection, AI advisor**:
  invite cashiers/managers with real permission limits (a cashier can
  ring up sales but is blocked from profit data — tested), see profit
  and margin from real sales, find capital stuck in slow stock, and ask
  plain-English questions answered from your actual data. The advisor is
  intent-matched routing over real computed numbers, not a general LLM —
  said plainly in the code and docs
- Docker + `docker-compose.yml` + a concrete `DEPLOYMENT.md` for
  Render/Railway are ready — actually deploying needs your own hosting
  account, which I can't create for you
- Not connected to a real WhatsApp number yet (needs a Meta/Twilio
  business account)
- No real paying customers or real shop data yet (needs a pilot —
  intentionally the next step, not more features, per the review)

See `backend/README.md` for the full technical breakdown and
`docs/business_plan.md` for the path from here to a real business.

## Latest additions
Purchase orders (draft -> approve -> send -> receive), a daily briefing
(detect / explain / recommend), expiry tiers with money-at-risk, barcode
+ payment method in POS, multi-branch stock transfers, business-type
templates, and a WhatsApp channel. Details, and exactly what is and isn't
verified, are in `backend/README.md`. One correction worth knowing: an
earlier migration failed on databases that already had users — found while
upgrading real Postgres data, fixed, and now covered by a regression test.

## Latest: Phase 1 financial integrity
The most important update yet, because it was explicitly flagged as the
prerequisite for everything else: a client can no longer dictate the
price it pays (server-controlled pricing + role-capped discounts, proven
by actually sending a price-injection attempt against the live server),
money is now Decimal end-to-end (no float drift — proven with 30 sales
of a fractional-price item summing to an exact total), concurrent sales
of the last units of stock can no longer both succeed (proven with a
real two-thread race against PostgreSQL row locking), sales can be
voided/refunded, and there's a real audit log. Full details, including
a migration bug found and fixed against the real 455-row populated
Postgres database in this session, are in `backend/README.md`.
