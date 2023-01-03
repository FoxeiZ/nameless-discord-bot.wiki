# 1. Prequisites

- [`git`](https://git-scm.com/downloads) **is preferred to fetch the code.**
    - Or you can head to our [`nameless-scripts`](https://github.com/nameless-on-discord/nameless-scripts) repo.
- [`python`](https://www.python.org/downloads/) at minimum version `3.10`.
- An internet connection.
- A machine that *just works*.

# 2. How to self-host your own bot

- Fetch the code of the bot.
    - `git`: `git clone https://github.com/nameless-on-discord/nameless.git`
    - `nameless-scripts` (**REWRITNG**): Just do what is shown on the *screen*, modify to your likings.

- Head to the directory where `main.py` is located. Usually you only need to go one level deep.

- Open the terminal at **that** location - Windows: type `cmd` at the "directory part" of Explorer - Linux-based: refer to the DE/WM manual.

> ℹ️ Let me take a *wild* guess: Most of people use Ubuntu, so by default it is bound to `Ctrl+Alt+T` keybinding!

- Create a virtual environment: `python -m venv venv` and activate it:
    - Linux-based: `source venv/bin/activate`
    - Windows: Run `.bat` or `.ps1` file on `cmd`

- Install packages needed to run the bot: `python install -U -r requirements_core.txt`

> ⚠️ Do **NOT** install `requirements_dev.txt` unless you are a developer and wanting to contribute!

- You should see a `NamelessConfig_example.py`, first rename to `NamelessConfig.py` then open it, provide values as needed, like bot's token in `TOKEN`

> ℹ️ Why no `.json` file? Because JSON is made for data visualization, not for stuffs like configuration. And we somehow like [`dwm`'s configuration design style](https://wiki.archlinux.org/title/dwm#Configuration).

- If my memory serves, you should be able to run the `main.py` file now!.

# 3. Further readings

- [How to host on a VPS?]()
- [Can I add my own commands]()
- [Maintainance guides]()
