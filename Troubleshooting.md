# `Target database is not up to date` in the console

- This is mostly from the database upgrade (new fields, removals, etc.) that let the current database *outdated*. To fix that, please run inside the `venv`.

```
alembic stamp head
```

# There is two same command in the slash command selection

- This is because two commands: one globally registered and one registered **just only for that guild**.

- How to fix: Use this code in `eval`

```python
bot.clear_commands()
await bot.sync()
```

or else, set `GUILDS` (v2) or `GUILD_IDs` (v1) to `[]` in `NamelessConfig.py` and never change it again!!!!!