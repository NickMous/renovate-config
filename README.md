# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for my repositories.

- `config:recommended` as the base
- minor and patch updates in one combined PR per repo (`group:allNonMajor`)
- every major update in its own PR, as do security fixes
- nothing under `.ddev/` (DDEV add-on files are generated)
- PHP runtime image updates in a PR of their own
- database majors (postgres, mariadb, mysql, mongo, ClickHouse) wait for approval in the Dependency Dashboard

Use it in a repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>NickMous/renovate-config"]
}
```

Renovate runs self-hosted (renovate-operator); a repo opts in with the `renovate` topic.
