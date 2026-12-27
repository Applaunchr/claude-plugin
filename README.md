# Applaunchr for Claude Code

Turn an idea you've validated on [Applaunchr](https://applaunchr.ai) into a working first version, built by Claude Code on your own computer.

> **Coming soon.** The plugin installs today, but signing in to Applaunchr from Claude Code isn't open yet. You can start on your idea at [applaunchr.ai](https://applaunchr.ai) now.

## Start with your idea on Applaunchr

The plugin builds ideas that are already in your Applaunchr account, so that comes first.

1. Go to **[applaunchr.ai](https://applaunchr.ai)** and create an account.
2. Describe your idea and answer the questions about it.
3. Applaunchr researches the market and helps you settle what belongs in the first version.

That gives you a **build brief**: what to build, who it's for, and what to leave for later. Claude Code works from it.

## Install the plugin

You need the latest [Claude Code](https://code.claude.com/docs/en/setup), in the terminal, the desktop app or VS Code. Paste this into it and press Enter:

```
/plugin install applaunchr --marketplace applaunchr/claude-plugin
```

## Build it

Open an empty folder in Claude Code and tell it which idea to build:

```
Use the Applaunchr plugin to build my dog walking app.
```

The name doesn't have to be exact. If more than one of your ideas could fit, Claude asks which you mean. The first time, your browser opens so you can sign in to Applaunchr.

Claude then:

1. **Reads your build brief** and saves a copy in the folder as `BUILD.md`.
2. **Proposes a plan**: how the app will work, what it will be made with, and which accounts you'll need. Nothing is built until you approve it.
3. **Builds the first version** in small steps, running each one as it goes.
4. **Stops when the main idea works**, and shows you how to start it and what's left for later.

To pick up where you left off, open the same folder and say "Continue building my Applaunchr idea."

`/applaunchr:ideas` lists your ideas.

## What it can see and do

- It can read your Applaunchr ideas and build briefs. It can't change them.
- When you ask Claude to build an idea, its brief is sent in your Claude session.
- The app is built in the folder you opened. The plugin tells Claude not to deploy, publish or spend money.

See Applaunchr's [privacy policy](https://applaunchr.ai/privacy-policy).

## License

[MIT](LICENSE)
