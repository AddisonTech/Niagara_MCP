# Upstream

This repository is an import of the open-source **niagaramcp** project.

- Source: https://github.com/mefodiytr/niagaramcp
- Imported commit: `796928e52ea4819bd40e518af24af6f5e6aab427` (v0.5.3)
- Import date: 2026-09-28
- License: Apache License 2.0 (see [LICENSE](LICENSE))

Upstream files are carried over unchanged, including LICENSE and all copyright
notices, except for these:

- `README.md`: an import note added at the top.
- `GetActiveAlarmsTool.java` and `GetAlarmHistoryTool.java`: the alarm tools
  fixed for the file-based alarm database (commit 4951f32). Each carries a
  modification notice in its header.

Upstream git history was not imported.

To pull in upstream changes:

    git fetch upstream
    git diff 796928e52ea4819bd40e518af24af6f5e6aab427 upstream/main
