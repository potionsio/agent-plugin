# Potions plugin for Claude Code and Codex

Tell your coding agent "deploy this to potions" and it deploys your Elixir or Phoenix app to your own server with [Potions](https://potions.io). The agent checks your git state, pushes your commit, deploys that exact commit, waits for the result and tells you what happened. When a deploy fails it shows the step that failed and Potions' AI summary; when an environment variable is missing it names it and links you to the page where you add it. Your agent never sees a secret value.

The agent can also tell you whether a server has room for another app, create a server on your connected DigitalOcean or Hetzner account (it shows you the price and asks first), and ask to delete an app. Deleting an app always needs you: you get a link and confirm in Potions yourself. It can't delete servers: you do that from the server's page in Potions.

You need a Potions account with a server or a connected cloud account, and your code in a GitHub repository the Potions GitHub App can access. If Potions has no app for the repository yet, the agent offers to create one.

## Install

**Claude Code**

```
/plugin marketplace add potionsio/agent-plugin
/plugin install potions@potions
```

Or from your shell:

```
claude plugin marketplace add potionsio/agent-plugin
claude plugin install potions@potions
```

**Codex**

```
codex plugin marketplace add potionsio/agent-plugin
codex plugin add potions@potions
```

Then start a new Codex session. You can also install the plugin from `/plugins` in a session.

**Other agents** that read `SKILL.md` folders: copy [`plugins/potions/skills/deploy`](plugins/potions/skills/deploy) to `~/.claude/skills/potions-deploy` (Claude Code) or `~/.agents/skills/potions-deploy` (Codex user skills).

## Log in with the potions CLI (recommended)

With the [potions CLI](https://potions.io/docs/cli) installed, the agent uses it, and you log in through your browser instead of handling a token:

```
brew install potionsio/tap/potions
potions login
```

`potions setup agent` installs this plugin for Claude Code and the skill for Codex in one step. When the agent needs a login, it shows you a link and a code to approve in your browser.

## Or connect the Potions MCP server

`potions-mcp` connects Claude Code to Potions' hosted MCP server. Claude Code asks for an API token (Agent preset) when you enable it and keeps it in your system's credential store:

```
claude plugin install potions-mcp@potions
```

With the CLI installed, `potions setup agent --agent claude-code --mcp` connects it with your CLI login instead. Use one or the other. Other MCP clients: see [Use Potions over MCP](https://potions.io/docs/mcp-server).

## Or create a token

1. In Potions, open [API tokens](https://potions.io/account/api-tokens), choose **Agent** access and create a token. Potions shows it once.
2. Add it to your shell profile (for example `~/.zshrc`) and restart your agent:

   ```
   export POTIONS_TOKEN=pot_...
   ```

Never paste the token into a chat with your agent. The skill only ever uses it as `$POTIONS_TOKEN`, so the value stays out of your conversation.

In Codex, if your `shell_environment_policy` drops variables whose names contain `TOKEN`, allow `POTIONS_TOKEN`.

## Use

In your project, ask your agent to "deploy this to potions". In Claude Code you can also run `/potions:deploy`; in Codex, `$deploy` or `/skills`.

In Codex, expect a few approval prompts: its sandbox keeps commands off the network and out of `.git` unless you allow them, so Codex asks before each call to Potions, before committing and before `git push`. When it asks to check on a deploy, choose not to be asked again for that command, and it waits for the deploy without more prompts.

The agent asks before committing anything, asks before deploying a branch other than the one your app deploys, and never force-pushes. It can find your apps, create a new app (after asking you), deploy, roll back to the previous release, set config variables that aren't secret, have Potions generate random secrets, and read deployment results. When your app needs a secret, it gives you a link to add it in Potions, where it never sees the value. It can also check a server's room, create servers after you agree to the price, and ask you to confirm deleting an app. It can't delete servers or databases, delete an app without you, read any variable's value or write a secret, run commands on your servers, or edit build hooks: those stay in the dashboard.

## Docs

- [Deploy with your agent](https://potions.io/docs/deploy-with-your-agent)
- [API tokens](https://potions.io/docs/api-tokens)
- [API reference](https://potions.io/docs/api-reference)

## Releasing a new version

The plugin version is pinned, so installed copies update only when it changes. Bump `version` in both `plugins/potions/.claude-plugin/plugin.json` and `plugins/potions/plugin.json`, update the `User-Agent` version in `SKILL.md`, and add a `CHANGELOG.md` entry.

## License

MIT
