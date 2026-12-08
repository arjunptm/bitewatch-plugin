# BiteWatch for ChatGPT

BiteWatch estimates meals in ChatGPT and creates an import link. Open the link, sign in to BiteWatch if prompted, and review and confirm the meal. The BiteWatch app is invite-only.

1. Download `bitewatch.zip` from the [official releases](https://github.com/arjunptm/bitewatch-plugin/releases) when available. Each release also includes `bitewatch.zip.sha256` to verify the downloaded bytes.
2. In your personal [ChatGPT Plugins](https://chatgpt.com/plugins) account, attach the ZIP to a conversation with `@plugin-creator` and ask it to create BiteWatch privately. Use the Plugins upload control if your account offers it. Availability varies by account.
3. Start a normal ChatGPT conversation, mention `@BiteWatch`, and ask it to estimate or log a meal.
4. To update, open your existing BiteWatch entry and choose **Upload new version** if available. Otherwise ask Plugin Creator to update the existing entry from the new official ZIP and confirm it kept the same identity and private ownership.

If an assistant cannot download the ZIP itself, download it in your browser and attach or upload it manually. The generated `plugin/` directory reflects the version in `latest.json`. Prefer the versioned ZIP for checksum verification.

[BiteWatch website](https://bitewatch.ludicmethods.com) · [Universal AI instructions](https://bitewatch.ludicmethods.com/ai-import)
