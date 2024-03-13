# Writing your First Cog
---

This section will walk through the process of making a [cog](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html) with some simple code to say hello to a user. If you are unfamiliar with programing a discord bot (or with coding in general) it is **highly** recommended that you follow along step-by-step and make sure everything runs properly before moving to the next step.

---
## Adding a New Cog to the Bot

First, make a file in the `src/cogs` directory called `helloworld.py` Add this to the content:

```python 
from discord.ext.commands import Bot, Cog

class HelloWorld(Cog):
    def __init__(self, bot: Bot) -> None:
        self.bot = bot

async def setup(bot:Bot):
    print("Starting hello world cog")
    await bot.add_cog(HelloWorld(bot))
```

I'll explain what's going on here a bit: 
- First, we are first importing our dependencies, then creating a [class](https://realpython.com/python-classes) called `HelloWorld` which extends from the Cog class.
- Then we create a very simple constructor that just stores the Bot for our object so we can reference it later. 
- Lastly, we add the `setup` function which adds the cog to the bot. This function will be called when the bot starts up, so any cog-specific startup code you want can be put there. For this example, we just need the bare-bones of adding the cog to the bot and printing a message to show that we have added the cog sucesfully.

Next, we are going to need to need to add our cog to `src/bot.py`. I'll talk a bit more about what's going on in this file later, but for now just look at the last few lines where we initialize and run the spritebot. You'll simply need to add your cog name into the `initial_extensions` list 
```python 
this_bot = SpriteBot(command_prefix='!',
                     description=description,
                     intents=intents,
                     is_prod=args.prod,
                     initial_extensions=["cogs.zigzag", "cogs.chansey", "cogs.helloworld"]) # ADD YOUR COG HERE
this_bot.run(bot_key)
```

If we run our bot right now with `poetry run python src/bot.py`, we should see that the cog is getting added on startup:

![image](https://github.com/greystorm101/spritebot/assets/96562136/3fc5cf28-9464-4baf-b8cb-aae53adf8096)

-----
## Triggering a Command on the Cog

We added the cog, now lets make it do something! Firstly, we need to make it listen for trigger to run a command. We'll keep it simple for this example, and say we just want to be send a discord message saying `!hello <name>` and have the bot respond back to the message with the name.

We'll update our `helloworld.py` to look like this:

```python 
from discord.ext.commands import Bot, Cog, Context, command

class HelloWorld(Cog):
    def __init__(self, bot: Bot) -> None:
        self.bot = bot

    @command(name="hello", pass_context=True,
                help ="Says hello to a user",
                brief = "Says hello")
    async def hello(self, ctx: Context):
        print("I heard a hello command")
        return

async def setup(bot:Bot):
    await bot.add_cog(HelloWorld(bot))
```
Here's what we changed:
- We are now importing `Context` and `command`
- We added the `hello` function that just prints "I heard a hello command". The [decorator](https://realpython.com/primer-on-python-decorators/) above it turns the function into a command that can be triggered by a discord message. There is a lot of complexity I'm glossing over with the [command decorator](https://discordpy.readthedocs.io/en/stable/ext/commands/commands.html), fortunately discordpy has some great docs [here](https://discordpy.readthedocs.io/en/stable/ext/commands/commands.html) if you want to learn more
- Finally, we removed our print statement in the setup command since we dont need it anymore :)


Let's try running it to see if it worked. Hit ctrl+c if the bot is still running, then re-run the poetry command. You should see the bot start up like last time. Then, in a channel that your bot has access to, type `!hello`. You should see the bot printing "I heard a hello command" to confirm that we successfully triggered the function.

![image](https://github.com/greystorm101/spritebot/assets/96562136/25a657e6-d8f4-43ad-a3b5-bb4076e22750)
![image](https://github.com/greystorm101/spritebot/assets/96562136/3dacec67-6d8f-4aee-904e-5b5c78998d71)



-----
## Sending an Output to Discord

Now that we can listen to the command word, lets have the bot respond to the command with a message. Here's the changes we need to make to our code:

```python 
from discord.ext.commands import Bot, Cog, Context, command

class HelloWorld(Cog):
    def __init__(self, bot: Bot) -> None:
        self.bot = bot

    @command(name="hello", pass_context=True,
                help ="Says hello to a user",
                brief = "Says hello")
    async def hello(self, ctx: Context):
        await ctx.message.reply("Hello!")
        return

async def setup(bot:Bot):
    await bot.add_cog(HelloWorld(bot))
```

We only added one line, `await ctx.message.reply("Hello!")`. But theres a lot going on here. 

Firstly we grab the message from the [context](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#context), which is an object containing a bunch that describes where the command was initiated. The context is very important if you are writing any kind of command that interacts with a user, its worth taking a look at some of the attributes the Context object.

Once we have the message from the context, we [reply](https://discordpy.readthedocs.io/en/stable/api.html?highlight=reply#discord.Message.reply) to it.

The important thing to notice here is the `await` keyword. This is [asyncronously](https://www.freecodecamp.org/news/javascript-async-await-tutorial-learn-callbacks-promises-async-await-by-making-icecream/) calling the discord api to send a reply to the message. If you're unfamiliar, here is a very very very basic explanation of async: if you are making a call to a service do something and then waiting for a reply from that service, you're wasting a lot of time just sitting there waiting for that reply. If you are doing the call _asynchronously_, you can do other tasks while you wait for a reply.

Once you've added the above code, re-run and you should see the bot reply to you when you run the command now:

![image](https://github.com/greystorm101/spritebot/assets/96562136/bdbda54d-34bb-4b6f-870a-d118fa0abc5a)

-----
## Taking in an Argument

Last step! Let's take in an input argument and return it when the user says a name. Here's our code updates:

```python
from discord.ext.commands import Bot, Cog, Context, command

class HelloWorld(Cog):
    def __init__(self, bot: Bot) -> None:
        self.bot = bot

    @command(name="hello", pass_context=True,
                help ="Says hello to a user",
                brief = "Says hello")
    async def hello(self, ctx: Context, name: str = None):
        if name is None:
            await ctx.message.reply("Hello!")
        else:
            await ctx.message.reply(f"Hello, {name}!")
        return

async def setup(bot:Bot):
    await bot.add_cog(HelloWorld(bot))
```

Here we added an argument to the `hello` function. We are adding a [type hint](https://docs.python.org/3/library/typing.html) to indicate that we are expecting this to be a string, and then we add a [default value](https://www.geeksforgeeks.org/default-arguments-in-python/) of None. 

Then in the function, we're checking to see if a value was provided for `name`, and if it was, we say the name in the massage.

Run your code, and you should be able to do this:

![image](https://github.com/greystorm101/spritebot/assets/96562136/7329acab-d0ce-44e9-afc8-e61944690ce0)

-----
## Extra Practice

There is a lot more you can do here, so I'll make a few suggestions for things to try implementing to get yourself familiar with how to write code for the bot:

- Update this cog so it responds with the name of the user who initiated the call. (Take a look at the context documentation)
- Add support so the user can add more than one name, and the bot will reply multiple times (you'll probably want to make your function input look like this: `async def hello(self, ctx: Context, *args)`)

**This one is for really extra credit**
- Implement some [view interactions](https://guide.pycord.dev/interactions/ui-components/buttons). You can reference some of the code that already exists in `zigzag.py` and `chansey.py`
