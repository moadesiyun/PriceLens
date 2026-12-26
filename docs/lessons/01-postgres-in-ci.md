# Lesson 1: A throwaway database in CI

_Reading time: about 5 minutes. Goes with the PR "Run migrations against Postgres in CI"._

## The problem

CI checked formatting, types and tests, but never touched a database. A broken migration
would pass CI and only fail later, on your laptop or in production.

Your laptop can't catch this reliably either. Its database already has tables and data, so
a migration can work there and still fail on an empty one.

## The approach

Every CI run now starts a brand-new Postgres, uses it, and deletes it. GitHub calls this a
**service container**. The run then does three things:

| Step               | What it proves                                     |
| ------------------ | -------------------------------------------------- |
| `migrate up`       | The schema can be built from nothing               |
| `migrate down`     | Every change can be undone, in the right order     |
| `migrate up` again | The undo left nothing behind that blocks a rebuild |

`down 999` means "undo up to 999 migrations", so it still covers all of them as you add more.

## Reading the change

**`.github/workflows/ci.yml`**

- `services: postgres:` starts the database next to the job, using the same major version (17)
  as your `docker-compose.yml`.
- The `--health-cmd` lines make CI wait until Postgres accepts connections. Without them, the
  first migration could run too early and fail at random.
- `DATABASE_URL` is where node-pg-migrate looks for the connection. The password is written in
  plain text because it only opens a database that exists for a few minutes and holds no real data.

**`apps/api/package.json`**

- `migrate` loads your `.env` file first. CI has no `.env`, so `migrate:ci` skips that step and
  reads `DATABASE_URL` from the environment.

## The principle

**Configuration comes from the environment, not the code.** The same migrations run on your
laptop, in CI and later on AWS. Only `DATABASE_URL` changes.

No design pattern is used here. This is setup, and a pattern would only add complexity.

## What we rejected

| Option                         | Why not                                                         |
| ------------------------------ | --------------------------------------------------------------- |
| Point CI at a shared database  | Leftover data from one run affects the next; needs real secrets |
| Use SQLite in CI               | Different SQL rules, so it wouldn't prove the Postgres schema   |
| Start docker-compose inside CI | Works, but needs an `.env` file and its own waiting logic       |

## What this doesn't catch

- Migrations that are slow or lose data on a full database. CI only has an empty one.
- Wrong but valid design, such as a column with the wrong type for the real data.

## Before you merge

Answer in your own words:

1. Why does CI run `up` twice?
2. Why is it safe to commit this password, but not the one in your `.env`?
3. If you removed the health check, why might CI pass sometimes and fail other times?
