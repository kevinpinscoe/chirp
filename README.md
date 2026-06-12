# CHIRP Project

This is the official git repository for the
__[CHIRP](https://www.chirpmyradio.com)__ project.

When submitting PRs, please see [this file](.github/pull_request_template.md)
for rules and guidelines.

---

## Personal fork — Kevin P. Inscoe

This is a personal fork maintained by Kevin P. Inscoe (KE4ZNR). Custom
changes and driver additions specific to this fork are developed on the
`personal` branch. The `master` branch tracks the upstream CHIRP project
and is not modified directly.

To merge upstream changes into the personal branch:

```bash
git fetch origin
git checkout personal
git rebase origin/master
```

See [RUNBOOK.md](RUNBOOK.md) for the full development workflow.
