# semi-plugins

One Claude Code marketplace, `semi`, for Semi's plugins. Each entry is pinned to a release tag of
its own repo; this repo holds only the list.

| Plugin | Repo |
|---|---|
| `coordinator` | [semi-coordinator-kit](https://github.com/hoanghuynh296/semi-coordinator-kit) |
| `design-system` | [semi-ui-kit](https://github.com/hoanghuynh296/semi-ui-kit) (joins with its first release under that name) |

## Install

```
/plugin marketplace add hoanghuynh296/semi-plugins
/plugin install coordinator@semi
```

## Releasing a plugin

After a plugin's repo tags a release, open a PR here that bumps that entry's `ref` and `version`
to the new tag. The release is done when the PR is merged and `claude plugin marketplace update semi`
shows it.
