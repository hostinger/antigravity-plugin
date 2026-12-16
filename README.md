# Hostinger for Antigravity

Deploy, manage and monitor your Hostinger services directly from Google Antigravity.

Runs as a **remote MCP server**, so there is nothing to install on your machine: no
Node.js, no npm, no local server process.

## What's included

A single remote Hostinger MCP server at `https://mcp.hostinger.com`, covering:

| Service | Description |
|---|---|
| Websites | Deploy websites, manage hosting plans, SSH keys, build logs |
| Domains & DNS | Search, register, manage domain portfolio, DNS records and snapshots |
| Ecommerce | Online stores, product catalogs, ecommerce tools |
| Email Marketing | Contacts, contact groups, segments, profiles |
| Email | Mailboxes and email service management |
| WordPress | WordPress site management |
| Subscriptions & Payments | Subscriptions, payment methods, catalog, orders |
| VPS | Virtual servers, firewalls, snapshots, monitoring |

Plus seven **web hosting skills** for Shared, Cloud and Agency plans:

| Skill | Use for |
|---|---|
| `troubleshoot-website` | A site that is down, slow, erroring, insecure or failing to build: cause and fix |
| `connect-domain` | Attach a domain, point DNS without losing email records, install SSL |
| `deploy-to-hosting` | Deploy static sites, Node.js apps, PHP apps, WordPress plugins and themes; Git auto-deploy, environment variables, databases |
| `maintain-wordpress` | Updates and vulnerability checks across one or all WordPress sites |
| `audit-hosting` | Read-only review of the whole hosting account with a prioritised to-do list |
| `migrate-to-hosting` | Move a site from another host, tested before DNS moves |
| `edit-website-files` | Read, search and change a live site's files, and run commands on its server |

Five **VPS skills** for KVM plans:

| Skill | Use for |
|---|---|
| `deploy-to-vps` | Deploy a project to a VPS: SSH access, firewall, Docker Compose through the Docker Manager or a service behind nginx with Let's Encrypt, domain, verify |
| `troubleshoot-vps` | A server that is unreachable, down, slow, out of disk or running a broken service: cause and fix |
| `provision-vps` | Pick plan, location and template, buy only after confirmation, set up or reinstall, first SSH login |
| `secure-vps` | Firewall with only the ports in use, SSH keys instead of passwords, Monarx malware scanning, backup status |
| `audit-vps` | Read-only review of every VPS with a prioritised to-do list |

And `make-website-agent-ready`, which scans a live site for AI agent readiness and
fixes the failed checks in your codebase.

Two **rules** keep the agent safe and on track: one is always on and asks before any
destructive or paid action; the other loads only for Hostinger tasks and steers the agent
to the Hostinger MCP tools instead of shell scripts against the API.

The agent picks the right skill from your request; you can also run one as a slash
command, such as `/audit-vps`. The skills come from
[hostinger/mcp](https://github.com/hostinger/mcp) and are synced
into `skills/` with `node scripts/sync-skills.mjs`: change them upstream, not here.

## Installation

Install **Hostinger** from the Antigravity Marketplace, or from the CLI:

```bash
agy plugin install hostinger@antigravity-plugins-partners
```

To install the latest version straight from this repository:

```bash
git clone https://github.com/hostinger/antigravity-plugin.git
agy plugin install ./antigravity-plugin
```

## Authentication

Sign in through your browser once: open `/plugin`, expand **hostinger** under
**Installed** and choose **Sign in**. No API token needed.

## Examples

```
> Audit my VPS servers and tell me what needs attention
> Deploy this project to my Hostinger website
> Connect my domain to my Hostinger site and set up SSL
> List all my domains
> Show VPS server metrics for the last 24 hours
> Create an A record pointing example.com to 1.2.3.4
```

## How deployment works

The remote server can't read files off your machine, so deploys run in three
stages, all driven by the agent:

1. **Get a short-lived upload URL**: `hosting_files_generate-upload-url` (or
   `agency-hosting_files_generate-upload-url`) returns a URL plus `auth_key` /
   `rest_auth_key`.
2. **Upload the archive over TUS** with plain `curl`, authenticated with those keys.
3. **Trigger the deploy or build** with an MCP tool call referencing the uploaded
   file, such as `hosting_websites_deploy-static-site-archive` or
   `hosting_nodejs_start-build`.

> **Deployment requires an agent with terminal access**, since the upload step runs
> `curl`. Everything else (domains, DNS, VPS, WordPress management, email) works
> anywhere the plugin is available.

## Development

```bash
node scripts/sync-skills.mjs latest   # pull skills from the latest @hostinger/mcp release
agy plugin validate --strict .        # check the plugin the way Antigravity loads it
agy plugin install .                  # install your local copy
```

A daily `mcp-sync` workflow opens a PR when a new `@hostinger/mcp` release changes the skills.

## Terms

By using this plugin you agree to Hostinger's
[Terms of Service](https://www.hostinger.com/legal/universal-terms-of-service-agreement).
The plugin's code is released under the [MIT License](LICENSE).

## Links

- [Hostinger API Documentation](https://developers.hostinger.com)
- [Report Issues](https://github.com/hostinger/antigravity-plugin/issues)
