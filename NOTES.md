# Notes

## CLAUDE.md: what's in, what's out

**In:** a one-line description, the commands I run most (`dev`, `test`, `lint`, and how to run one test file or one test by name), five conventions and a short architecture section. I kept facts Claude would otherwise get wrong or have to look up across several files. The project uses CommonJS, not ES modules, and `node:test` with `supertest`, not Jest. Routes go through `db/store.js`. Route IDs have to be converted with `Number(...)` before lookup. The `require.main === module` guard in `server.js` lets tests import `app` without opening a port. The in-memory store keeps its state for the whole test run, so tests can't rely on fixed IDs or user counts.

**Out:** a file-by-file listing, since Claude can read the tree itself. I also left out generic advice ("write clean code"), course instructions from the README, and anything secret. `.env` values never belong in a committed file. Every line should change what Claude does. A line that doesn't is just noise in its context.

## Permission rules

- **Allow:** `npm test`, `npm run lint`, `node --test`, and read-only git (`status`, `diff`, `log`). These are safe and run constantly, so prompting for them only slows things down.
- **Ask:** `git push` and `npm install`. A push is visible to others and hard to undo. An install changes `package-lock.json` and pulls in third-party code. I want to see both every time.
- **Deny:** reading or editing `.env`, `git push --force` / `-f`, and `git reset --hard`.

**Without the deny rules:** Claude could read `.env` while debugging config, and real secrets would end up in the conversation and possibly in a commit or log. A force-push could overwrite teammates' work on the remote. `git reset --hard` would silently throw away uncommitted changes. Neither git command can be undone easily.

**Known limits:** rules match by command prefix, so `git push origin main --force` isn't caught by the force-push deny rule. It still hits the `git push` ask rule, so I'd see it before it ran. Also, `Read(./.env)` blocks the Read tool but not every shell command that could print the file.

## `.gitignore` fix

Every line after `node_modules/` started with spaces, and git treats leading spaces as part of the pattern. So `.env` and `.claude/settings.local.json` weren't ignored, which `git check-ignore` confirmed. I removed the spaces. This is the only change outside the three files this task asks for, and without it secrets could end up in a commit.

## Verification

- [ ] `/memory` shows `./CLAUDE.md` loaded. *(Run it, then confirm.)*
- [ ] `/permissions` lists the allow, ask and deny rules above. *(Run it, then confirm.)*
- [ ] "How do I run the tests here?" is answered from `CLAUDE.md` without extra explanation.
