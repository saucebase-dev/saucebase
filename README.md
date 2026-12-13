<p align="center">
  <br/>
  <strong>The AI-ready Laravel SaaS kit.</strong>
  <br/>
 Everything your SaaS needs, ready for your AI to build on<br/><br/>
</p>

<div align="center">

[![Tests](https://github.com/saucebase-dev/saucebase/actions/workflows/test.yml/badge.svg)](https://github.com/saucebase-dev/saucebase/actions/workflows/test.yml)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.4+-777BB4?logo=php&logoColor=white)](https://php.net)
[![Vue 3.5](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vue.js&logoColor=white)](https://vuejs.org)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

> [!TIP]
> **Full documentation:** [docs.saucebase.dev](https://docs.saucebase.dev/) · **Guide for AI agents:** [for-agents.md](https://docs.saucebase.dev/for-agents.md)

Saucebase is a modular Laravel SaaS starter kit. Sign-in, Stripe billing, a blog, an admin panel and the rest of what every SaaS needs are already built and tested, on a Vue or React UI you own. You add features as modules, and their code lands in your app to change as you like.

It is built for working with an AI agent. Every module ships [Laravel Boost](https://github.com/laravel/boost) guidelines and skills, so Claude Code, Cursor or any coding agent knows how each part works and builds on it correctly from the first prompt.

## What you get

- **A Vue 3 or React 19 app** on Inertia.js, Tailwind CSS 4 and shadcn components, with light and dark mode and server-side rendering where search needs it
- **An admin panel** built on Filament 5, with roles and permissions
- **Settings** for users (a settings modal) and for the site (admin pages)
- **Navigation, breadcrumbs, translations and a sitemap**, which modules add to
- **A Storybook design system** for the UI components, colours and type
- **Tests from day one**: PHPUnit and Playwright end-to-end tests for every module, PHPStan, Pint and ESLint
- **One-command install**, running on Docker, native PHP, Laravel Herd or Lerd

## Modules

Pick the ones your product needs when you install, or add them later.

| Module | What it does |
| --- | --- |
| [Auth](https://github.com/saucebase-dev/auth) | Login, registration, social login (Google, GitHub), passkeys, magic links, email verification, password reset, impersonation and user admin |
| [Billing](https://github.com/saucebase-dev/billing) | Stripe checkout, subscriptions, free trials, a pricing page, invoices, plan limits and a revenue dashboard |
| [Blog](https://github.com/saucebase-dev/blog) | Posts, categories, tags, scheduling, an RSS feed and SEO with structured data |
| [Announcements](https://github.com/saucebase-dev/announcements) | Site-wide banners, scheduled and targeted at visitors or signed-in users |
| [Roadmap](https://github.com/saucebase-dev/roadmap) | A public roadmap with feature requests, upvotes, comments and team replies |
| [Coming Soon](https://github.com/saucebase-dev/coming-soon) | A coming soon page that keeps visitors out while you build |
| [Themes](https://github.com/saucebase-dev/themes) | A visual theme editor for colours, fonts, radius and shadows, with live preview |
| [AI Chat](https://github.com/saucebase-dev/ai-chat) | A streaming AI chat with conversation history, web search, image generation and monthly limits per plan, on OpenAI, Anthropic, Gemini and more |

Every module works on both Vue and React.

### How modules work

A module is a Composer package. Installing it puts its code in your app's `modules/` folder: models, migrations, controllers, pages, tests and the agent's guidelines. From then on the code is yours. Change a field, a page or a rule by editing the file, with nothing in `vendor/` to work around. Updates are there when you want them, not forced on you.

### Templates

A template is a whole product built from modules: its pages, plans, landing page and look, ready to change.

| Template | What it is |
| --- | --- |
| [Chat](https://github.com/saucebase-dev/chat) | An AI chat product with Free and Pro plans, on AI Chat, Billing and Themes: `saucebase new my-chat --template=saucebase/chat` |

## Install

```bash
curl -fsSL https://install.saucebase.dev | bash
```

On macOS or Linux, it installs PHP and Composer if they are missing, then asks how to run the app (Docker or native PHP, plus Laravel Herd or Lerd when you have them), Vue or React, and which modules to add. You need Node.js 22.12 or newer to build the frontend. For Windows and every option, see [Installation](https://docs.saucebase.dev/getting-started/installation/).

Already have PHP and Composer?

```bash
composer global require saucebase/installer
saucebase new my-app
```

### With an AI agent

Paste this into Claude Code, Cursor or any coding agent:

```text
Create a new Saucebase app called my-app. Install the CLI with
`composer global require saucebase/installer` and make sure Composer's
global bin folder is on PATH, then run
`saucebase new my-app --driver=native --stack=vue --all-modules --no-interaction`.
When it finishes, tell me the URL to open and the next steps it printed.
```

This installs everything with defaults: native PHP, Vue and every module. To choose the environment, framework and modules yourself, run the interactive installer above instead.

Building on an existing Saucebase app? Point your agent at the [agent guide](https://docs.saucebase.dev/for-agents.md) before it writes code. To give it the core and module guidelines and skills, run `php artisan boost:install`, `php artisan modules:boost`, then `php artisan boost:update` in the app. See [AI agents](https://docs.saucebase.dev/core/ai-agents/).

## Repositories

| Repository | What it is |
| --- | --- |
| [saucebase/core](https://github.com/saucebase-dev/core) | The package every Saucebase app runs on: the starter UI, the module system and the admin panel |
| [saucebase/installer](https://github.com/saucebase-dev/installer) | The `saucebase` CLI that creates and sets up apps |
| [install](https://github.com/saucebase-dev/install) | The one-line install script behind `install.saucebase.dev` |
| [laravel-playwright](https://github.com/saucebase-dev/laravel-playwright) | Playwright end-to-end testing for Laravel: factories, Artisan, config overrides and time travel |
| This repository | The contributor workspace (below) |

## Contributing

This repository is the contributor workspace: clone it to work on [`saucebase/core`](https://github.com/saucebase-dev/core), the modules, or the app itself. To build an app with Saucebase, use the installer above rather than cloning it. Setup and workflow are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT.
