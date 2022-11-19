## Getting Started

### Install Yarn

Install [Yarn](https://yarnpkg.com/) as the package manager. All npm commands should be using yarn and not npm. After installing Yarn, run yarn once at the root of the repository.

```
yarn
```

### Set up the .env file
1. Make a copy of `backend/.env.example` to `backend/.env`. This is the environment config that is used by the ClimbJios backend server.

```
cp backend/.env.example backend/.env
```

DATABASE_URL: You will need to have a PostgreSQL database already running and add in the password. You can use [Supabase](https://supabase.com/) to spin up a managed PostgreSQL database quickly if you don't want to bother with setting up local databases.
GITHUB_CLIENT_SECRET: Ping @yangshun) for the value.


2. Make a copy of `frontend/.env.example` to `frontend/.env`. This is the environment config that is used by the ClimbJios frontend app.

```
cp frontend/.env.example frontend/.env
```
