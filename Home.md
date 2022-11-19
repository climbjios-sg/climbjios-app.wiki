## Getting Started

### Install Yarn

Install [Yarn](https://yarnpkg.com/) as the package manager. All npm commands should be using yarn and not npm.

After installing Yarn

1. Run yarn once at the `backend` directory.
2. Run yarn once at the `frontend` directory.

```sh
yarn
```

### Set up your Telegram Bot

You need your own Telegram Bot for the app login to work.

#### Create a bot with [BotFather](https://t.me/BotFather)

1. Send /newbot to create a new Telegram bot.
2. When asked, enter a name for the bot.
3. Give the Telegram bot a unique username.
4. Copy and save the Telegram bot's access token for later steps

### Set up the .env file

#### Backend

Make a copy of `backend/.env.example` to `backend/.env`. This is the environment config used by the ClimbJios backend server.

```sh
cp backend/.env.example backend/.env
```

[TODO - Where to get each variable, what is it for?]

```
# JWTs
ACCESS_TOKEN_SECRET=
ACCESS_TOKEN_EXPIRY=
REFRESH_TOKEN_SECRET=
REFRESH_TOKEN_EXPIRY=

# Google OAuth
OAUTH_GOOGLE_ID=
OAUTH_GOOGLE_SECRET=
OAUTH_GOOGLE_REDIRECT_URL=

# Telegram OAuth
OAUTH_TELEGRAM_BOT_TOKEN=

# Telegram Main Chat Group Id - For posts notifications
TELEGRAM_MAIN_CHAT_GROUP_ID=

# Telegram Alerts Bot (optional if alerts are not needed)
TELEGRAM_ALERTS_BOT_TOKEN=
TELEGRAM_ALERTS_CHAT_ID=

# Database
DATABASE_HOST=
DATABASE_PORT=
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_NAME=

# CLOUDFLARE
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_STREAM_API_TOKEN=

# AWS Keys for S3 bucket used in this application
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET_NAME=
AWS_REGION=

# CORS
CORS_ORIGIN=

# Port that backend runs on (optional - default 4000)
PORT=

# Port that cronjob service runs on (optional - default 4001)
CRONJOB_PORT=
```

#### Frontend

Make a copy of `frontend/.env.example` to `frontend/.env`. This is the environment config used by the ClimbJios frontend app.

```
cp frontend/.env.example frontend/.env
```

- `VITE_HOST_API_KEY`: Host key of backend. Should be `http://localhost:4000` in local dev.
- `VITE_DEBUG`: Will show debug messages iff true. Should be set `true` in local dev.
- `VITE_TELEGRAM_OAUTH_BOT_USERNAME`: Username of the bot you registered with BotFather. E.g. `climbjios_rz_bot`.

### Run the app locally

1. Start the Postgres server
2. In `backend` directory
   1. Run `yarn migrate` to run all database migrations
   2. Run `yarn seed` to add seed data
   3. Run `yarn start` to start server
3. In `frontend` directory, run `yarn start`
4. Setup ngrok tunneling
   1. Install ngrok and configure your ngrok auth token (instructions [here](https://dashboard.ngrok.com/get-started/setup))
   2. Run `ngrok http 3000` to start the tunnel (you will be exposing your local machine port to the internet at the given URL)
   3. On Telegram's @BotFather, run the `/setdomain` command. Select bot your created above, then paste the URL received when running step 2.
   4. Access your local machine deployment via the URL received in step 2. The Telegram login widget should appear as a button.

## Tech Stack

| Area              | Choice                                                             | What is it                                                                                              |
| ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Language          | [TypeScript](https://www.typescriptlang.org/)                      | Statically typed JavaScript                                                                             |
| View              | [React](https://reactjs.org)                                       | Most popular UI library                                                                                 |
| Backend Framework | [Nest.js](https://nestjs.com)                                      | A progressive Node.js framework for building efficient, reliable and scalable server-side applications. |
| Styling           | [Tailwind CSS](https://tailwindcss.com)                            | Rapidly build modern websites without ever leaving your HTML                                            |
| Data Fetching     | [ahooks useRequest](https://ahooks.js.org/hooks/use-request/index) | Powerful hooks library for data fetching                                                                |
| ORM               | [TypeORM](https://typeorm.io)                                      | A Typed ORM (Object Relation Mapping) library                                                           |
| SQL Query Builder | [Knex.js](https://knexjs.org)                                      | Build SQL queries for App logic and migrations                                                          |
| Database          | [PostgreSQL](https://www.postgresql.org/)                          | Popular open source relational database                                                                 |

## Development

### Source Control

- `main` is release branch and should remain stable at all times.
- Create feature branches for your in-progress features and using the format `<username>/my-feature` (doesn't have to be your GitHub username, just use something identifiable and be consistent about it).
- We use [Conventional Commits](https://www.conventionalcommits.org/) specification for commit messages:
  - E.g. `feat: my commit message`.
- Delete your branch after merging into `main`.
