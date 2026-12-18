# Corenna plugin for Claude

Corenna turns a GitHub repo into a signed Android app (an .apk to install on a phone, or an .aab for Google Play) or an iPhone app (an .ipa, in beta), with no Mac, Xcode or Android Studio. It builds Flutter, React Native and Expo apps, Capacitor apps, and apps made with Lovable, Bolt, v0, Vite or Next.js.

This plugin connects Claude to Corenna and teaches Claude the whole path: check the repo, add it as a project, set up signing, start the build, fix a failed build in your repo, hand you the app file and send it to Google Play.

## What's inside

- **Corenna connector.** The plugin points at Corenna's MCP server, `https://dqwnwgkjhbiluockgnji.supabase.co/functions/v1/mcp`, the same server as [Corenna's listing in Claude's connector directory](https://claude.ai/directory/corenna). If you have both, Claude sees one set of tools. You sign in with your Corenna account the first time.
- **Skills**, which are instructions Claude follows when they fit your request:
  - `check-repo`: says whether a public repo can become an app and what is missing, before anything is set up.
  - `build-app`: takes a repo from first check to an installable app file.
  - `fix-failed-build`: reads a failed build's log, fixes the cause in your repo and builds again.
  - `ship-to-google-play`: builds the signed .aab and gets it onto a Google Play track.

## What it runs, reads and sends

- The plugin has no code of its own: no scripts, hooks, commands or local servers. It is instructions plus the address of Corenna's server.
- When you ask for it, Claude calls Corenna's tools on your own Corenna account. They read your projects, builds and build logs, read files in your repo, start builds, and, when you ask for a fix, commit it to the branch Corenna builds from. Every commit shows on GitHub, where you can undo it.
- Builds run on GitHub Actions in your own repo.
- Signing passwords, keystores and Apple certificates never pass through the chat. You save and upload those on corenna.dev.
- Nothing is sent anywhere except Corenna's server, and only when a tool runs. See Corenna's [privacy policy](https://corenna.dev/privacy) and [terms](https://corenna.dev/terms).

## Pricing

Building an Android app is free. Downloading the finished file, or sending it to Google Play, needs a Corenna plan: see the current prices on [corenna.dev/pricing](https://corenna.dev/pricing). iPhone builds are in beta and need a plan and an Apple Developer account. Corenna runs no AI: Claude does the reading and fixing, on your own Claude plan.

## Install

- **Claude on the web, the desktop app or Cowork:** open Customize > Plugins, choose Add > Add marketplace, enter `nathanclaiborne21/corenna-tip-splitter`, then add Corenna. Connect the Corenna connector from the plugin's page and sign in with your Corenna account.
- **Claude Code:**

```
/plugin install corenna --marketplace nathanclaiborne21/corenna-tip-splitter
```

## Getting started

Open a new chat and ask, for example: "Build an Android app from https://github.com/you/your-repo". Claude checks the repo, walks you through anything only you can do (installing Corenna's GitHub App, saving your signing key), starts the build and gives you the download link.

Setup guide for every assistant: [corenna.dev/connect](https://corenna.dev/connect)

## Support

Email support@corenna.dev with your build id if a build fails in a way the logs don't explain.

## License

MIT. See LICENSE.
