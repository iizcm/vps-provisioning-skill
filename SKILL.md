---
name: vps-provisioning-skill
description: "description: "Provision, harden, and prepare a fresh Ubuntu VPS (RackNerd / generic cloud) for running an AI agent — SSH key-only access, UFW firewall, Node upgrade, and migrating a Hermes agent install onto it."
version: 1.0.0
author: Community
license: MIT
platforms: [linux, macos, windows]
tags: [devops]
---

# Vps Provisioning - Skill

description: "Provision, harden, and prepare a fresh Ubuntu VPS (RackNerd / generic cloud) for running an AI agent — SSH key-only access, UFW firewall, Node upgrade, and migrating a Hermes agent install onto it.

## Install

```bash
cp -r <skill-name> ~/.hermes/skills/devops/vps-provisioning/
```

## Usage

Invoke your AI agent with a clear instruction matching this skill's purpose. Examples:

- *"Use this skill to <primary task>"*
- *"Load devops/vps-provisioning and <do something>"*

Replace `<primary task>` with the actual task this skill performs.

## Safety & data rules

- Never commit private keys, seed phrases, API tokens, or personal data to version control.
- Use placeholders (`<YOUR_...>`) in all examples.
- Read the full README.md in this repo for advanced usage, API reference, and step-by-step workflows.

## Notes

- Keep credentials out of chat history and source control.
- Validate all outputs before acting on them.
