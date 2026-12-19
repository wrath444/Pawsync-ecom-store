# PawSync deployment

## Local setup

1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env`.
3. Replace `NEXTAUTH_SECRET` with a long random value.
4. Run:

```bash
npm install
npx prisma generate
npx prisma db push
npm run build
npm run start
```

## Hosting

Deploy the folder that contains `package.json`.

Set these environment variables on the host:

- `DATABASE_URL`
- `NEXTAUTH_URL` — the final public URL
- `NEXTAUTH_SECRET`

The included database uses SQLite. SQLite is suitable for local development or a
host with persistent disk. For serverless hosting, switch Prisma to a persistent
database such as Postgres before accepting real customer or order data.

The cinematic videos are streamed from their credited external sources, so the
host does not need to store the 4K footage.
