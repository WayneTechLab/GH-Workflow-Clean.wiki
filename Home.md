# GH-Workflow-Clean Wiki

`GH-Workflow-Clean` is a macOS terminal CLI for shutting down and cleaning up GitHub Actions usage across repositories.

## What It Does

- disables GitHub Actions workflows
- deletes workflow runs
- deletes Actions artifacts
- deletes Actions caches
- supports interactive account, host, and repo selection

## Quick Links

- [Installation and Usage](Installation-and-Usage)
- [Safety and License](Safety-and-License)

## Quick Start

From the local project folder:

```bash
chmod +x gh-actions-cleanup install-gh-actions-cleanup.sh
./install-gh-actions-cleanup.sh
gh-actions-cleanup
```

Full cleanup against a repo:

```bash
gh-actions-cleanup --repo WayneTechLab/networkschat --all --yes
```

Safe preview first:

```bash
gh-actions-cleanup --repo WayneTechLab/networkschat --all --dry-run --yes
```

## Official Links

- Wayne Tech Lab LLC: [WayneTechLab.com](https://WayneTechLab.com)
- Creator portfolio: [Networks.CHAT](https://Networks.CHAT)

## Creator Note

Built by Lucas / SatoshiUNO.
