Welcome to the documentation. If you're here, you're probably in maintenance and something probably broke very very bad. I'm going to do the best I can to explain how things work, so good luck.

The root folder contains several subdirectories which house the different portions of the bot.

***

# Configuration
## Settings
This subdirectory holds the various settings files for things like Role and Channel IDs.
* `__init__.py` is responsible for importing the files in the correct order.
* `base.py` contains the default settings, which are currently set up for the Production server
* `dev.py` contains the settings for the Development server. This file is imported only if the `LPD_OFFICER_MONITOR_ENVIRONMENT` environmental variable is set to `dev`, and overwrites the values in `base.py`.
* `production.py` contains the settings for the Production server. This file is imported only if the `LPD_OFFICER_MONITOR_ENVIRONMENT` environmental variable is **NOT** set to `dev`, and overwrites the values in `base.py`.
* `local.py` is not monitored by GitHub, and should contain any local overwrites you need for your personal environment. This file is always imported last, and will overwrite the values in `base.py`, `dev.py`, and `production.py`.

### `Settings.ROLE_LADDER`
The role ladder is no longer a list of dictionaries. It is now an object, structured like so:
```
ROLE_LADDER
|
|--- cadet (or other name_id matching value)
     |
     |--- name: str             =   "LPD Cadet"
     |--- id: int               =   666005873679663134
     |--- name_id: str          =   "cadet"
     |--- is_detainable: bool   =   True
     |--- is_white_shirt: bool  =   False
     |--- is_admin: bool        =   False
     |--- position: int         =   [ autoincremented positioning value ]
```

## Keys
This subdirectory holds things such as API Keys and Client secrets.
* `__init__.py` is responsible for importing the files in the correct order.
* `base.py` is a template for all the necessary values. This file is imported first to avoid raising `NameError` when a value is undefined. **DO NOT** put your sensitive keys in this file.
* `dev.py` is not monitored by GitHub, contains the keys for the Development server. This file is imported only if the `LPD_OFFICER_MONITOR_ENVIRONMENT` environmental variable is set to `dev`, and overwrites the values in `base.py`.
* `production.py` is not monitored by GitHub, contains the settings for the Production server. This file is imported only if the `LPD_OFFICER_MONITOR_ENVIRONMENT` environmental variable is **NOT** set to `dev`, and overwrites the values in `base.py`.
* `local.py` is not monitored by GitHub, and should contain any local overwrites you need for your personal environment. This file is always imported last, and will overwrite the values in `base.py`, `dev.py`, and `production.py`.

***

# Main Logic
## `main.py`
This file is responsible for starting the bot.
### Configuration and Imports
* During development, the first operation is to set `LPD_OFFICER_MONITOR_ENVIRONMENT` to `dev`. This will force Settings and Keys to load `dev.py`.
* Next, Settings and Keys are imported. Values are accessed as properties of Settings and Keys.
* Standard and community libraries are then imported.
* Local custom libraries are imported, with specific functions being explicitly imported.
* `apply()` from `nest_asyncio` is run to fix asyncio issues with the webserver and VRCListener.
### Bot setup
* The event loop is explicitly stored in `loop`.
* Discord intents are set as `default() + members=True`.
* The client is stored to `bot` and is set up with the `BOT_PREFIX` from Settings, and the previously defined intents.
* `bot.has_been_started` is a boolean to help identify whether or not `on_ready()` was called from initial startup, or an internet outage.
* `bot.everything_ready` is a boolean which will be set true once all custom services are started.
* `bot.shutdown` will shut down the bot, and takes at least 1 argument `bot`.
### Adding checks, events, and cogs
* `setup_checks(bot)` runs the setup function from `BusinessLayer/DiscordChecks/__init__.py` and loads in any checkfiles from `BusinessLater/DiscordChecks/`
* `setup_events(bot)` runs the setup function from `BusinessLayer/DiscordEvents/__init__.py` and loads in any event hooks from `BusinessLayer/DiscordEvents/`
* `setup_commands(bot)` runs the setup function from `UILayer/DiscordCommands/__init__.py` and loads in any cogs from `UILayer/DiscordCommands/`

## `DiscordChecks`
This is the format for any checkfiles which would normally be specified with `@bot.check`.
```
---- check_name.py ----
import asyncio
from discord.ext import commands


def _check_name(bot: commands.Bot):
    def check_name(ctx):
        if your_logic:
            raise YourError
        else:
            return True

    return check_name
```

## `DiscordEvents`
This is the format for any discord event hooks that would normally be specified with `@bot.event`
```
---- event_name.py ----
import asyncio
from discord.ext import commands


def _check_name(bot: commands.Bot):
    async def check_name(member):
        your_code_runs_on_this_event()

    return check_name
```

## `DiscordCommands`
This is the format for any discord command cogs. There is a helpful template generator function at `/__make_new_command__.py`. Run this file while in the root directory to automatically build a class using prompts. However, if creating one by hand, here is what it should look like:
```
---- CategoryName.py ----
# Standard
import traceback

# Community
import discord
from discord.ext import commands

# Mine
from BusinessLayer.extra_functions import handle_error


class CategoryName(commands.Cog):

    def __init__(self, bot):
        self.bot = bot
        self.color = discord.Color.dark_green()           # Or any other discord.Color color


    @checks.your_check_here()
    @commands.command()
    async def command_name(self, ctx):
        your_logic_here()


    @checks.another_check_here()
    @commands.command()
    async def another_command(self, ctx):
        more_logic_here()


def setup(bot):
    bot.add_cog(CategoryName(bot))
```

## Bot startup
This section is responsible for starting the bot and handling KeyboardInterrupt
* This section should not be edited. If for some reason it breaks, check `Keys.DISCORD_TOKEN` first.

***

# BusinessLayer
This section will contain all the primary logic for the bot

***

# StorageLayer
This section will handle database operations and object models

***

# UILayer
## DiscordCommands
This section will be responsible for producing finished results for Discord.
## WebManager
The webserver is a single-file class that pulls data from the rest of the code body.

