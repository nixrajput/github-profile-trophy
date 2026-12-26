# AI agent guidelines

## Project

**github-profile-trophy** is a service that draws trophy cards as SVG from the public GitHub data of a user. It runs on Deno and Vercel, at https://github-profile-trophy.nixrajput.com. The profile README of nixrajput shows its cards.

Most of the code is by ryo-ma and other contributors of [ryo-ma/github-profile-trophy](https://github.com/ryo-ma/github-profile-trophy). Change as little of it as possible, so that a sync with the original stays easy.

## Rules

1. Keep every license text, copyright line and credit to the original authors, in `LICENSE`, the README and the code.
2. A merge into `master` deploys to production. A broken deploy breaks the profile page.
3. A card must look the same after an update. If a change is not meant to change the cards, compare the SVG text from before and after.
4. In `api/index.ts` and every file it imports, import remote modules by their full `https://deno.land/...` URL. The Vercel runtime does not read the import map in `deno.json`, and `jsr:` imports fail there. The build stays green, and the function fails at its first request.
5. `deps.ts` keeps `redis` at v0.32.4 for the same reason. Newer versions import from `jsr:`.
6. Errors, the landing page and the whitelist refusal have a cache time of 5 minutes. Cards have 24 hours. Never give an error the long cache time.
7. Never write a token into a log or an error message. `src/Services/request.ts` removes it from request errors.
8. Never call GitHub's API or Redis in a test. Use the mocks in `src/Services/__mocks__/`.

## Versions of Deno

- Vercel: the runtime `vercel-deno` in `vercel.json` decides. Version 3.2.0 uses Deno 1.44.4.
- CI and `action.yml` read `.dvmrc`. It must name the Deno version of the Vercel runtime.
- The `Dockerfile` is only for people who run the service themselves. It has a newer Deno.

## Checks

```bash
deno fmt --check
deno task test
deno task lint
```

CI runs all three. `deno task lint` reports 4 old findings and does not fail CI. Do not add new ones.

## CI

- The job `build` in `.github/workflows/ci.yml` is the required check. Do not rename it.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout.
- Never use `pull_request_target`.
- Dependabot does not see the URL imports in `deps.ts` and `api/index.ts`, or the runtime in `vercel.json`. Update them by hand.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- This repo has no version, no changelog and no releases.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
