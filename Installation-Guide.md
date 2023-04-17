# 1. Prequisites

- [`git`](https://git-scm.com/downloads) **is preferred to fetch the code.**
- [`python`](https://www.python.org/downloads/) at minimum version `3.10`.
- An internet connection.
- A machine that *just works*.
- A Discord bot user.

# 2. How to self-host your own bot

- Fetch the code of the bot.
    - `git` (recommended): `git clone https://github.com/nameless-on-discord/nameless.git`
    - Or you can: `View Code` (the green button) --> `Download Zip` --> extract it.

- Head to the directory where `main.py` is located. Usually you only need to go one (or two) level deep.

- Open the terminal at **that** location - Windows: type `cmd` at the "directory part" of Explorer - Linux-based: refer to the DE/WM manual.

    > ℹ️ Let me take a *wild* guess: Most people use Ubuntu, so by default it is bound to `Ctrl+Alt+T` keybinding!


- Create a virtual environment: `python -m venv venv` and activate it:

    - Linux-based: `source venv/bin/activate`
    - Windows: Run `.bat` or `.ps1` file on `cmd`

    > ℹ️ It is advisable to create a virtual environment rather than using global packages.

- Install packages needed to run the bot: `python install -U -r requirements_core.txt`

    > ⚠️ Do **NOT** install `requirements_dev.txt` unless you are a developer and wanting to contribute!

- You should see a `NamelessConfig_example.py`, first rename to `NamelessConfig.py` then open it, provide values as needed, like bot's token in `TOKEN`

    > ℹ️ Please read the instructions provided in the file **carefully**!

    > ℹ️ Why no `.json` file? Because JSON is made for data visualization, not for stuffs like configuration. And we somehow like [`dwm`'s configuration design style](https://wiki.archlinux.org/title/dwm#Configuration).

- If my memory serves, you should be able to run the `main.py` file now: `python -m main -OO`

    > ℹ️ If you are using `Visual Studio Code` or Jetbrains IDEs like `PyCharm`: We did provide a configuration in there, use it!

    > ℹ️ The `-OO` flag serves as an optimization flags, you can see more about it [here](https://stackoverflow.com/questions/2830358/what-are-the-implications-of-running-python-with-the-optimize-flag). The memory used by the bot dropped from `~50MB` to `~4MB` by using that and we observed no malfuntions!

    > ⚠️ [We disabled update checking by default to save bandwidth. If you want to reopen, use `--allow-updates-check` flag.](https://github.com/nameless-on-discord/nameless/blob/main/main.py#L26)

# 3. Further readings

- [Can I add my own commands?](https://github.com/nameless-on-discord/nameless/wiki/Can-I-add-my-own-commands%3F)
- [Maintenance guides](https://github.com/nameless-on-discord/nameless/wiki/Maintenance-Guide)
- [Troubleshooting](https://github.com/nameless-on-discord/nameless/wiki/Troubleshooting)
