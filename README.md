# IDEVANCE Game Foundry — Frontend

Independent desktop-first game production workspace for IDEVANCE.

This is the extracted frontend formerly located at `apps/nexora` in
`musombi123/RevelaCode-Frontend`. It now has an independent repository,
build and release lifecycle.

## Runtime boundary
- Desktop-first: Windows, macOS and Linux.
- Mobile browsers receive a desktop-required notice.
- Heavy game-engine, asset, SDK and build workloads run locally through the
  IDEVANCE Local Agent at `127.0.0.1:8765`.
- The frontend is a control interface; it must not send heavy production
  jobs to Render.
- API default: `https://nexora-foundry-api.onrender.com`.

## Requirements
- Node.js 22 and npm
- Desktop browser
- IDEVANCE Local Agent for local project access and builds

## Development
```bash
npm install
npm run dev
```
Vite runs at `http://localhost:5174`.

## Tests and production build
```bash
npm test
npm run build
```
Output is written to `dist/`.

## Configuration
Copy `.env.example` to `.env.local`. Set
`VITE_NEXORA_API_URL` to the public API origin. Do not put secrets in
frontend environment variables.

## Architecture
- Frontend: this repository.
- API/data services: separate IDEVANCE backend services.
- Local execution: signed IDEVANCE Local Agent on the creator's PC.
- Native desktop packaging: dedicated IDEVANCE desktop application repo.

## Migration provenance
Extracted from `musombi123/RevelaCode-Frontend/apps/nexora` at source
commit `49484cdc935a4f3859b2fcd39bcb8cb50782b218`.
The original source directory remains intact until this repository passes
build, test and integration verification.
