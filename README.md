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

You need the latest version of Claude Code. Follow the steps for the app you use it in. If you're new to it, start with the desktop app.

### Desktop app

1. [Get the desktop app](https://claude.com/download) if you don't have it.
2. **[Add Applaunchr to Claude](https://claude.ai/customize/plugins/new?marketplace=applaunchr/claude-plugin&plugin=applaunchr)**. This opens Claude in your browser. Sign in with the account you use in the desktop app.
3. Turn on **Sync automatically**, then choose **Sync**.
4. Choose **+** next to Applaunchr. If Claude shows a warning, read it, then choose **Continue**.
5. Next to applaunchr, choose **Connect** and sign in to Applaunchr.

<details>
<summary>Link not working? Add it from the desktop app</summary>

1. In the Code tab, paste this and press Enter. The Plugins screen opens.

   ```
   /plugin
   ```

2. Choose **Find and add more plugins**.
3. Choose **Add**, then **Add marketplace**, and paste this:

   ```
   applaunchr/claude-plugin
   ```

4. Carry on from step 3 above.

</details>

### VS Code

[Get the VS Code extension](https://code.claude.com/docs/en/vs-code), then paste this into Claude Code and press Enter:

```
/plugin install applaunchr --marketplace applaunchr/claude-plugin
```

If it asks to add the marketplace, accept. Then choose **Install for you**.

### Terminal

[Install Claude Code](https://code.claude.com/docs/en/setup), then paste this into Claude Code and press Enter:

```
/plugin install applaunchr --marketplace applaunchr/claude-plugin
```

## Build it

Start a new session in an empty folder and tell Claude which idea to build:

```
Use the Applaunchr plugin to build my dog walking app.
```

The name doesn't have to be exact. If more than one of your ideas could fit, Claude asks which you mean. If you haven't signed in to Applaunchr yet, your browser opens so you can.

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
