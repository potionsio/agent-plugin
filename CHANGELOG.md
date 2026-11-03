# Changelog

## 0.2.0

- Creates the app in Potions when there isn't one yet, after asking: it reads the database and versions from your project, asks which server when you have several, and gives you GitHub's page when Potions can't see the repository.
- Handles missing environment variables before the build: it gives you a link to the pre-filled Environment page, sets config values you ask for, and can have Potions generate random secrets.
- Rolls back to the previous release when you ask.

## 0.1.0

- First release: the `deploy` skill finds your app in Potions by its GitHub repository, pushes and deploys the exact commit, waits for the result, and reports failures with the failed step, Potions' AI summary and any missing environment variables.
