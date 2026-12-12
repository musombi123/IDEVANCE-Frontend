# IDEVANCE Game Foundry — Frontend

Independent desktop-first game production workspace for IDEVANCE.

This repository is the extracted frontend formerly located at `apps/nexora` in
`musombi123/RevelaCode-Frontend`. The extraction keeps the product code and
its dedicated tests/assets while giving it an independent build and release
lifecycle. The source RevelaCode repository remains the source of truth until
this migration is verified.

## Runtime boundary

- Designed for Windows, macOS and Linux desktop environments.
- Mobile browsers receive a desktop-required notice; they do not load the
  production workspace.
- Heavy game-engine, asset, SDK and build workloads run on the creator's
  computer through the IDEVANCE Local Agent at `127.0.0.1:8765`.
- The web frontend is a control interface. It must not send heavy production
  jobs to Render.
- The Foundry API defaults to `https://nexora-foundry-api.onrender.com`.

## Requirements

- Node.js 22
- npm
- A desktop browser for the web control interface
- IDEVANCE Local Agent for local project access, toolchain operations and builds

## Development

```bash
npm ci
npm run dev
```

Vite listens on `http://localhost:5174`.

## Build and test

```bash
npm test
npm run build
```

Build output is written to `dist/`.

## Configuration

Copy `.env.example` to `.env.local` and set:

```dotenv
VITE_NEXORA_API_URL=https://nexora-foundry-api.onrender.com
```

The API origin is public configuration, not a secret. Never place API keys,
database credentials, payment secrets or Local Agent signing secrets in
frontend environment variables.

## Product architecture

- Frontend: this repository.
- Game Foundry API and data services: separate IDEVANCE backend services.
- Local execution: signed IDEVANCE Local Agent on the creator's PC.
- Native desktop packaging: maintained in the dedicated IDEVANCE desktop
  application repository.

## Migration provenance

Extracted from `musombi123/RevelaCode-Frontend`, directory
`apps/nexora`, at source commit
`49484cdc935a4f3859b2fcd39bcb8cb50782b218`.

The original directory is intentionally retained in the source repository
until this independent repository passes build, test and integration checks.
