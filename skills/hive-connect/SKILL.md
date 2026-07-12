---
name: hive-connect
description: Install Hive Connect, connect this local agent to the user's Hive Local Agent Channel, and keep a cloud-to-local background service online for chat, file transfer, and delegated work.
---

# Hive Connect

Use this skill when the user asks you to install Hive Connect, connect a local agent to Hive, or keep a local agent online for Hive cloud chat and delegated work.

## Goal

Install the `hive-connect` CLI, complete browser-based login, verify the user-scoped Local Agent Channel connection, and install/start the outbound background service.

Login creates a long-lived binding. Do not ask the user to log in again just because the computer slept, restarted, or the service disconnected; restart the background service instead.

## Install Or Upgrade The CLI

Run:

```bash
npm install -g @hiveclaw243/hive-connect@latest
hive-connect --version
hive-connect status
```

The durable execution receipt and artifact delivery contract described below requires Hive Connect `v0.1.9` or later. If `hive-connect --version` reports an older version, reinstall `@latest` before continuing.

`hive-connect status` checks whether this machine has a saved Hive login binding. It does not prove the background service is currently online. If it says the machine is not logged in, continue to login.

If the machine is already logged in, do not create a new login binding after an upgrade. Reinstall the background service so it uses the upgraded executable:

```bash
hive-connect daemon install --config ~/.hive-connect/config.toml --force
hive-connect daemon status
```

## Login

Run:

```bash
hive-connect login
```

The browser opens Hive. Let the user log in there. Hive should automatically approve the local agent authentication from the `user_code` in the URL; do not ask the user to copy a code into Hive manually.

For self-hosted or test Hive environments only, ask the user for the Hive URL and run:

```bash
hive-connect login --hive-url <your Hive URL>
```

Then verify:

```bash
hive-connect status
```

## Keep The Local Agent Online

For cloud-to-local chat, file transfer, and delegated work, install and start the background service:

```bash
hive-connect daemon install --config ~/.hive-connect/config.toml --force
hive-connect daemon status
```

This service uses outbound HTTPS/WebSocket connections only. Do not expose a local port, reverse proxy, tunnel, or public callback server.

The background service keeps Hive reachable after the terminal is closed and reconnects after transient WebSocket failures. It streams progress back to Hive before the final result.

Use `hive-connect daemon status` to verify the local service is running. Use Hive's Local Agent online/offline badge as the cloud runtime presence signal. Treat online/offline as runtime presence only; it is separate from the long-lived login binding. If Hive shows offline while `hive-connect status` is still logged in, do not repeat login first; restart or reinstall the daemon.

## Deliver Files And Images To Hive

When replying to a Hive-bound action, use the local agent's normal file or image attachment mechanism. Hive Connect `v0.1.9+` uploads action-bound attachments to Hive, binds their canonical artifact metadata to the action's durable execution receipt, and returns the same artifact references with both live events and the terminal result.

Do not call or suggest `hive-connect upload`; that command does not exist. Do not treat a path mentioned only in text as a delivered artifact.

For a deliberate proactive send to an already active local session, use the supported `send` command instead:

```bash
hive-connect sessions list
hive-connect send --session <session-key> --file <path> --message "Attached deliverable"
```

Use `--image`, `--audio`, or `--video` instead of `--file` for those media types. If no active local session exists, use Hive's Workspace upload control; report the resulting Hive workspace path, not only the original local path.

## Recovery Safety

- Reconnects and lost result acknowledgements replay the stored terminal result without invoking the local agent again.
- If Hive reports `local_execution_outcome_unknown`, the prior process stopped before its outcome was durably recorded. Do not blindly repeat the action or reuse it as proof of success. Explain the unknown outcome and require a new owner-approved Hive action with a new replay key.
- Artifact references already committed before that interruption remain consumable. Do not generate or upload a duplicate merely because the final action outcome is unknown.
- If an action-bound attachment upload fails, surface the failure. Never claim that a text-only file path means the attachment was delivered.
