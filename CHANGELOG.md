# Changelog

## 0.5.0

- Checks whether a server has room for another app: memory, disk and load over the last day, with a verdict (room, tight or full) and its reasons.
- Creates a server when you ask: it shows the regions, sizes and monthly prices of your DigitalOcean or Hetzner account, asks before anything is billed, and follows the setup. It can also add a server you bring.
- Asks to delete an app when you ask: it tells you what goes with it and gives you a link where you confirm in Potions. Nothing is deleted until you do. It can't delete servers; it points you to the server's page in Potions.
- `potions-mcp` 0.2.0: describes the new server tools and `delete_app`.

## 0.4.0

- Uses the Potions MCP server's tools when they're connected (find_app, deploy, wait_for_deployment, request_env), then the potions CLI, then curl.
- New `potions-mcp` plugin for Claude Code: connects the hosted Potions MCP server, with your API token kept in your system's credential store instead of `settings.json`.

## 0.3.0

- Uses the potions CLI when it's installed: you log in through your browser instead of setting a token, and the agent deploys, waits, reads logs, sets config values and rolls back with `potions` commands. The curl path stays for computers without the CLI.
- Waits on long deploys with one repeatable `potions status ID --wait` command, so it never starts a second deploy to keep waiting.
- Tells Potions (by name only) when it stops before deploying because there's no GitHub remote or the commit couldn't be pushed.

## 0.2.0

- Creates the app in Potions when there isn't one yet, after asking: it reads the database and versions from your project, asks which server when you have several, and gives you GitHub's page when Potions can't see the repository.
- Handles missing environment variables before the build: it gives you a link to the pre-filled Environment page, sets config values you ask for, and can have Potions generate random secrets.
- Rolls back to the previous release when you ask.

## 0.1.0

- First release: the `deploy` skill finds your app in Potions by its GitHub repository, pushes and deploys the exact commit, waits for the result, and reports failures with the failed step, Potions' AI summary and any missing environment variables.
