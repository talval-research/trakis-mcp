# Trakis MCP servers

Two remote [MCP](https://modelcontextprotocol.io) servers from [Trakis](https://trakis.io), the SEO audit that counts each problem once, with the pages it covers. There is nothing to install or run: you add an address to your assistant.

| Server | Address | Needs | Registry name |
|---|---|---|---|
| SEO checks | `https://trakis.io/mcp` | nothing: no account, no key | `io.trakis/seo-checks` |
| Site audits | `https://trakis.io/mcp/account` | a free Trakis account, signed in with OAuth | `io.trakis/site-audits` |

Nothing they do changes a site or an account. The instant check reads the site the way a search engine does, so it is marked as reaching the open web; every other tool is marked read-only.

This repository holds the documentation, the registry files and a [Claude Code plugin](#claude-code-plugin) with both servers and six skills. The servers' own code is not in it.

## SEO checks: no account

Ask your assistant to check any public site, or what any Trakis check means and how to fix it. The explanations come from the same reference as [trakis.io/rules](https://trakis.io/rules).

| Tool | What it does |
|---|---|
| `check_site` | A free instant check of any public site: Trakis reads its first pages, grades them out of 100, counts each problem once with the pages it is on, and says which AI assistants' bots robots.txt keeps out. Takes about a minute; returns a `check_id`. |
| `get_check_result` | The result of that check: the grade, the problems with the pages each covers and a link to its fix, and the AI bots blocked. While the check runs, it waits a little and says to call again. |
| `search_checks` | Finds checks by a word or a problem when you don't know the check's code. Returns up to 10, best matches first. |
| `explain_check` | The full explanation of one check: what it looks at, why it matters, where the problem usually comes from, how to fix it, and how to verify it without Trakis. |
| `list_checks` | Every check an audit runs, optionally one category or one severity, with a link to each explanation. |

Things to ask:

- "Check example.com with Trakis."
- "What does CRAWL-008 mean and how do I fix it?"
- "Which Trakis checks are about canonical tags?"
- "List the critical checks."

## Site audits: your account

The second address reads your own Trakis account. Your assistant sends you to trakis.io to sign in, shows you where the access goes, and asks you to allow it. You can disconnect it at any time in Settings, under Connected apps. It has the five tools above, plus:

| Tool | What it does |
|---|---|
| `list_sites` | Your sites, with the grade and date of each one's last audit and how many critical problems it has. |
| `get_site_health` | One site's last audit: the grade and how it moved, the scores by category, and the problems to fix first, each counted once with the pages it covers. |
| `explain_finding` | The exact fix for one problem on one of your sites: the evidence, the steps, and ready-to-paste code with the site's own addresses. |
| `get_site_changes` | What changed since the audit before: problems fixed and new, and the pages' own changes. |
| `get_link_opportunities` | Internal links worth adding: pages whose own text names another page without linking to it, with the exact words to link. |
| `get_opportunities` | What is worth doing next, from the last audit and the site's own Search Console. |
| `get_search_positions` | Where the site shows up in Google, from its own Search Console, week by week. |

An audit is run from your account at [trakis.io](https://trakis.io/free-seo-audit), not through the servers.

## Add it

The examples use the public address. For your own sites, use `https://trakis.io/mcp/account` the same way.

### Claude (claude.ai and the desktop app)

Settings → Connectors → Add custom connector. Name it Trakis and paste the address.

### Claude Code

Install the plugin below, or add a server on its own:

```sh
claude mcp add --transport http trakis https://trakis.io/mcp
```

### ChatGPT

ChatGPT takes remote MCP servers in developer mode (Settings → Apps & Connectors → Advanced), on the plans that offer it. Then create a connector with the address. OpenAI has moved this menu before; if it isn't there, its help pages say where it went.

### Cursor

In `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "trakis": { "url": "https://trakis.io/mcp" }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "trakis": { "type": "http", "url": "https://trakis.io/mcp" }
  }
}
```

### Anything else

Any client that takes a remote MCP server by URL (Streamable HTTP) works with the same address.

## Claude Code plugin

This repository is also a Claude Code plugin marketplace with one plugin, `trakis`. It brings both servers and six skills that put their tools to work. In Claude Code:

```
/plugin marketplace add talval-research/trakis-mcp
/plugin install trakis@trakis-mcp
```

Or from a shell:

```sh
claude plugin marketplace add talval-research/trakis-mcp
claude plugin install trakis@trakis-mcp
```

| Skill | What it does | Needs |
|---|---|---|
| `/trakis:check-site` | Checks any public site and reports the grade and the problems to fix first. | nothing |
| `/trakis:fix-finding` | Explains a check or a problem and how to fix it; on your own site, the exact fix, which it can make in the project's code once you agree. | nothing; your account for the exact fix |
| `/trakis:site-health` | Your sites' last audits: grade, how it moved, the problems to fix first. | your account |
| `/trakis:content-gaps` | What to do next from the audit and Search Console, starting with the searches you show up for that no page is titled for. | your account, Search Console connected in Trakis |
| `/trakis:what-changed` | What changed between your last two audits, what may be unintended first. | your account |
| `/trakis:internal-links` | Internal links worth adding, with the exact words to link; it can add them in the project's code once you agree. | your account |

Claude also picks a skill on its own when your question fits it. The skills that need your account use the `site-audits` server: run `/mcp`, choose `plugin:trakis:site-audits` and sign in at trakis.io. The skills never change anything without asking: a fix in your code is shown first and written only after you agree.

## Registry files

[`server.json/seo-checks.json`](server.json/seo-checks.json) and [`server.json/site-audits.json`](server.json/site-audits.json) are the entries published in the [official MCP registry](https://registry.modelcontextprotocol.io).

## Privacy and contact

On the public address: for an instant check, the address of the site checked and its result, for 30 days, and the network the request came from, as a fingerprint mixed with the day that cannot be turned back into an address, for one day, to count the limits. Nothing else about you or the conversation. On the account address, the name the assistant registered under and when you connected it are kept. The access itself is kept only as a fingerprint that cannot be turned back into a key. The full policy is at [trakis.io/privacy](https://trakis.io/privacy).

Questions or problems: [hello@trakis.io](mailto:hello@trakis.io), or open an issue here.
