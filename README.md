# HEILOS Analytics

HEILOS Analytics is an independently developed privacy-first web and product analytics platform.

**Developer:** B. Mokshith Manikanta

## Getting started

### Requirements

- Node.js 20.19 or later (Node.js 22 LTS recommended)
- PostgreSQL 12.14 or later
- pnpm 12.3.4

### Install from source

```bash
git clone https://github.com/manikanta-67/heilos-analiytics.git
cd heilos-analiytics
pnpm install
```

Create an `.env` file with your database connection and application secret:

```bash
DATABASE_URL=connection-url
APP_SECRET=random-string
```

Generate a secure secret with `openssl rand -hex 32`, then build and start the application:

```bash
pnpm build
pnpm start
```

The application is available at `http://localhost:3000` by default.

## Docker

Download the Docker image:

```bash
docker pull docker.umami.is/umami-software/umami:latest
```

Use Docker Compose to start the application and its database:

```bash
docker compose up -d
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.

## License

This project is distributed under the MIT License. See [LICENSE](./LICENSE).
