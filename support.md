---
layout: default
title: Perchslate Support
permalink: /support/
---

# Perchslate Support

## Contact support

Email [3303398283@qq.com](mailto:3303398283@qq.com) and include:

- Perchslate version and build number (App → About);
- macOS version and Mac model;
- a description, steps to reproduce, error message, or screenshot;
- for AI / WebDAV / sync issues, name the service (do **not** send API keys, passwords, or private documents).

## FAQ

### Screen recording is blank or permission keeps being requested

Open **System Settings → Privacy & Security → Screen & System Audio Recording** and confirm `/Applications/Perchslate.app` is enabled. If multiple old Perchslate test entries appear, keep the main app entry and remove the old ones:

```bash
tccutil reset ScreenCapture com.chenjincheng.perchslate
```

Then open the main app again and grant access. Test builds such as AppStoreTest may each have their own permission entry.

### Microphone or camera does not work

Allow Perchslate in **System Settings → Privacy & Security → Microphone / Camera**, then quit and reopen the app.

### Scrolling capture will not scroll

Scrolling capture needs **Accessibility** permission: System Settings → Privacy & Security → Accessibility → enable Perchslate.

### How do I back up my data?

Perchslate stores data locally by default. Use the App's export/backup features, or configure a WebDAV/sync server you control. We do not operate cloud storage and do not receive your backups.

### How do I configure AI?

AI features require your own API key from a provider you choose (e.g. DeepSeek, Google Gemini, or a compatible endpoint). The key stays on your Mac; your question and selected context go to the provider you choose. See the [Privacy Policy]({{ '/privacy/' | relative_url }}).

### How do I report a bug or request a feature?

Email [3303398283@qq.com](mailto:3303398283@qq.com), preferably with `[Perchslate]` in the subject. Do not attach private notes, keys, or passwords.
