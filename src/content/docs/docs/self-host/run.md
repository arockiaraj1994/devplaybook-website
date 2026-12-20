---
title: Running the server
description: Docker the simple way, Docker Compose, running from source, and which ports end up where.
sidebar:
  order: 1
---

## Docker Compose

Build the v3 candidate from the checkout. The host publishes port 8420 on loopback and the container listens on port 3000.

```bash
git clone https://github.com/arockiaraj1994/dev-playbook.git
cd dev-playbook
docker compose up -d --build
curl -i http://127.0.0.1:8420/healthz
```

Use [Get started](/docs/get-started/) to connect an editor. Keep the backend private and follow [OAuth setup](/docs/self-host/auth/) before sharing it.

## Source and local data

For a local stdio client with Python 3.12 and uv installed, use this command.

```bash
uv run --locked --directory /absolute/path/to/dev-playbook/mcp server.py --stdio
```

A stdio process trusts its operator. Its database is separate from Docker's
named volume. To use the same documents as Docker, connect over HTTP.
To serve the dashboard and MCP directly from source, omit `--stdio`.


## Upgrading



1. Choose the authentication mode before upgrading. Record the previous image digest, checkout revision, config and volume.
   Stop writers. Make a consistent SQLite backup with the SQLite backup API or
   copy the entire stopped volume including sidecars. Protect the backup.
2. Restore into a separate test volume. Startup moves pre-v2 core documents
   and replaces plaintext token storage with verifiers. Existing tokens still
   authenticate. Save any tokens you need before upgrading or replace them.
   Check projects containing both old and new document paths manually.
3. Update old clients to pass the approved preview ID. Remove stale duplicate
   registrations only after confirming their ownership. Verify reads, login,
   creation, a second startup and rollback against the copy.
4. Rebuild using `docker compose up -d --build` from the desired revision,
   then verify the version header, document counts and tool list. For rollback
   stop writers, restore the original backup and use the prior image and
   configuration. Never downgrade a migrated volume in place.
