Since the bot is released with rolling-release model in mind (see: [Arch Linux](https://wiki.archlinux.org/title/Arch_Linux#Modernity)), so it is advisable to update the bot frequently.

# Fetch the new code

- `git` way: `git pull`
- No `git`? You can [download the code](https://github.com/nameless-on-discord/nameless/archive/refs/heads/main.zip) yourself, then patch what you need!

# Update dependencies

> You should do this in a virtual environment!

`python -m pip install --upgrade -r requirements_core.txt`

# Manual intervention

Of course, there will changes that need your manual intervention. In that case, you should consume the [Manual Interventions](https://github.com/nameless-on-discord/nameless/wiki/Manual-Interventions) article for the steps.