# PakQuiz

A quiz platform for Pakistan-focused knowledge challenges, built on a modern full-stack foundation: **Laravel 13 + React 19 (Inertia 2)** with AI-assisted content capabilities and one-command Docker deployment.

## Highlights

- **Modern SPA architecture** — Inertia 2 + React 19 + Vite 7, with optional SSR support
- **Authentication** via Laravel Fortify
- **AI integration** — optional local LLM features through Ollama (`cloudstudio/ollama-laravel`)
- **Type-safe frontend** — TypeScript, Zod validation, TanStack Query / Table / Form
- **Polished UI kit** — Radix UI primitives, shadcn-style components, Tailwind CSS 4
- **Production-ready ops** — Docker + nginx configuration, Pest tests, Pint code style, ESLint + Prettier

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 13, PHP 8.3+, Livewire, Fortify |
| Frontend | React 19, Inertia 2, TypeScript, Tailwind CSS 4 |
| UI | Radix UI, shadcn-style components, Lucide icons |
| State/Data | TanStack Query, TanStack Table, TanStack Form, Zod |
| AI | Ollama (local LLMs) |
| Testing | Pest |
| DevOps | Docker, docker-compose, nginx, Vite SSR |

## Getting Started

### Prerequisites

- PHP 8.3+, Composer
- Node.js 20+
- Docker (optional, for containerized setup)

### Local development

```bash
# Install backend dependencies and prepare the app
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate

# Install frontend dependencies
npm install

# Run API server, queue worker, and Vite dev server together
composer run dev
```

Or use Docker:

```bash
docker-compose up --build
```

### Production build

```bash
npm run build        # SPA build
npm run build:ssr    # SSR build (optional)
```

### Testing

```bash
composer run test    # Pest test suite
npm run lint         # ESLint + fix
npm run format       # Prettier
npm run types        # TypeScript check
```

## Project Structure

```
pakquiz2/
├── app/                  # Laravel application code
├── resources/            # React (Inertia) pages & components
├── routes/               # Web & API route definitions
├── database/             # Migrations, factories, seeders
├── config/               # Laravel configuration
├── tests/                # Pest tests
├── docker-compose.yml    # Container orchestration
├── Dockerfile / Dockerfile.app
└── nginx.conf            # Production web server config
```

## License

MIT
