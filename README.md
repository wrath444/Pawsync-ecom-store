# PawSync — AI-Powered Pet Wellness (Next.js)

A premium landing page built with Next.js 16, React 19, Tailwind CSS v4, and Framer Motion.
Includes an advanced **liquid gooey cursor** and a **page-load reveal** transition.

## Requirements
- **Node.js 18.18+** (Node 20 recommended). Check with: `node -v`
- Download from https://nodejs.org if you don't have it.

## Run it locally

Open a terminal **in this folder** (the one containing `package.json`) and run:

```bash
npm install
npx prisma generate
npm run dev
```

Then open http://localhost:3000

Move your mouse to see the liquid gooey cursor. Press `Ctrl+C` to stop the server.

## Windows notes
- If PowerShell blocks npm with a "running scripts is disabled" error, either:
  - Use **Command Prompt** instead of PowerShell, or
  - Run once: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`
- The npm scripts are cross-platform (no `tee`/`cp`), so `npm run dev` works on Windows.

## Scripts
- `npm run dev` — start the dev server on port 3000
- `npm run build` — production build
- `npm run start` — run the production build on port 3000
- `npm run lint` — run ESLint

## Troubleshooting
| Problem | Fix |
|---|---|
| `'next' is not recognized` | Run `npm install` first, and make sure you're in the project folder |
| Prisma `PrismaClient` error | Run `npx prisma generate` |
| Port 3000 in use | `npx next dev -p 3001` then open http://localhost:3001 |
| Blank page / stale errors | Delete the `.next` folder, then `npm run dev` again |
