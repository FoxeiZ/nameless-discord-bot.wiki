# `Target database is not up to date`

- This is mostly from the database upgrade (new fields, removals, etc.) that let the current database *outdated*. To fix that, please run inside the `venv`.

```
alembic stamp head
```