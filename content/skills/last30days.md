---
title: "last30days"
description: "Researches any topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web from the last 30 days, ranks results by real engagement, and writes one cited brief."
category: "Research"
platform: "Cross-platform"
website: "https://github.com/mvanhorn/last30days-skill"
tags: ["research", "social-media", "mcp"]
weight: 700
---

last30days is an Agent Skill invoked as `/last30days <topic>`. It searches Reddit, X, YouTube, TikTok, Instagram, Hacker News, Polymarket, GitHub, and the web for the last 30 days, ranks what it finds by real engagement (upvotes, likes, prediction-market money), and the agent writes one brief with citations. Reddit, Hacker News, Polymarket, and GitHub work with no API keys. It runs in Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, and other Agent Skills hosts, and also ships as a local MCP server for Claude Desktop.

## Why a skill for this

Model training data and a single web search both miss what people said last week. Before picking a library, a framework, or a coding tool, it helps to know what developers are reporting about it right now: new releases, regressions, migrations, and complaints. The skill runs the searches in parallel and scores results by engagement, so the brief leads with the threads and posts people actually responded to.

## Good for

Checking recent sentiment on a library or tool before adopting it, catching up on what changed in a fast-moving project, and comparing two options with current community evidence.
