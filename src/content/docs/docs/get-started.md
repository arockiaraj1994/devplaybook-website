---
title: Get started
description: Run dev-playbook with Docker, then connect Claude Code. A few commands, a few minutes.
sidebar:
  order: 1
---

These instructions use the **v3 release candidate** on the main branch. [Review the upgrade steps](/docs/self-host/run/#upgrading) before reusing an existing database.

## Run a local server

Compose builds the checkout. Run these commands on a trusted machine with Git and Docker Compose installed.

```bash
git clone https://github.com/arockiaraj1994/dev-playbook.git
cd dev-playbook
docker compose up -d --build
curl -i http://127.0.0.1:8420/healthz
```

Check the version header for `3.0.0rc1`. Open [the local dashboard](http://127.0.0.1:8420/dashboard/). A new local store starts empty. Sign in with `admin` / `admin` unless you set a different password before startup. Keep this configuration on loopback.

## Connect Claude Code

```text
/plugin marketplace add arockiaraj1994/dev-playbook
/plugin install dev-playbook@dev-playbook
/dev-playbook:dev-playbook-init
```

Run setup in the target repository. Review any proposed project and commands before approving creation. Global instructions are optional. See [plugin settings](/docs/plugin/) for hook behavior.

## Connect another editor

Choose Streamable HTTP and register `http://127.0.0.1:8420/mcp`. Legacy SSE clients can use `http://127.0.0.1:8420/sse`. For a shared server use the [OAuth setup](/docs/self-host/auth/) and the public HTTPS address.

Confirm nine tools locally or eight with creation disabled. Ask the agent to read the guardrails and select a workflow for the repository before editing. Check the returned project name. Stop the server with `docker compose down`.
