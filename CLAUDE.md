# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A small Express (Node.js, CommonJS) REST API for users, the starter project for a Claude Code course.

## Commands

- `npm install`: install dependencies
- `npm run dev`: start the API on http://localhost:3000 with `node --watch` (set `PORT` to change it)
- `npm test`: run all tests with the built-in `node:test` runner
- `node --test tests/users.test.js`: run one test file
- `node --test --test-name-pattern="404"`: run only the tests whose names match
- `npm run lint`: ESLint (`eslint:recommended`)

CI (`.github/workflows/ci.yml`) runs `npm run lint`, then `npm test`, on Node 22. Both must pass.

## Conventions

- Use CommonJS (`require` / `module.exports`), not ES modules. ESLint is set to `sourceType: "script"`.
- Write tests with `node:test` and `node:assert`, and send requests with `supertest` against `app`. Do not add Jest or Mocha.
- Route handlers never touch data directly. They call functions exported from `db/store.js`.
- Send errors as `res.status(<code>).json({ error: "<message>" })`, and `return` early from validation failures.
- Route param IDs arrive as strings. Convert them with `Number(...)` before looking them up, because the store compares with `===`.

## Architecture

- `server.js` builds the Express app, mounts each router under its path (`/users`, `/health`) and exports `app`. It only calls `listen()` when run directly (`require.main === module`), so tests import `app` without opening a port. Keep that guard.
- `routes/`: one `express.Router()` per resource. A new resource gets a new file here and an `app.use(...)` line in `server.js`.
- `db/store.js`: an in-memory store standing in for a real database. Its state lives at module level, resets on restart, and is shared by every test in a run. Tests must not assume an exact user count or specific IDs.
- Config comes from environment variables (`.env.example` lists them). Only `PORT` is used today.
