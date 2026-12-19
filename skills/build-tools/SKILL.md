---
name: build-tools
description: Use when someone wants to build, change or deploy a Zenitya tool, publish a skill for their team, or turn a repeated workflow into a tool every agent in their organization can call. Covers the zya CLI, the @zenitya/sdk, local runs, deploys, secrets and granting tools to groups.
---

# Build and share Zenitya tools

A Zenitya tool is a TypeScript function written with `@zenitya/sdk` and
deployed with the `zya` CLI. A skill is a `SKILL.md` folder in the same
project. After a deploy, an owner or admin grants them to groups, and every
agent connected to the organization's MCP endpoint can use them.

Read https://zenitya.com/docs/agents.md for the current workflow. If the
website is unavailable, use `zya docs agents`. For the installed version's
commands and examples, use the built-in reference.

```sh
zya docs deploy      # source preview, Bun workspaces and builds
zya docs tools       # writing tools
zya docs skills      # publishing skills
zya docs cli         # every command and option
```

Use the latest CLI. Run `zya update --check` to check and `zya update` to update.
The access guide at https://zenitya.com/docs/access.md covers login scopes
and group grants.

## Before you start

1. `zya --version`. If it fails, install the CLI with
   `curl -fsSL https://zenitya.dev/install.sh | sh` and use
   `~/.zenitya/bin/zya` until a new shell picks up the PATH.
2. Before a remote operation, run `zya whoami --json` and verify the identity,
   organization and scopes. A person completes Google sign-in in their browser.
   Ask them for `zya login` for browsing or calling granted tools. An owner or
   admin uses `zya login --scope deploy` for deploys and build inspection,
   `configure` for secret writes, and `service_accounts` for account and key
   management. Combine scopes with commas, such as `deploy,configure`.
3. If anything fails with `error[ACCESS_NOT_GRANTED]`, Zenitya is in private
   beta. Send the person to https://zenitya.com/early-access and stop.

## The loop

1. Ask which workflow to turn into a tool. Start with the smallest useful
   version and say what it will do before writing it.
2. Create a project, or work in the existing one (it has a `zenitya.json`):

   ```sh
   zya projects new my-tools && cd my-tools && bun install
   ```

   For a new Bun monorepo (CLI 0.16.0 or later), use
   `zya projects new my-tools --monorepo`, then
   `cd my-tools && bun install && cd apps/zenitya`. In an existing workspace,
   keep the root `bun.lock` and work from the app containing `zenitya.json`.
   Declare shared packages as runtime dependencies with `workspace:*`.

3. Write the tool in `src/index.ts`. Its `description` and the schema's
   `.describe()` text are what other agents choose by: say what it does, when
   to use it and what it returns. Return small, aggregated results.
4. Check and run it locally until the result is right, and show the result:

   ```sh
   bun check
   zya tools exec <tool> --local --data '{"...": "..."}'
   ```

5. Preview with `zya projects deploy --dry-run --json` (CLI 0.16.0 or later).
   Check `workspacePackages`, `included` and `excluded` for unexpected files,
   including files in shared packages. The preview runs locally without a login.
   Confirm the deployment is authorized and check the `deploy` scope before running:

   ```sh
   zya projects deploy --json
   ```

6. Check whether the person's groups grant the tool with `zya tools list --json`.
   Owners and admins can grant tools and skills in the app under **Groups** or
   with `zya groups tools set` and `zya groups skills set`. For an authorized
   grant change, inspect `zya groups view <group-id> --json` first. The `set`
   command replaces the whole list for that kind of grant. Then call the
   granted tool with `zya tools exec <tool> --data '{...}'`.

## Skills for the team

Put each skill in `skills/<name>/SKILL.md` beside the app’s `zenitya.json`, with `name` and
`description` frontmatter. Refer to tools by their full name,
`<project>.<tool>`. `zya projects deploy` publishes skills with the tools, and they are
granted to groups the same way. A project with only skills sets
`"skillsOnly": true` in `zenitya.json`. Details: `zya docs skills`.

## Rules

- Never put a secret in source, on the command line or in this chat. Give the
  person `zya secrets set NAME --stdin` to run themselves. A personal login
  needs `configure` to set the value.
- Deployed tools have no internet access unless the project sets
  `"network": { "allowEgress": true }` in `zenitya.json`. See
  `zya docs config`.
- Ask before calling a deployed tool that changes data.
- Errors print `error[CODE]: ...`. Follow the hint if present and consult
  `zya docs agents` for common errors.
