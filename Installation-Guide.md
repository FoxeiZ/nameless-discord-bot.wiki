# 1. Prequisites

- [`git`](https://git-scm.com/downloads).
- [`python`](https://www.python.org/downloads/) at minimum version `3.12`.
- An internet connection.
- A machine that *just works*.
- A Discord bot user.

# 2. How to self-host your own bot

- Fetch the code of the bot.
    ```cmd
    git clone https://github.com/team-nameless/nameless-discord-bot
    ```
  or if you do not care about development:
    ```cmd
    git clone https://github.com/team-nameless/nameless-discord-bot --depth 1
    ```

- Head to the directory where `main.py` is located. Usually you only need to go one (or two) level deep.

- Open the terminal and create a virtual environment directory.
    > ℹ️ It is advisable to create a virtual environment to not pollute global packages.

    ```cmd
    python -m venv venv
    ```

    and activate it:

    - Linux/Unix: `source venv/bin/activate`
    - Windows: `.\venv\Scripts\Activate.ps1` or `.\venv\Scripts\activate.bat`

    at this point you should see `(venv)` at the start of your command prompts.


- Install packages needed to run the bot: `python install -U -r requirements_core.txt`

    > ⚠️ Do **NOT** install `requirements_dev.txt` unless you are a developer and wanting to contribute!

- You should see a `NamelessConfig_example.py`, first rename to `NamelessConfig.py` then open it, provide values as needed, like bot's token in `TOKEN`

    > ℹ️ Please read the instructions provided in the file **carefully**!

    > ℹ️ Why no `.json` file? Because JSON is made for data visualization, not for stuffs like configuration. And we somehow like [`dwm`'s configuration design style](https://wiki.archlinux.org/title/dwm#Configuration).

- If my memory serves, you should be able to run the `main.py` file now: `python -m main -O`

    > ℹ️ The `-O` flag serves as an optimization flags, you can see more about it [here](https://stackoverflow.com/questions/2830358/what-are-the-implications-of-running-python-with-the-optimize-flag). The memory used by the bot dropped from `~50MB` to `~4MB` by using that and we observed no malfuntions!


# 3. Further readings

- [Can I add my own commands?](https://github.com/nameless-on-discord/nameless/wiki/Can-I-add-my-own-commands%3F)
- [Maintenance guides](https://github.com/nameless-on-discord/nameless/wiki/Maintenance-Guide)
- [Troubleshooting](https://github.com/nameless-on-discord/nameless/wiki/Troubleshooting)
