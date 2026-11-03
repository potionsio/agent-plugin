---
name: deploy
description: Deploy this project to Potions (potions.io), which builds Elixir and Phoenix apps from GitHub and runs them on the user's own servers. Use when the user asks to deploy, ship, release or redeploy to Potions, to check on a Potions deploy, or to find out why one failed.
allowed-tools: Bash(git status *) Bash(git rev-parse *) Bash(git remote *) Bash(git branch *) Bash(git log *)
---

# Deploy to Potions

Potions deploys from GitHub. It builds a release from one exact commit and switches the user's server to it with no downtime. You deploy by making sure the commit is on GitHub, asking the Potions API to deploy that SHA, and waiting for the result. The API cannot delete anything, cannot read or write secret values, and cannot run commands on servers.

## Rules

Follow these every time. If the user asks you to break one, explain why and point them to the Potions dashboard instead.

1. Use the token only as `$POTIONS_TOKEN` inside a command, as in `-H "Authorization: Bearer $POTIONS_TOKEN"`, so its value never appears in this conversation. Never echo or print it, never run `env`, `printenv`, `set`, `export -p` or `curl -v`, and never write it to a file.
2. Never ask the user to paste a token, password, API key or any other secret into this chat. Secret values are typed by the user into the Potions dashboard.
3. Never open, read, search or commit `.env` files or other files that hold secrets.
4. Never run `mix phx.gen.secret` and never invent secret values. Potions sets `SECRET_KEY_BASE`, `PHX_HOST`, `PHX_SERVER` and `PORT` for every app, and `DATABASE_URL` (or `DATABASE_PATH` for SQLite) when the app has a Potions database.
5. Ask before you commit. Stage files by name, never with `git add -A` or `git add .`. Never force-push and never rewrite history.
6. Deploy the commit the user means: the HEAD of their current branch, once it is pushed.

## How to call the API

- Base URL: `${POTIONS_URL:-https://potions.io}/api/v1`. `POTIONS_URL` is only set when the user deploys to a Potions staging server.
- Send `-H "Authorization: Bearer $POTIONS_TOKEN"` and `-H "User-Agent: potions-skill/0.1.0"` on every request, and add `-w '\nHTTP %{http_code}\n'` so you can see the status code.
- Errors look like `{"error": {"code": "...", "message": "...", "next": "...", "url": "...", "details": {...}}}`. Show the user `message` and `url`, and do what `next` says.
- On `429 rate_limited`, wait as many seconds as `next` says, then retry. If a request times out or the connection drops, retry it once.

## Step 1: check the token

```bash
if [ -n "$POTIONS_TOKEN" ]; then echo "POTIONS_TOKEN is set"; else echo "POTIONS_TOKEN is not set"; fi
```

If it is not set, stop and tell the user:

> To deploy from here, create an API token in Potions at https://potions.io/account/api-tokens (choose the Agent access), then add `export POTIONS_TOKEN=...` to your shell profile yourself and restart this session. Please don't paste the token into this chat.

If it is set, check that it works:

```bash
curl -sS --max-time 20 \
  -H "Authorization: Bearer $POTIONS_TOKEN" -H "User-Agent: potions-skill/0.1.0" \
  -w '\nHTTP %{http_code}\n' \
  "${POTIONS_URL:-https://potions.io}/api/v1/me"
```

On 401, show the error's `message` and `url` and stop: the token is wrong, revoked or expired, and the user must create a new one. On 200, note `abilities`: deploying needs `deploy`.

## Step 2: check the code

```bash
git status --porcelain=v1 --branch
git rev-parse --abbrev-ref HEAD
git remote get-url origin
git rev-parse --show-prefix
```

- **Uncommitted changes:** list them and ask whether to commit them first and with what message. If the user says yes, stage the files by name and commit. If they say no, tell them the deploy will use the last commit and won't include those changes. If a file that looks secret (`.env`, `*.pem`, `*.key`, `credentials*`) is untracked, never stage it, and suggest adding it to `.gitignore`.
- **No `origin` remote:** Potions deploys from GitHub, so this has to exist first. If `gh auth status` succeeds, offer to run `gh repo create <name> --private --source=. --remote=origin --push`, and run it only if the user agrees. Then tell the user that before Potions can deploy it they need to give the Potions GitHub App access to the new repository (Potions, Account, Manage repos) and create the app in the Potions dashboard. Stop here.
- **Remote is not on github.com:** stop and explain that Potions deploys from GitHub repositories only.
- **Repository:** turn the remote into `owner/name` (`git@github.com:owner/name.git`, `https://github.com/owner/name.git` and `ssh://git@github.com/owner/name.git` all give `owner/name`).
- **Root directory:** if `mix.exs` is in the current directory, the root directory is the output of `git rev-parse --show-prefix` without the trailing slash (empty at the repository root). If there is no `mix.exs` here, ask the user which directory holds the Phoenix app.

## Step 3: find the app in Potions

Pass the root directory from Step 2 as `root_dir`. Empty means the repository root.

```bash
curl -sS --max-time 20 -G \
  -H "Authorization: Bearer $POTIONS_TOKEN" -H "User-Agent: potions-skill/0.1.0" \
  --data-urlencode "repo=OWNER/NAME" --data-urlencode "root_dir=ROOT_DIR" \
  -w '\nHTTP %{http_code}\n' \
  "${POTIONS_URL:-https://potions.io}/api/v1/apps"
```

- **`"data": []`:** no app deploys this repository from this directory yet. Tell the user to create it in the dashboard, then ask you again: "Open https://potions.io/dashboard, add an app on one of your servers, and pick OWNER/NAME as its repository." Stop.
- **One app:** use its `id`. Remember `name`, `branch`, `url` and `dashboard_url`.
- **409 `app_ambiguous`:** show `details.candidates` (name, branch, server, url) and ask which one to deploy. Remember the choice for the rest of this conversation.

## Step 4: check the branch and push

- If the current branch differs from the app's `branch`, ask: "The Potions app NAME deploys `APP_BRANCH`, and you're on `CURRENT_BRANCH`. Deploy this branch's latest commit to NAME anyway?" Continue only if the user says yes.
- Make sure the commit is on GitHub. If the branch has no upstream or is ahead, run `git push origin HEAD` (or `git push -u origin HEAD` when there is no upstream). If the push is rejected, stop and show the error; never force-push.
- Get the SHA to deploy: `git rev-parse HEAD`. It is 40 lowercase characters; send it exactly as printed.

## Step 5: deploy that exact commit

Use `SHA-1` (the full SHA, a hyphen and 1) as the idempotency key for the first deploy of a commit, `SHA-2` for a deliberate redeploy of the same commit, and so on. If the request fails before you get an answer, retry once with the same key: Potions answers the retry with the first response instead of deploying twice.

```bash
curl -sS --max-time 30 -X POST \
  -H "Authorization: Bearer $POTIONS_TOKEN" -H "User-Agent: potions-skill/0.1.0" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: SHA-1" \
  -d '{"sha": "SHA", "branch": "CURRENT_BRANCH"}' \
  -w '\nHTTP %{http_code}\n' \
  "${POTIONS_URL:-https://potions.io}/api/v1/apps/APP_ID/deployments"
```

- **201:** a new deployment. **200 with `"deduplicated": true` in `meta`:** this commit was already deploying (often because the push started it); follow that one.
- **422 `commit_not_found`:** GitHub doesn't have the commit yet. Wait 5 seconds and retry once with the same key; if it still fails, check that the push worked.
- **422 `repo_not_accessible`:** the Potions GitHub App can't see the repository. Show `message` and `url` and stop.
- **402 `subscription_inactive`:** show `message` and `url` and stop.
- **403 `insufficient_ability`:** the token can't deploy. Show `message` and `url` and stop.
- **404 `not_found`:** the token can't see this app (it may be limited to another app). Show `message` and stop.
- **409 `idempotency_key_in_use`:** the first attempt is still being processed. Wait 5 seconds and retry with the same key.
- **422 `validation_failed`:** show `message`; fix the request if it is your mistake.

## Step 6: wait for the result

```bash
curl -sS --max-time 70 \
  -H "Authorization: Bearer $POTIONS_TOKEN" -H "User-Agent: potions-skill/0.1.0" \
  -w '\nHTTP %{http_code}\n' \
  "${POTIONS_URL:-https://potions.io}/api/v1/deployments/DEPLOYMENT_ID?wait=50"
```

Each call returns within about 50 seconds with the current deployment. Repeat the same command, unchanged, while `status` is `queued` or `building`: some agents ask the user to approve every new command, and an identical command can be approved once for the whole deploy. Tell the user one short line when `phase` changes (for example "Compiling", "Running migrations", "Health check"). A build usually takes 2 to 10 minutes; if it is still running after 25 minutes, give the user `urls.dashboard` and stop waiting. Keep `wait=50`; only if a call is cut off before it returns, switch to `wait=20` and `--max-time 40` for the rest of this deploy.

## Step 7: report

**`succeeded`:** "Deployed SHORT_SHA to APP_NAME: URLS_APP". Include `urls.dashboard`.

**`failed` with a non-empty `missing_env_vars`:** the app needs environment variables it doesn't have. Say:

> The deploy stopped because APP_NAME needs these environment variables: NAMES.
> Add them in Potions, where only you will see the values: URLS_ENV
> Tell me when they're saved and I'll deploy again.

Then wait for the user. Never ask for the values. When they say they're done, fetch the failed deployment again without `wait`. If `missing_env_vars` is now empty, deploy the same SHA again (Step 5 with the next idempotency key) and wait (Step 6). If some names are still listed, tell the user which.

**`failed` for another reason:** show `failed_phase`, `error`, the `failure_summary` and the last 15 lines of `log_tail`, then explain the likely cause in a sentence or two. Propose a fix. Change code only if the user agrees; then commit (ask first), push, and deploy again. Phases mean:

| Phase | Usually means |
|---|---|
| `database` | The app's database never finished setting up; send the user to the app's Database tab |
| `preflight` | A cluster server was unreachable; nothing was built |
| `prepare`, `fetch_source` | Build setup or clone failed; check repository access and the SHA |
| `pre_build_hook`, `post_build_hook`, `pre_deploy_hook`, `post_deploy_hook` | The app's own hook command failed (edit it in the dashboard) |
| `deps` | `mix deps.get` failed: private dependencies or `mix.lock` |
| `compile` | `MIX_ENV=prod mix compile` failed; reproduce it locally |
| `assets` | `mix assets.deploy` failed |
| `release` | `mix release` failed |
| `upload`, `start_worker`, `finalize` | Shipping to the server failed; often disk space or SSH; retry once |
| `migrate` | A migration failed, or a variable read in `config/runtime.exs` is missing |
| `start`, `health_check` | The release crashed on boot, or the health check path didn't return 2xx or 3xx |
| `switch_traffic` | The new release was healthy but traffic didn't switch; the previous release is still serving |

**`rolled_back`:** this deployment succeeded earlier and was later rolled back in the dashboard.

## Other requests

- "Is my deploy done?" or "What's deployed?": find the app (Step 3), then fetch `/api/v1/apps/APP_ID` and report `latest_deployment`.
- Creating apps, changing environment variables, rolling back, deleting anything or opening a console: this skill can't do these. Give the user the app's `dashboard_url`.
