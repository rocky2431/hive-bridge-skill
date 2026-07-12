# Hive Connect Skill Package

This repository is the Skills CLI entrypoint for installing the Hive Connect skill into local agent tools.

## Install

Install the skill:

```bash
npx skills add https://github.com/rocky2431/hive-connect-skill --skill hive-connect
```

If your agent supports global skill installation and you want the Skills CLI to target detected agents:

```bash
npx skills add https://github.com/rocky2431/hive-connect-skill --skill hive-connect -g
```

## What This Installs

The Skills CLI installs only the `hive-connect` skill instructions. The skill then guides the local agent to install and operate the CLI:

```bash
npm install -g @hiveclaw243/hive-connect@latest
hive-connect --version
hive-connect status
hive-connect daemon install --config ~/.hive-connect/config.toml --force
hive-connect daemon status
```

The npm package is the executable local CLI and background service. This GitHub repository is the agent skill package.

Hive Connect `v0.1.9` or later is required for the durable execution receipt and artifact delivery contract documented by this skill. Run `hive-connect login` only if `hive-connect status` says the machine is not logged in.

`hive-connect login` creates a long-lived binding. `hive-connect daemon install --config ~/.hive-connect/config.toml --force` installs Hive Connect as a background service so the local agent stays reachable after the terminal is closed. The service keeps one outbound WebSocket session open for consecutive cloud messages, streams progress back to Hive, and reconnects after transient WebSocket failures.

`hive-connect status` verifies the saved login binding. `hive-connect daemon status` verifies the local background service. The Hive web UI's online/offline badge is the runtime presence signal. If the computer sleeps, restarts, or the WebSocket drops, do not log in again unless the binding was revoked; restart or reinstall the daemon so it reconnects to the same local agent.

For self-hosted or test Hive environments only, pass `--hive-url <your Hive URL>` to `hive-connect login`.

## Upgrade An Existing Installation

Upgrade the CLI and reinstall the daemon so the background service uses the new executable:

```bash
npm install -g @hiveclaw243/hive-connect@latest
hive-connect --version
hive-connect status
hive-connect daemon install --config ~/.hive-connect/config.toml --force
hive-connect daemon status
```

Do not log in again when `hive-connect status` confirms the saved binding is valid.

## Artifact Delivery And Recovery

Hive-bound agent replies use the agent's normal file/image attachment path. Hive Connect uploads action-bound attachments to Hive and binds their canonical metadata to the durable execution receipt before returning them through live events and the terminal result. A file path written only in chat text is not a delivered artifact.

There is no `hive-connect upload` command. For a deliberate proactive send to an active local session, use:

```bash
hive-connect sessions list
hive-connect send --session <session-key> --file <path> --message "Attached deliverable"
```

If Hive reports `local_execution_outcome_unknown`, do not blindly repeat the original action. Start a new owner-approved Hive action with a new replay key. Artifacts committed before the interruption remain consumable and should not be duplicated.

## Compatibility

The old `hive-bridge` skill name remains as a compatibility alias, but new installations should use `hive-connect`.
