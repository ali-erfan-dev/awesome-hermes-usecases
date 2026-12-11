# Deploy apps with Floo via MCP

<!-- catalog-summary:start -->
[← Browse use cases](../README.md#interfaces--integrations) · **Interfaces & Integrations**

| At a glance | Details |
| --- | --- |
| **Outcome** | Hermes builds and runs a production web app on Floo through its remote MCP server. |
| **Requires** | Hermes with MCP support; Floo account and API key (or OAuth sign-in). |
| **Available** | Guide |
| **Validation** | Guide composed from the official Hermes MCP docs and Floo MCP docs linked below; not run end to end for this entry. |
<!-- catalog-summary:end -->

**Class:** Ecosystem integration · **Confidence:** Medium · **Demo status:** Docs + runbook; not executed for this catalog entry

## Pain Point

Hermes can write an internal tool, dashboard, or small web app in a session, but the result usually stops at local files. Putting it in production still means arranging hosting, a database, sign-in, scheduled jobs, file storage, and secrets somewhere else, then handing the agent credentials for each piece.

## What It Does

[Floo](https://getfloo.com) is a platform where agents build and run production web apps: hosting, managed Postgres, auth, scheduled jobs, and storage, managed through a remote MCP server. Connecting that server to Hermes gives the agent Floo's tools (40 at the time of writing) alongside its built-in tools, so a request like "build a team expense tracker and deploy it" can end with a running app instead of a folder of code. This is standard MCP, not a dedicated Hermes plugin: Hermes is the MCP client and Floo is the remote server.

## Setup

Add Floo as a remote MCP server. With OAuth sign-in:

```bash
hermes mcp add floo --url https://api.getfloo.com/mcp --auth oauth
```

Hermes connects, lists the tools Floo exposes, and lets you pick which ones the agent sees. Start a new session, or run `/reload mcp`, to load the server into a running session.

Alternatively, use a Floo API key. Put the key in `~/.hermes/.env` as `FLOO_KEY` and reference it from `~/.hermes/config.yaml` so the secret stays out of the config file:

```yaml
mcp_servers:
  floo:
    url: "https://api.getfloo.com/mcp"
    headers:
      Authorization: "Bearer ${FLOO_KEY}"
```

Hermes resolves `${VAR}` placeholders in a server's `url` and `headers` from the environment (including `~/.hermes/.env`) when it connects. Restart Hermes or run `/reload mcp` after editing the config, and check the connection with `hermes mcp test floo`.

## Prompts

```text
Use the Floo tools to build and deploy a small internal expense tracker:
a form to add an expense (date, amount, category, note), a table of
recent expenses stored in Postgres, and a monthly total by category.
Show me the deployed URL when it is live, and tell me before you
change anything that affects billing or who can sign in.
```

Follow-ups stay in the same conversation, for example asking Hermes to add a scheduled weekly summary job or to check the app's logs after a failed deploy.

## Skills Needed

- Hermes with built-in MCP support (no extra plugin)
- A Floo account, with either OAuth sign-in or a Floo API key in `FLOO_KEY`
- Network access from the Hermes host to `https://api.getfloo.com/mcp`

## Notes

- **Not an official Nous integration.** Floo is a third-party platform that works with Hermes because both speak MCP over Streamable HTTP.
- **Review the tool selection.** Floo's tools can create and modify real apps, databases, and scheduled jobs in your Floo account. Use the tool checklist in `hermes mcp add` (or `hermes mcp configure floo` later) to expose only what a given profile needs, and keep the API key scoped to the account you intend the agent to manage.
- **Evidence gap, stated plainly.** This page is composed from the two official docs sources below, which document each side of the connection; it is not a first-person deployment report, and the workflow was not run end to end for this entry.

## Sources

- Hermes MCP integration (remote HTTP servers, `hermes mcp add`, header auth): <https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp>
- Floo MCP server guide: <https://getfloo.com/docs/guides/mcp>
