# This example requires the 'members' and 'message_content' privileged intents to function.

import discord
from discord.ext import commands
import random

description = """An example bot to showcase the discord.ext.commands extension
module.

There are a number of utility commands being showcased here."""

intents = discord.Intents.default()
intents.members = True
intents.message_content = True

bot = commands.Bot(command_prefix='?', description=description, intents=intents)


@bot.event
async def on_ready():
    # Tell the type checker that User is filled up at this point
    assert bot.user is not None

    print(f'Logged in as {bot.user} (ID: {bot.user.id})')
    print('------')


@bot.command()
async def add(ctx, left: int, right: int):
    """Adds two numbers together."""
    await ctx.send(left + right)

@bot.command()
async def cevrequiz(ctx):
    soru = (
        "🌍 **Çevre Quiz** 🌱\n\n"
        "Aşağıdakilerden hangisi geri dönüştürülebilir?\n\n"
        "A) Muz kabuğu 🍌\n"
        "B) Cam şişe 🧴\n"
        "C) Kirli peçete 🧻\n"
        "D) Sigara izmariti 🚬\n\n"
        "Cevabını A, B, C veya D olarak yaz."
    )

    await ctx.send(soru)

    def check(m):
        return m.author == ctx.author and m.channel == ctx.channel

    try:
        msg = await bot.wait_for("message", check=check, timeout=20)

        if msg.content.upper() == "B":
            await ctx.send("✅ Doğru! Cam şişeler geri dönüştürülebilir ♻️")
        else:
            await ctx.send("❌ Yanlış. Doğru cevap **B) Cam şişe** ♻️")

    except asyncio.TimeoutError:
        await ctx.send("⏰ Süre doldu! Daha hızlı olmalısın.")




bot.run('token')
