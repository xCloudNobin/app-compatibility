# Laravel for Rust

- Action: **create**
- Target source: [`xCloudNobin/deploy-test-laravel-rust`](https://github.com/xCloudNobin/deploy-test-laravel-rust) (public, published 2026-12-02; `laravel/rust` skeleton at `af5a71e` plus the todo files, MySQL)
- Status: **lab-verified as a workaround only** (2026-12-01); xCloud has no Rust deployment path yet, so live qualification through the intended flow is blocked

## Why it exists

[Laravel for Rust](https://laravel.com/rust) (beta, crate `laravel-rust` 0.1.3, Laravel CLI 0.3.0, released 2026-12-01) is Laravel's conventions on Axum/Tokio: one compiled binary plus `public/`, `resources/views/` and `storage/`, with Inertia + React + Vite for the frontend. It is the first Laravel-branded app xCloud cannot deploy from Git, and the first fixture whose repository carries **both** `Cargo.toml` and `package.json`. It doubles as the candidate fixture for general Rust support.

## What it does

`laravel new todo --rust` scaffold (Inertia + React + TypeScript + Tailwind + Vite Plus), switched from PostgreSQL to MySQL (`database-mysql` feature), plus a small todo app: `#[model] Todo` (id, title, completed, timestamps), one migration, `#[laravel::input]` validation (`required`, `max_length(255)`), routes `GET /`, `POST /todos`, `PATCH /todos/{todo}` (toggle), `DELETE /todos/{todo}`, one Inertia page `Todos.tsx`. CSRF via the framework's XSRF cookie. Health at `/up`.

## Build and run (production)

- Toolchain: Rust >= 1.99 (verified with rustc 1.100.1), Node 22, npm.
- Build: `cargo build --release` (3 m 30 s cold on a 4-vCPU lab server, 72 MB binary; toolchain plus build cache about 3.7 GB on disk) and `npm run build` (under 1 s; output in `public/build`, not `dist/`).
- Schema: `./todo migrate --force`.
- Run: `SERVER_HOST=127.0.0.1 SERVER_PORT=$PORT ./todo` from the app directory (or set `APP_BASE_PATH`). It reads `.env` itself. Required: `APP_ENV=production`, `APP_DEBUG=false`, `APP_KEY`, `APP_URL` (the app only answers that host), `DB_CONNECTION=mysql`, `DATABASE_URL=mysql://...`.
- Extra processes for real apps: `./todo queue:work`, cron `./todo schedule:run` every minute.
- Footprint: about 35-50 MB RSS idle under PM2.

## What happened on xCloud (lab, 2026-12-01)

- **Git detection misreads it.** `FrameworkDetector` checks `package.json` before `Cargo.toml`, so the repo is detected as a **static Vite site** (`build_command: npm run build`, `web_root: dist`, `supported: true`). Deploying that would serve a 404 (`public/build` holds the assets, there is no `dist/`, and nothing runs the binary). Without `package.json` the same repo gets "Rust apps are not supported for Git deployment yet."; Rust has no container recipe (`RECIPE_STACKS` omits it).
- **Workaround that works:** a Node.js site (any repo), the release bundle copied into the site directory, and the site's Node settings changed to start command `SERVER_HOST=127.0.0.1 SERVER_PORT=$PORT ./todo` on the site's port. xCloud's PM2 wrapper loads `.env`, exports `PORT`, and nginx proxies to it. Verified: `/up` 200, add, toggle and delete through nginx and over HTTPS in a headless browser, Inertia mounted, no console errors.
- Not covered by the workaround: building on the server (no Rust toolchain for the site user), redeploys from Git, queue worker and scheduler, zero-downtime releases.

## Qualification

- [x] Scaffold, todo CRUD and migrations compile and run (`cargo build --release`, `migrate --force`).
- [x] Production run on a lab xCloud server behind xCloud's nginx + PM2 (Node site workaround): health, create, validation (empty title rejected), toggle, delete, 404 fallback.
- [x] Publish `xCloudNobin/deploy-test-laravel-rust` with README, `.env.example` (MySQL) and license (2026-12-02).
- [ ] Add a smoke script to the target repo.
- [ ] Live xCloud deployment through a first-party Rust or Laravel-for-Rust flow, once one exists.
- [ ] Restart and redeploy persistence; queue worker and scheduler.

Read [ACCEPTANCE.md](../ACCEPTANCE.md) and [AGENTS.md](../AGENTS.md).
