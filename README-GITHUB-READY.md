# IBMS - GitHub Ready

This folder is a clean copy prepared for GitHub.

Included:
- apps/api backend source
- apps/web frontend source
- Prisma schema and migrations
- docs
- scripts
- Docker and deployment files
- package.json and package-lock.json
- .env.example and .env.production.example

Excluded intentionally:
- node_modules
- build/dist output
- local database/runtime/storage/logs
- .env and .env.production secrets
- desktop/system launcher files

Before pushing to GitHub:
1. Review the project name and README.md.
2. Make sure no real secrets are inside the repo.
3. Run:
   npm install
   npm run typecheck
   npm run test
   npm run build

GitHub commands:
   git init
   git add .
   git commit -m "Initial IBMS project"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
