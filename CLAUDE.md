# SecretShare App

One-time secret sharing service — paste a secret, get a pickup URL that works exactly once then self-destructs.

## Architecture
Two independently deployed services:

| Service | Path | URL |
|---|---|---|
| ASP.NET Core API | `SecretShareApi/` | https://secretshare-api.sebaslive.xyz |
| Vue 3 frontend | `SecretShareFrontEnd/` | https://secretshare.sebaslive.xyz |

## Stack
- **API:** ASP.NET Core, Entity Framework Core, PostgreSQL, Repository pattern
- **Frontend:** Vue 3 + TypeScript + Vite, Bootstrap Vue Next

## Deployment
- **Platform:** self-hosted on a home server (web VM), exposed through a Cloudflare Tunnel. Moved off Railway in December 2026.
- **Build:** push to `master` → `.github/workflows/images.yml` builds both Dockerfiles on GitHub's runners and pushes them to ghcr.io:
  - `ghcr.io/sebastiaanvanoorschot/secretshare-api` (`:latest` and `:<commit sha>`)
  - `ghcr.io/sebastiaanvanoorschot/secretshare-frontend` (`:latest` and `:<commit sha>`)
- **Deploy:** the web VM pulls those images. The workflow cannot reach the home server, and the server-side deploy config does not live in this repo.
- **Database:** PostgreSQL on the web VM, in its own `secretshare` database with a non-superuser login.
- **Environment:** the API reads `ConnectionStrings__DefaultConnection` from the VM's environment. The frontend's API URL is baked in at build time from `SecretShareFrontEnd/.env.production` (`VITE_SECRETSHAREAPI_URL`).
- **Ports:** both containers listen on 8080; the frontend runs as non-root `nginx-unprivileged`.
- **Branches:** work happens on `development` (or feature branches); `master` is the default branch, is protected and requires the "Unit tests" check. Merging into `master` triggers a new image build.

## How it works
1. User submits a secret → API stores it, returns a unique pickup URL
2. Recipient opens the pickup URL → secret is shown once, then deleted from the database
3. Unretrieved secrets are periodically cleaned up

## Local dev
```bash
# API
cd SecretShareApi/SecretShareApi
dotnet run

# Frontend
cd SecretShareFrontEnd
npm install
npm run dev
```
