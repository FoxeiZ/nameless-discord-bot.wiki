*do we really need this?*

# Owner

- `shutdown`: Shutdown the bot

- `reload <module_name>`: Reload a specific module
    - `module_name`: full Python-qualified module name, should be in the form of `nameless.cogs.[CogNameHere]`

- `load <module_name>`: Load a specific module
    - `module_name`: full Python-qualified module name, should be in the form of `nameless.cogs.[CogNameHere]`

- `unload <module_name>`: Unload a specific module
    - `module_name`: full Python-qualified module name, should be in the form of `nameless.cogs.[CogNameHere]`

- `restart`: Restart the bot (not always work!)

- `run_python_code <code>`: execute an abitary piece of Python code
    - `code`: piece of Python code, **MUST BE WRAPPED IN SINGLE BACKTICK (\`) or TRIPLE BACKTICKS (\```)**, see [here](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-#h_01GY0DAKGXDEHE263BCAYEGFJA) for more details.

- `refresh_command_list`: Refresh command list, mostly for deduplication.
   - [Only use when needed](https://github.com/nameless-on-discord/nameless/wiki/Troubleshooting#there-is-two-same-command-in-the-slash-command-selection) since it will 99% raise a rate-limit if you abuse it.


# TBA