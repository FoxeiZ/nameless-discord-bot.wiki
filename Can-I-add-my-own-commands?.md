Absolutely yes!

Nameless*:tm: is a source-code-based bot, so the entire code is yours!

To create a set of commands (which we will refer as [`Cog`](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html#) by then), simply create a Python file with name ended with `Cog`, *of course with extension `.py`* - for example: `HelloWorldCog.py` then put it in the `cogs` directory.

# Template code

You can use this as your starting point!

```python
from discord.ext import commands

from nameless import Nameless, shared_vars
from NamelessConfig import NamelessConfig

class HelloWorld(commands.Cog):
    @commands.hybrid_command()
    @app_commands.guilds(*getattr(NamelessConfig, "GUILDS", []))
    async def hello_there(self, ctx: commands.Context):
        """Sends a lovely 'Hello'"""
        await ctx.send("Hello {ctx.author.mention} o/")

async def setup(bot: Nameless):
    await bot.add_cog(HelloWorld(bot))
    logging.info("Cog of %s added!", __name__)


async def teardown(bot: Nameless):
    await bot.remove_cog("HelloWorld")
    logging.warning("Cog of %s removed!", __name__)
```

# Add to the main load

```python
COGS = [
    "HelloWorld",  # Just put the ENTIRE FILE NAME without the 'Cog.py', we don't provide support for this.kind.of.moduleCog.py
]
```

# Known issues

- Command duplication - your command appears twice when using it as a slash command: [read this!](https://github.com/nameless-on-discord/nameless/wiki/Troubleshooting#there-is-two-same-command-in-the-slash-command-selection)