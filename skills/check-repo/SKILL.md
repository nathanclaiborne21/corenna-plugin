---
name: check-repo
description: "Check whether a public GitHub repo can be built into a signed Android or iPhone app with Corenna, and what is missing, before anything is set up. Use when the user asks if their repo, or their Lovable, Bolt, v0, Vite, Next.js, Flutter, React Native or Expo app, can become a mobile app, or what Google Play or Apple might object to."
---

# Check a repo before building

Use Corenna's `check_repo` tool. It works on any public GitHub repo, before the repo is a Corenna project and without Corenna's GitHub App.

1. Call `check_repo` with `repo_url` set to the repo's GitHub URL. Pass `platform: "ios"` only when the user asks about an iPhone app; otherwise use `"android"`.
2. Report the result in this order:
   - Problems that would make the build fail, each with the fix the tool gives.
   - Warnings, which don't stop the build.
   - What Google Play or Apple are likely to object to (for example a website in a wrapper, Google sign-in in a web view, payments, account deletion, a privacy policy), with the store rule the tool names.
3. Say plainly whether the repo can be built now. Don't add problems the tool didn't report.
4. If the user wants to go ahead, continue with the `build-app` skill.

If `check_repo` can't read the repo, it is probably private. A private repo can't be checked this way: add it as a Corenna project (`build-app`, step 1) and run `check_project`, which reads it through Corenna's GitHub App.

People without a Corenna account can run the same check at https://corenna.dev/check.
