---
trigger: always_on
description: Confirm destructive or paid Hostinger actions with the user before running them
---

# Confirm destructive Hostinger actions

Applies only to Hostinger MCP operations. Before any operation that `search` marks `destructive: true`, that spends money, or that writes something the user did not ask for by name, stop and get an explicit "yes" in the same turn. `readOnly: true` operations never need it.

Confirm these even inside a flow the user already approved: purchases and renewals, deleting websites, databases, WordPress installs or mailboxes, recreating a VPS, deploys and restores that overwrite what is live, `replace-*` calls that drop anything not sent, DNS and nameserver changes (`dns_records_update` overwrites by default; validate first with `dns_records_validate`), mailbox password changes and Mail API tokens.

Ask with: the action in one sentence, what breaks if it is wrong, how to undo it (for example the newest DNS or VPS snapshot), then "Proceed? (yes / no)". Confirm each destructive operation separately; never chain them.
