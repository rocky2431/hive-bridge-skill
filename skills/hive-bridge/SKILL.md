---
name: hive-bridge
description: Compatibility alias for Hive Connect. Install and use Hive Connect for the Hive Local Agent Channel.
---

# Hive Bridge Compatibility Alias

Hive Bridge has been renamed to Hive Connect.

For any user request that mentions Hive Bridge, use the `hive-connect` flow instead:

```bash
npm install -g @hiveclaw243/hive-connect@latest
hive-connect --version
hive-connect status
hive-connect daemon install --config ~/.hive-connect/config.toml --force
hive-connect daemon status
```

The durable execution receipt and artifact delivery contract requires Hive Connect `v0.1.9` or later. Run `hive-connect login` only when `hive-connect status` says the machine is not logged in. A package upgrade, computer restart, or temporary offline state does not invalidate an existing login binding.

`hive-connect status` checks the saved login binding. `hive-connect daemon status` checks the background service. If Hive shows the local agent offline but the machine is still logged in, restart or reinstall the daemon instead of creating a new login binding.

Do not suggest `hive-connect upload`; that command does not exist. Hive-bound agent replies deliver files through the normal attachment path, while deliberate proactive delivery to an active session uses `hive-connect send --file <path>`.

Do not install the old bridge package for new users.
