# Friends of Claude — backend

REST API for the Friends of Claude community site, written in TypeScript on Express. It covers account sign-up with admin approval, email activation, sign-in, password reset, invitations and admin role management. Writes and emails go through Redis-backed queues, and translations for API messages are kept in `i18n/`.

Development stopped in July 2023; the default branch is `develop`.

## Features

- Sign-up (optionally with an invitation token), sign-in with request throttling, sign-out
- Account activation by email, with resend
- Forgot-password and reset-password flow
- Admin approval or rejection of new accounts, and lists of pending and approved accounts
- User invitations sent by admins
- Super-admin endpoints to grant and revoke the admin role
- Roles: `USER`, `CONTRIBUTOR`, `ADMIN`, `SUPER_ADMIN`
- Background jobs for database writes and emails (Bull / BullMQ), with a Bull Board dashboard at `/queues`
- Redis cache for users and a Socket.IO server with the Redis adapter
- Transactional emails from EJS templates, sent through Nodemailer or SendGrid
- Request validation with Joi, error reporting to Sentry, image upload to Cloudinary
- API messages translated into English, German, French and Italian

## Tech stack

- Node.js, TypeScript, Express
- MongoDB with Mongoose
- PostgreSQL with Prisma (schema, migrations and seed in `prisma/`)
- Redis, Bull / BullMQ, Socket.IO
- Jest, ESLint, Prettier

## Getting started

You need Node.js, MongoDB, Redis and PostgreSQL running.

```bash
npm install
npx prisma migrate dev     # create the PostgreSQL schema
npx prisma db seed         # optional seed data
npm run dev                # nodemon + ts-node, logs piped through bunyan
```

For a production build:

```bash
npm run build
npm start
```

### Environment variables

Create a `.env` file in the project root:

| Variable | Purpose |
|---|---|
| `NODE_ENV` | `development`, `test` or `production` |
| `SERVER_PORT` | Port the HTTP server listens on |
| `CLIENT_URL` | Front-end origin, used for CORS and links in emails |
| `DATABASE_URL` | MongoDB connection string |
| `DATABASE_URL2` | PostgreSQL connection string used by Prisma |
| `REDIS_HOST` | Redis connection URL |
| `JWT_TOKEN` | Secret for signing JSON Web Tokens |
| `SECRET_KEY_ONE`, `SECRET_KEY_TWO` | Keys for the session cookie |
| `SENDER_EMAIL`, `SENDER_EMAIL_PASSWORD` | SMTP account for Nodemailer |
| `SENDGRID_API_KEY`, `SENDGRID_SENDER` | SendGrid credentials |
| `CLOUDINARY_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary credentials |

## API

All routes are under `/api/v1`.

| Method | Path | Access |
|---|---|---|
| POST | `/signup/:invitationToken?` | signed out |
| POST | `/signin` | public, throttled |
| GET | `/signout` | public |
| POST | `/activate-account/:uId/:token` | signed out |
| POST | `/resend-account-activation` | signed out |
| POST | `/forgot-password` | public |
| POST | `/reset-password/:uId/:token` | public |
| GET | `/current-user` | signed in |
| POST | `/invite-user` | admin |
| GET | `/get-account-creation-request-list` | admin |
| GET | `/get-approved-acounts-list` | admin |
| POST | `/approve-account-creation` | admin |
| POST | `/disapprove-account-creation` | admin |
| POST | `/set-admin` | super admin |
| POST | `/un-set-admin` | super admin |

## Scripts

```bash
npm test               # Jest
npm run lint:check     # ESLint
npm run lint:fix
npm run prettier:check
npm run prettier:fix
```

## Project structure

```
src/
├── app.ts, setupServer.ts, setupDatabase.ts, routes.ts, config.ts
├── features/
│   ├── auth/          # controllers, routes, Joi schemes, models
│   ├── invitations/
│   └── user/
└── shared/
    ├── globals/       # auth middleware, error handler, helpers
    ├── services/      # db, redis cache, queues, email templates
    └── workers/       # queue workers and jobs
prisma/                # schema, migrations, seed
i18n/                  # en, de, fr, it
```

## Notes

A local patch that was needed in `node_modules/http-deceiver/lib/deceiver.js` on newer Node.js versions, where `process.binding('http_parser')` is deprecated:

```js

notes:
upodated node module because deprcation
/* var HTTPParser;

var methods; */

var { methods, HTTPParser } = require("_http_common");
D:\friends-of-claude\friends-of-claude-backend\node_modules\http-deceiver\lib\deceiver.js

 /*  HTTPParser = process.binding('http_parser').HTTPParser;
  methods = HTTPParser.methods; */
```

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE).
