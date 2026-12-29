---
name: ship-to-google-play
description: "Get an Android app onto Google Play with Corenna: build the signed .aab and send it to a Play track, or hand it over for upload. Use when the user wants to publish, release or update their app on Google Play, or asks for an AAB."
---

# Ship to Google Play

Google Play needs the app built from its GitHub repo. A project that was added from the app's published address can't make an .aab: ask the user for the repo and add it as a project of its own with `add_project` first.

1. Get the project ready with the `build-app` skill (steps 1 to 4). Signing matters here: Google Play only accepts updates signed with the key it already knows. If the app is already on Google Play with its own key, the user uploads that key on the project's Signing tab before the first build, instead of letting Corenna make a new one.
2. Call `trigger_build` with `build_type: "aab"` and follow it with `get_build`.
3. When it succeeds, there are two ways to get it to Google Play:
   - From Corenna: the user connects a Google Play service account once on Corenna's website (the account needs access to the app under Users and permissions in Play Console), then sends the .aab from the build page to the internal testing, closed testing, open testing or production track, with release notes. If an upload fails, the build page says why.
   - By hand: call `get_download_link` and give the user the .aab link (it expires in 5 minutes) to upload in Play Console.
4. Tell the user Google's own rule: a brand-new app's first release has to be created by hand in Play Console. Every update after that can come from Corenna.
5. Version codes: every build gets a higher version code. If the app is already on Google Play from somewhere else, the user sets the project's next build number above their latest release once on Corenna's website, and Corenna counts up from there.

Building an Android app is free. Downloading the file or sending it to Google Play needs a Corenna plan; the current prices are on Corenna's pricing page. For iPhone, the user presses Send to TestFlight on the finished build on Corenna's website, which is new and needs a key they make in App Store Connect, saved on the project's Signing tab, or uploads the .ipa to App Store Connect themselves. Submitting the app for App Store review stays with them.
