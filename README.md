# Splatchat for Gemini CLI

The Gemini CLI extension for [Splatchat](https://splatchat.com). Splatchat characters are AI characters with a face, a voice and a personality. With this extension, Gemini CLI can find your characters, chat with them, and manage what they remember and know.

## Install

```bash
gemini extensions install https://github.com/splatchatdotcom/gemini-extension
```

Then start Gemini CLI and sign in:

```
/mcp auth splatchat
```

Your browser opens splatchat.com. Sign in, check the access it asks for and choose Allow.

To disconnect, open [Workspace](https://splatchat.com/workspace?tab=keys) and choose Disconnect next to Gemini CLI under Connected apps.

## Try it

- Ask my Splatchat character Maya what she would change in this cover letter.
- What does my Splatchat tutor remember about me?
- Add this product FAQ to my support character's knowledge base on Splatchat.
- Find Splatchat characters who can help me practice Spanish.
- How many Splatchat credits have I used this month?

Chats use the same credits as on splatchat.com.

## Access

The sign-in asks for five scopes: `characters`, `sessions`, `memory`, `kb` (knowledge bases) and `account` (your profile and credit use). For meetings, broadcasts and clips, create an API key in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes you need. The [docs](https://splatchat.com/docs/mcp) show how to use it.

## Help

Write to support@splatchat.com.

## License

MIT
