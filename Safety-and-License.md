# Safety and License

## Warning

This is a deletion tool. Use at your own risk.

GH Workflow Clean can permanently delete:

- workflow runs
- artifacts
- caches
- workflow configurations

These actions should be treated as destructive and often irreversible.

## Terms of Service

The native app displays a warning and acceptance screen every time it opens.

See:

- [Terms of Service](Terms-of-Service)

Core terms include:

- use only for the intended professional cleanup purpose
- use only where you are authorized to make changes
- accept responsibility for data loss and operational impact

## Secret Handling

Review summary for `0.2.7`:

- no hardcoded GitHub tokens or API keys were found in tracked files
- no matching token or private key patterns were found in git history
- the product stores only the last host, account, and repo for convenience
- the native app redacts common token and key patterns from the live log panel
- the app keeps full GitHub auth controls on a dedicated `Settings` page instead of the main cleanup workspace

See also:

- [Security Review](Security-Review)

## Warranty Disclaimer

This software is provided as-is, without warranties or guarantees of any kind, express or implied.

## Limitation of Liability

Wayne Tech Lab LLC, its operators, affiliates, authors, and contributors are not liable for data loss, billing changes, workflow interruption, repository impact, or other consequences caused by use or misuse of the software.

## Ownership

Copyright (c) 2026 Wayne Tech Lab LLC.

See the repository files:

- `LICENSE`
- `TERMS-OF-SERVICE.md`
