# Unslop

A small text file that tells Claude how to stop making your Roblox game look like every other AI game.

There is no code in it. Open [unslop/SKILL.md](unslop/SKILL.md) and read it first. It takes a minute.

## Add it to your game

You need Claude Code. It's in the Claude desktop app, in the **Code** part.

1. Open your game's folder in Claude.
2. Paste this and send it:

```text
Add the skill from https://github.com/bearbuildsai/unslop to this project. Put unslop/SKILL.md in .claude/skills/unslop/SKILL.md and make a folder called "notes". Show me the skill before you save it.
```

3. Start a new chat. Claude opens the skill by itself when you ask for something a player can see. You can also type `/unslop`.

## Write your own notes

The first step of the skill is "read my notes". You don't have any yet, so write some. Five things you can't stand is enough. One file for each:

```text
# No wood
What I was looking at: a wooden sign next to the shop
What I said: "please never use wood in the game"
What I want instead: steel or concrete
```

Or say it to Claude: "Save that as a note." When you say no to something, the skill does this for you.

## Let Claude see your map

Claude can only check your map if it's connected to Roblox Studio. In Studio, open the Assistant, press the three dots and pick **Settings**. Go to **MCP Servers**, turn on **Enable Studio as MCP server** and pick **Claude Code** in the list under it.

Save a copy of your place before you let any AI change it.

## Change it

This is how I like it. You don't have to agree with it. Throw out the lines you don't want and add your own, or all our games are going to look the same.

It won't make a boring game fun, and it doesn't catch everything. Look at the picture yourself before you say yes.

---

Free to use, change and share. Made by [Bear Builds](https://www.youtube.com/@BearBuildsAI). Not made by Roblox or Anthropic.
