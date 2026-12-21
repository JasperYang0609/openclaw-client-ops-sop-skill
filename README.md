# OpenClaw Client Ops SOP Skill

## 客戶直接安裝 · install-2026.12.21

在要使用的 OpenClaw 工作區安裝（需 Git，工具腳本使用 Python 3）。先核對來源，以下兩行分別為安裝和檢查：

```sh
openclaw skills install git:JasperYang0609/openclaw-client-ops-sop-skill@install-2026.12.21
openclaw skills info openclaw-client-ops-sop
```

`skills info` 應顯示可用且來源為目前工作區。若已有同名技能，先停下來備份原目錄與設定，再由管理員確認升級；不要強制覆蓋。Git 版不會自動追蹤新版本。

新對話可說：「用客戶維運 SOP 檢查一份模擬交付清單，不部署、不發訊息。」本技能提供操作檢查與事故紀錄工具；安裝不會取得任何客戶環境權限。

Repository-owned operational safety guidance and dependency-free tooling for client-facing OpenClaw work.

## Included controls

- bounded heavy-task execution and post-failure recovery;
- idempotency and canonical recipient rules;
- incident-ledger templates;
- Git-backed deployment provenance for local scripts and managed scheduler jobs;
- read-only drift verification without installing, deleting, or editing client resources.

## Deployment provenance

See `references/deployment-provenance.md` and the examples under `examples/`.

```bash
python3 scripts/deployment_provenance.py --help
```

The provenance manifest contains a canonical Git remote/commit and hashes. It intentionally excludes raw scheduler commands, credentials, client absolute paths, and live scheduler access.

## Maintainer verification

```bash
python3 scripts/post_run_check.py
```

Before pushing, accumulate a reviewable change and run `bash scripts/check_push.sh`. Non-main branches run Branch Check; pull requests and `main` run full CI. An open PR suppresses duplicate branch tests, superseded runs are cancelled, and genuine failure notifications remain enabled.

The Repository uses only the Python standard library for these checks.
