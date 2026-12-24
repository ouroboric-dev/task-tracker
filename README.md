# task-tracker

The task tracker of Ouroboric: a Beads database, synced as a Dolt remote.

## What is here

The tasks are not files of this branch. They are a [Beads](https://github.com/gastownhall/beads) database that `bd`
syncs to this repository as a Dolt remote, on the ref `refs/dolt/data`. The branch `main` holds only this page, the
licences and the lint.

## Read or change the tasks

Use the script of the company's umbrella, which runs `bd` in a container and syncs after each change:

```bash
scripts/beads.sh setup     # once on a machine
scripts/beads.sh ready     # then any bd command
```

- The script: [`scripts/beads.sh`](https://github.com/ouroboric-dev/ouroboric/blob/main/scripts/beads.sh)
- The page for operators: [Use the company's task tracker](https://github.com/ouroboric-dev/ouroboric/blob/main/docs/2-engineering/task-tracker.md)

Do not push to `refs/dolt/data` by hand, and do not put an operator's name, a host name, a home path or an unfixed
security finding in a task: this repository is public.
