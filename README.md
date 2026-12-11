# HEILOS Analytics

HEILOS Analytics is a privacy-first web and product analytics platform.

**Founder & Project Maintainer:** [B. Mokshith Manikanta](https://github.com/manikanta-67)

## Contributors

Thanks to everyone who contributes to HEILOS Analytics!

| Name | GitHub Profile | Role |
|---|---|---|
| B. Mokshith Manikanta | [@manikanta-67](https://github.com/manikanta-67) | Founder & Project Maintainer |
| K. Anirudh | [@andykthebest-cmyk](https://github.com/andykthebest-cmyk) | Contributor |
| S. Hitesh Jain | [@hiteshjain-67](https://github.com/hiteshjain-67) | Contributor |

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
