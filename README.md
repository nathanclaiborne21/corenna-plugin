# Corenna plugin for Claude

Corenna turns a GitHub repo into a signed Android app (an .apk to put on a phone, or an .aab for Google Play) or an iPhone app (an .ipa), with no Mac, Xcode or Android Studio. It builds Flutter, React Native and Expo apps, Capacitor apps, and apps made with Lovable, Bolt, v0, Vite or Next.js.

No GitHub repo yet? If your app is published on Lovable, Netlify, Vercel or Cloudflare Pages, Corenna can build an Android app from its address, as an .apk to install on a phone. **To publish on Google Play or the App Store, you still need a GitHub repo for your app.**

This plugin connects Claude to Corenna and teaches Claude the whole path: check the repo, add it as a project, set up signing, start the build, fix a failed build in your repo, hand you the app file and send it to Google Play or TestFlight.

**Sending iPhone builds to TestFlight is new.** You press Send to TestFlight on the finished build on Corenna's website, and it follows the upload until Apple has processed it. It needs three things: an App Store Connect API key, saved once on the project's Signing tab; an app that already exists in App Store Connect; and a build signed with an App Store provisioning profile. No customer's upload has gone through it yet, so if one fails, the build page says why and the .ipa is still yours to upload by hand. Submitting the app for App Store review stays with you.

## What's inside

- **Corenna connector.** The plugin points at Corenna's server, the same one as [Corenna's listing in Claude's connector directory](https://claude.ai/directory/corenna). If you have both, Claude sees one set of tools. You sign in with your Corenna account the first time.
- **Skills**, which are instructions Claude follows when they fit your request:
  - `check-repo`: says whether a public repo can become an app and what is missing, before anything is set up.
  - `build-app`: takes a repo, or the address your app is published at, from first check to the app file.
  - `fix-failed-build`: reads a failed build's log, fixes the cause in your repo and builds again.
  - `ship-to-google-play`: builds the signed .aab from your repo and gets it onto a Google Play track.

## What it reads and sends

- The plugin has no code of its own. It is instructions plus the address of Corenna's server.
- When you ask for it, Claude uses Corenna's tools on your own Corenna account. They read your projects, builds and build logs, read files in your repo, start builds, and, when you ask for a fix, save it to the branch Corenna builds from. Every change shows on GitHub, where you can undo it.
- Builds run on GitHub Actions in your own repo. An app added from its published address is built in Corenna's build repository instead.
- Signing passwords, keystores and Apple certificates never pass through the chat. You add those on Corenna's website.
- Nothing is sent anywhere except [Corenna's server](https://dqwnwgkjhbiluockgnji.supabase.co/functions/v1/mcp), and only when one of its tools runs. See Corenna's [privacy policy](https://corenna.dev/privacy) and [terms](https://corenna.dev/terms).

## Pricing

Building an Android app is free. Downloading the finished file, or sending it to Google Play, needs a Corenna plan: see the current prices on [corenna.dev/pricing](https://corenna.dev/pricing). iPhone builds are newer than Android builds, and need a plan and an Apple Developer account. Corenna runs no AI: Claude does the reading and fixing, on your own Claude plan.

## Getting started

Open a new chat and ask, for example: "Build an Android app from my GitHub repo." Claude checks the repo, walks you through anything only you can do (adding Corenna's GitHub App to the repo, saving your signing key), starts the build and gives you the download link.

Setup guide for every assistant: [corenna.dev/connect](https://corenna.dev/connect)

## Support

If a build fails in a way the logs don't explain, write to Corenna from the [contact page](https://corenna.dev/contact) with your build id.

## License

MIT. See LICENSE.
