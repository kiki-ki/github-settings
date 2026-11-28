# github-settings

Settings for kiki-ki's GitHub repositories, declared in [`repositories.yaml`](repositories.yaml) and applied with [gh-infra](https://github.com/babarot/gh-infra).

Change settings here instead of in the GitHub UI. A change made in the UI shows up as drift in the next `plan`.

## Apply a change

```sh
gh extension install babarot/gh-infra
gh infra plan
gh infra apply
```

## Add a repository

Add an entry under `repositories`. It inherits everything in `defaults`.

Add `rulesets: []` to the entry if the repository has no `status-check` job. Otherwise the default ruleset requires a check that never runs, and no pull request can be merged.

## Settings gh-infra does not manage

- `allow_update_branch` (the "Always suggest updating pull request branches" option): set it by hand.
- `allowed_merge_methods` in rulesets ([babarot/gh-infra#165](https://github.com/babarot/gh-infra/issues/165)): leave it unset. `merge_strategy` already allows only squash.
