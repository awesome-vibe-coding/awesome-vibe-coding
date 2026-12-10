---
title: "Floo"
description: "Connects an agent to Floo, where it can build and run production web apps with hosting, Postgres, auth, scheduled jobs, and storage, through Floo's remote MCP server."
category: "Dev Tools"
publisher: "Floo"
website: "https://getfloo.com/docs/guides/mcp"
install: "Remote endpoint https://api.getfloo.com/mcp (Streamable HTTP, OAuth or Authorization: Bearer $FLOO_KEY, connect via a client's native remote-MCP support)"
tags: ["hosting", "postgres", "deployment"]
weight: 220
---

Floo's remote MCP server gives an agent 40 tools to build and run production web apps: hosting, managed Postgres, auth for people and agents, scheduled jobs, and file storage, all managed through one Streamable HTTP endpoint instead of a separate dashboard or CLI for each piece.

## Why it matters

It lets an agent take an app past a local prototype, creating the app, provisioning its database, setting secrets, deploying it, and reading its logs from within the same coding session.

## Good for

Shipping internal tools and SaaS apps to production, managing a Floo app's Postgres schema and deploys, and checking logs or scheduled jobs without leaving the agent.
