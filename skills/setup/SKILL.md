---
name: setup
description: Use right after the Zenitya plugin is installed, or when someone asks what Zenitya is, whether their Zenitya connection works, or which team tools and skills they have. Checks the MCP connection and sign-in, handles the private beta, and summarises what the person's groups give them.
---

# Set up Zenitya

Zenitya serves an organization's custom tools and Agent Skills to every agent
through one MCP server, `zenitya`, at `https://api.zenitya.com/mcp`. What a
person sees depends on the groups they belong to in their organization.

## 1. Check the connection

Call `list_skills` on the `zenitya` server.

- **It answers:** the connection works. Go to step 3.
- **The server asks for sign-in, or the client shows it as needing
  authentication:** go to step 2.
- **It fails with `access_not_granted`, or sign-in ends on a waitlist page or
  a page saying the person needs to join an organization:** Zenitya is in
  private beta. Tell the person that an invitation from their team admits
  them, or that they can request access at https://zenitya.com/early-access.
  Stop here.

## 2. Sign in

Sign-in happens in the browser with Google, and only the person can complete
it. Tell them how for their client:

- **Claude Code:** run `/mcp`, choose **zenitya** and sign in.
- **Codex CLI:** run `codex mcp login zenitya`.
- **ChatGPT, Cursor, VS Code and others:** open the client's MCP or plugin
  settings and select **Authenticate** or **Connect** next to Zenitya.

They choose their organization and approve access. Then go back to step 1.

This sign-in connects the MCP client. For terminal commands, have the person
run `zya login` separately and check the selected organization with `zya whoami`.
The CLI's [access guide](https://zenitya.com/docs/access.md) explains when to
request additional scopes.

## 3. Show what they have

1. List the tools on the `zenitya` server. Tool names are
   `<project>_<tool>` or `<project>.<tool>`, depending on the client: group
   them by project.
2. From the `list_skills` result, name each skill with its description in a
   few words.
3. Summarise both in a short list, and suggest one or two questions the person
   could ask that use them.

If both lists are empty, check that the person chose the intended organization
and that it has deployed tools or skills granted to their groups. Owners and
admins can review those grants in the Zenitya app under **Groups** or with
`zya groups view <group-id> --json` using their personal CLI login.

## Next

If the person wants to build a tool or publish a skill for their team, use
the `build-tools` skill.

At the start of every later task, call `list_skills` and load the skills that
match it with `load_skill`. They describe how this organization works.
