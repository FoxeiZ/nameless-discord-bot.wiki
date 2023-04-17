# `Target database is not up to date` in the console

- This is mostly from the database upgrade (new fields, removals, etc.) that let the current database *outdated*. To fix that, please run inside the `venv`.

```
alembic upgrade head
```

# There is two same command in the slash command selection

- This is because there are two types of commands exist in your guild: one globally registered and one registered **just only for that guild**.

- How to fix:
    - We provided `refresh_command_list` command to *hopefully* restart your command configuration.
    - Set `GUILDS` (v2) or `GUILD_IDs` (v1) to `[<guild_id_1>, <guild_id_2>]` in `NamelessConfig.py` and **never change it again**!!!!!