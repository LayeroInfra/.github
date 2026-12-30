# Layero

English · [Русский](#layero-на-русском)

**Build, deploy and run applications in the cloud.**

Layero hosts websites, APIs, bots and full-stack applications. Connect a Git
repository, upload a local project or deploy from your AI coding assistant.

- [Hosting](https://layero.ru/en/apps?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=en_apps) — static sites, server-side rendering, Node.js, Python and custom Dockerfiles.
- [Compute](https://docs.layero.ru/en/runtime/modes/) — let an HTTP service sleep when idle or choose paid Always On for bots and background workers.
- [Data](https://layero.ru/en/data-api?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=en_data-api) — PostgreSQL, Data API, authentication and file storage.
- [CI/CD](https://docs.layero.ru/en/cli/github-actions/) — automated builds, branch previews, rollbacks and GitHub Actions deployments.
- [AI agents](https://docs.layero.ru/en/agents/) — MCP, CLI and agent skills for Cursor, Claude Code, Codex and Gemini CLI.

Cloud functions (TypeScript and Python) and managed CI runners are in a limited pilot.
Hosting is in Russia. Documentation is available in English and Russian.

[Deploy a project](https://app.layero.ru/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=en_deploy) ·
[Host an online store](https://layero.ru/en/ecommerce?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=en_store) ·
[Explore a multiplayer quiz built with the Data API](https://github.com/LayeroInfra/examples/tree/main/quiz-bigshow)

From your project directory, run `npx layero@latest deploy`.

🌐 [layero.ru/en](https://layero.ru/en/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=en_home) · 📚 [docs.layero.ru/en](https://docs.layero.ru/en/) · 📡 [status.layero.app](https://status.layero.app) · 💬 [t.me/layero_ru](https://t.me/layero_ru)

## Three ways to publish

| Situation | Path |
|---|---|
| Code lives in a repository on GitHub, GitVerse, GitLab, GitFlic or SourceCraft | Connect it in the dashboard or run `npx layero@latest projects create --repo <provider>:<owner/repo>`. From then on push to the production branch to deploy, or use another branch for a preview. |
| A folder with code, no repository needed | `npx layero@latest deploy` — the CLI ships the directory, the platform builds it and prints the address. No account yet: `deploy --claim` publishes a static site or SPA for one hour; the CLI returns a link for a person to keep it in their account. |
| From an AI agent | One skill and one MCP server for any client: `npx skills add LayeroInfra/layero-agents`, `npx -y add-mcp https://mcp.layero.ru/mcp`. Docs: [docs.layero.ru/en/agents](https://docs.layero.ru/en/agents/). |

## Code

Sources live on GitHub, mirrors on GitVerse. Both are equal for reading;
issues and pull requests are accepted on GitHub.

| Repository | GitHub | GitVerse | What is inside |
|---|---|---|---|
| **layero-agents** | [github](https://github.com/LayeroInfra/layero-agents) | [gitverse](https://gitverse.ru/layero/layero-agents) | The canon for AI agents: the `layero` skill, MCP config, install commands; the Claude Code and Cursor plugins and the MCP registry entry are generated from it. |
| **cli** | [github](https://github.com/LayeroInfra/cli) | [gitverse](https://gitverse.ru/layero/cli) | CLI sources (`npm i layero`): deploy a folder, create a project from a repository, environments, domains, env vars, databases, Data API. JSON events and exit codes for agents and CI. |
| **layero-docs** | [github](https://github.com/LayeroInfra/layero-docs) | [gitverse](https://gitverse.ru/layero/layero-docs) | Documentation for docs.layero.ru (Docusaurus, ru/en); every page is also served as Markdown. |
| **examples** | [github](https://github.com/LayeroInfra/examples) | [gitverse](https://gitverse.ru/layero/examples) | Ready-made examples: Vite, Next.js SSR, Astro, static. Built and deployed by our Action on every push. |
| **layero-uptime** | [github](https://github.com/LayeroInfra/layero-uptime) | — | An example app on its own Dockerfile (Go) in the Always On mode: an uptime monitor with Postgres and Telegram alerts, [uptime.layero.app](https://uptime.layero.app). |
| **layero-inbox** | [github](https://github.com/LayeroInfra/layero-inbox) | [gitverse](https://gitverse.ru/layero/layero-inbox) | A reference app without a backend: Postgres, Data API, auth, files, Telegram notifications, [inbox.layero.app](https://inbox.layero.app). |
| **deploy-action** | [github](https://github.com/LayeroInfra/deploy-action) | [gitverse](https://gitverse.ru/layero/deploy-action) | The official GitHub Action for deploying from CI. |
| **design-system** | [github](https://github.com/LayeroInfra/design-system) | [gitverse](https://gitverse.ru/layero/design-system) | UI component catalogue (Storybook), hosted on Layero itself: [ui-catalog-ds.layero.app](https://ui-catalog-ds.layero.app). |

Organization on GitVerse: [gitverse.ru/layero](https://gitverse.ru/layero).

## For AI agents

[Install in VS Code, Codex, Claude Code, Cursor or Gemini CLI](https://github.com/LayeroInfra/layero-agents#install) ·
[See example requests](https://www.mcpchannel.ai/discover/layero)

Layero assumes an agent drives the deploy. There is one source of rules — the
`layero` skill in `layero-agents`; everything else is generated from it or
checked against it.

- The skill into any agent: `npx skills add LayeroInfra/layero-agents`.
- The MCP server into any client: `npx -y add-mcp https://mcp.layero.ru/mcp`
  (Streamable HTTP, OAuth sign-in, `LAYERO_TOKEN` for CI). Tools: a
  project from a repository with its first build, static publishing,
  environments, logs and rollback, domains, env vars, analytics, Data API.
  Docs search works without signing in.
- CLI for agents: `npx layero@latest deploy --json` — JSON-lines events,
  stable error codes with `next_action`, exit codes by class; sign-in with no
  localhost callback.
- The same rules as plain text for agents without skills or MCP:
  [`llms.txt`](https://layero.ru/llms.txt).
- Client-specific commands (Claude Code, Cursor, Codex):
  [docs.layero.ru/en/agents/install](https://docs.layero.ru/en/agents/install).

## Elsewhere

npm [`layero`](https://www.npmjs.com/package/layero) ·
[MCP registry `ru.layero/layero`](https://registry.modelcontextprotocol.io/v0.1/servers?search=ru.layero) ·
[skills.sh](https://skills.sh/LayeroInfra/layero-agents) ·
[Product Radar](https://productradar.ru/product/layero/) ·
[Glama](https://glama.ai/mcp/connectors/ru.layero/layero) ·
[Grok Build Directory](https://grok-build.directory/plugins/layero) ·
[Agent-Skills.md](https://agent-skills.md/skills/LayeroInfra/layero-agents/layero) ·
[Awesome Skills](https://www.awesomeskills.dev/en/skill/layero-agents-layero) ·
[MCP Channel](https://www.mcpchannel.ai/skills/layero) ·
[Awesome MCP Servers](https://mcpservers.org/servers/docs-layero-ru-en-agents) ·
[Context7](https://context7.com/layeroinfra/layero-docs) ·
[DeepWiki](https://deepwiki.com/LayeroInfra/examples) ·
[Product Hunt](https://www.producthunt.com/products/layero) ·
[GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-layero).
[All public listings](https://github.com/LayeroInfra/layero-agents#где-layero-представлен)

Support: [docs.layero.ru/en/contacts](https://docs.layero.ru/en/contacts/).

---

## Layero на русском

**Облачная платформа для разработки, деплоя и хостинга приложений.**

Запускайте сайты, API, ботов и приложения с базой данных. Подключите
репозиторий, загрузите папку с кодом или поручите деплой ИИ-агенту.

- [Хостинг](https://layero.ru/apps?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=ru_apps) — статические сайты, SSR, Node.js, Python и свой Dockerfile.
- [Режимы работы](https://docs.layero.ru/runtime/modes/) — API может засыпать при простое. Для ботов и воркеров есть платный режим «Всегда включено».
- [Данные](https://layero.ru/data-api?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=ru_data-api) — PostgreSQL, Data API, авторизация пользователей и хранилище файлов.
- [CI/CD](https://docs.layero.ru/cli/github-actions/) — автоматические сборки, превью веток, откат и деплой из GitHub Actions.
- [ИИ-агенты](https://docs.layero.ru/agents/) — MCP, CLI и навыки для Cursor, Claude Code, Codex и Gemini CLI.

Облачные функции на TypeScript и Python, а также раннеры CI доступны участникам закрытого пилота.
Серверы в России, оплата в рублях.

[Создать проект](https://app.layero.ru/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=ru_deploy) ·
[Разместить интернет-магазин](https://layero.ru/ecommerce?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=ru_store) ·
[Посмотреть код викторины на Data API](https://github.com/LayeroInfra/examples/tree/main/quiz-bigshow)

Чтобы опубликовать проект, запустите в его папке `npx layero@latest deploy`.

🌐 [layero.ru](https://layero.ru/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=ru_home) · 📚 [docs.layero.ru](https://docs.layero.ru) · 📡 [status.layero.app](https://status.layero.app) · 💬 [t.me/layero_ru](https://t.me/layero_ru)

---

## Три способа опубликовать проект

| Ситуация | Путь |
|---|---|
| Код в репозитории на GitHub, GitVerse, GitLab, GitFlic или SourceCraft | Подключите его в панели или `npx layero@latest projects create --repo <provider>:<owner/repo>`. Пуш в основную ветку обновит проект, в другую — создаст превью. |
| Папка с кодом, репозиторий не нужен | `npx layero@latest deploy` — CLI отправляет каталог, платформа собирает и печатает адрес. Без аккаунта: `deploy --claim` публикует статический сайт или SPA на один час; ссылка для переноса в аккаунт приходит в ответе CLI. |
| Из AI‑агента | Один навык и один MCP‑сервер для любого клиента: `npx skills add LayeroInfra/layero-agents`, `npx -y add-mcp https://mcp.layero.ru/mcp`. Документация: [docs.layero.ru/agents](https://docs.layero.ru/agents/). |

## Код

Исходники живут на GitHub, зеркала — на GitVerse. Оба адреса равноправны
для чтения; issues и pull requests принимаются на GitHub.

| Репозиторий | GitHub | GitVerse | Что там |
|---|---|---|---|
| **layero-agents** | [github](https://github.com/LayeroInfra/layero-agents) | [gitverse](https://gitverse.ru/layero/layero-agents) | Канон для AI‑агентов: навык `layero`, конфиг MCP, команды установки; из него генерируются плагины Claude Code и Cursor и запись в реестре MCP. |
| **cli** | [github](https://github.com/LayeroInfra/cli) | [gitverse](https://gitverse.ru/layero/cli) | Исходники CLI (`npm i layero`): деплой папки, проект из репозитория, окружения, домены, env, базы, Data API. JSON‑события и коды выхода для агентов и CI. |
| **layero-docs** | [github](https://github.com/LayeroInfra/layero-docs) | [gitverse](https://gitverse.ru/layero/layero-docs) | Документация docs.layero.ru (Docusaurus, ru/en), каждая страница доступна и как Markdown. |
| **examples** | [github](https://github.com/LayeroInfra/examples) | [gitverse](https://gitverse.ru/layero/examples) | Готовые примеры: Vite, Next.js SSR, Astro, статика. Собираются и выкатываются нашим Action при каждом push. |
| **layero-uptime** | [github](https://github.com/LayeroInfra/layero-uptime) | — | Пример приложения на своём Dockerfile (Go) в режиме «Всегда включено»: монитор сайтов с Postgres и уведомлениями в Телеграм, [uptime.layero.app](https://uptime.layero.app). |
| **layero-inbox** | [github](https://github.com/LayeroInfra/layero-inbox) | [gitverse](https://gitverse.ru/layero/layero-inbox) | Эталонное приложение без бэкенда: Postgres, Data API, вход, файлы, уведомления в Телеграм, [inbox.layero.app](https://inbox.layero.app). |
| **deploy-action** | [github](https://github.com/LayeroInfra/deploy-action) | [gitverse](https://gitverse.ru/layero/deploy-action) | Официальный GitHub Action для деплоя из CI. |
| **design-system** | [github](https://github.com/LayeroInfra/design-system) | [gitverse](https://gitverse.ru/layero/design-system) | Каталог UI‑компонентов (Storybook), живёт на самой Layero: [ui-catalog-ds.layero.app](https://ui-catalog-ds.layero.app). |

Организация на GitVerse: [gitverse.ru/layero](https://gitverse.ru/layero).

## Для AI‑агентов

[Установка в VS Code, Codex, Claude Code, Cursor и Gemini CLI](https://github.com/LayeroInfra/layero-agents#установка) ·
[Примеры запросов](https://www.mcpchannel.ai/discover/layero)

Layero рассчитан на то, что деплоем управляет агент. Источник правил один —
навык `layero` в репозитории `layero-agents`; всё остальное из него
генерируется или проверяется гейтом.

- Навык в любой агент: `npx skills add LayeroInfra/layero-agents`.
- MCP‑сервер в любой клиент: `npx -y add-mcp https://mcp.layero.ru/mcp`
  (Streamable HTTP, вход через OAuth, для CI — `LAYERO_TOKEN`). Инструменты: проект из репозитория с первой сборкой, публикация статики,
  окружения, логи и откат, домены, env, аналитика, Data API. Поиск по
  документации работает без входа.
- CLI для агентов: `npx layero@latest deploy --json` — построчные
  JSON‑события, стабильные коды ошибок с `next_action`, коды выхода по
  классам; вход без localhost‑колбэка.
- Те же правила текстом для агентов без навыков и MCP:
  [`llms.txt`](https://layero.ru/llms.txt).
- Команды для конкретных клиентов (Claude Code, Cursor, Codex):
  [docs.layero.ru/agents/install](https://docs.layero.ru/agents/install).

## Где ещё

npm [`layero`](https://www.npmjs.com/package/layero) ·
[реестр MCP `ru.layero/layero`](https://registry.modelcontextprotocol.io/v0.1/servers?search=ru.layero) ·
[skills.sh](https://skills.sh/LayeroInfra/layero-agents) ·
[Product Radar](https://productradar.ru/product/layero/) ·
[Glama](https://glama.ai/mcp/connectors/ru.layero/layero) ·
[Grok Build Directory](https://grok-build.directory/plugins/layero) ·
[Agent-Skills.md](https://agent-skills.md/skills/LayeroInfra/layero-agents/layero) ·
[Awesome Skills](https://www.awesomeskills.dev/en/skill/layero-agents-layero) ·
[MCP Channel](https://www.mcpchannel.ai/skills/layero) ·
[Awesome MCP Servers](https://mcpservers.org/servers/docs-layero-ru-en-agents) ·
[Context7](https://context7.com/layeroinfra/layero-docs) ·
[DeepWiki](https://deepwiki.com/LayeroInfra/examples) ·
[Product Hunt](https://www.producthunt.com/products/layero) ·
[GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-layero).
[Все публичные площадки Layero](https://github.com/LayeroInfra/layero-agents#где-layero-представлен)

Поддержка: [docs.layero.ru/contacts](https://docs.layero.ru/contacts/).
