---
layout: default
title: Perchslate Support
permalink: /support/
---

# Perchslate 支持 / Support

## 中文

### 联系支持

请发邮件至 [3303398283@qq.com](mailto:3303398283@qq.com)，并在邮件中提供：

- Perchslate 版本和 build 号（应用「关于」窗口可查看）；
- macOS 版本与机型；
- 问题描述、复现步骤、错误信息或截图；
- 若问题与 AI / WebDAV / 同步有关，请说明是哪个服务（不要发送 API Key、密码或私密文档）。

### 常见问题

#### 截图或录屏没有画面 / 反复询问权限

打开 **系统设置 → 隐私与安全性 → 录屏与系统录音**，确认 `/Applications/Perchslate.app` 已打开。若列表里出现多个旧的 Perchslate 测试条目，保留正式版这一项并删除旧条目：

```bash
tccutil reset ScreenCapture com.chenjincheng.perchslate
```

然后重新打开正式版并按提示授权。若同时使用 AppStoreTest 等测试版本，每个构建身份都可能各自出现一条权限记录。

#### 麦克风 / 摄像头无法使用

在 **系统设置 → 隐私与安全性 → 麦克风 / 摄像头** 中允许 Perchslate，然后退出并重新打开应用。

#### 长截图不滚动

长截图需要 **辅助功能** 权限：系统设置 → 隐私与安全性 → 辅助功能 → 打开 Perchslate。

#### 如何备份数据

Perchslate 的数据默认保存在本机。可在应用内导出/备份，或配置你拥有的 WebDAV / 同步服务器。我们不运营云端存储，也不会收到你的备份。

#### AI 功能如何配置

AI 功能需要你自己提供并配置服务商的 API Key（例如 DeepSeek / Google Gemini，或兼容端点）。API Key 仅保存在本机；使用时的提问和所选资料会发送给你选择的 AI 服务商。详细说明见[隐私政策]({{ '/privacy/' | relative_url }})。

#### 如何反馈问题或提功能建议

发送邮件到 [3303398283@qq.com](mailto:3303398283@qq.com)，标题建议以 `[Perchslate]` 开头。请不要在邮件中附上你的私人笔记、密钥或密码。

---

## English

### Contact support

Email [3303398283@qq.com](mailto:3303398283@qq.com) and include:

- Perchslate version and build number (App → About);
- macOS version and Mac model;
- a description, steps to reproduce, error message, or screenshot;
- for AI / WebDAV / sync issues, name the service (do **not** send API keys, passwords, or private documents).

### FAQ

#### Screen recording is blank or permission keeps being requested

Open **System Settings → Privacy & Security → Screen & System Audio Recording** and confirm `/Applications/Perchslate.app` is enabled. If multiple old Perchslate test entries appear, keep the main app entry and remove the old ones:

```bash
tccutil reset ScreenCapture com.chenjincheng.perchslate
```

Then open the main app again and grant access. Test builds such as AppStoreTest may each have their own permission entry.

#### Microphone or camera does not work

Allow Perchslate in **System Settings → Privacy & Security → Microphone / Camera**, then quit and reopen the app.

#### Scrolling capture will not scroll

Scrolling capture needs **Accessibility** permission: System Settings → Privacy & Security → Accessibility → enable Perchslate.

#### How do I back up my data?

Perchslate stores data locally by default. Use the App's export/backup features, or configure a WebDAV/sync server you control. We do not operate cloud storage and do not receive your backups.

#### How do I configure AI?

AI features require your own API key from a provider you choose (e.g. DeepSeek, Google Gemini, or a compatible endpoint). The key stays on your Mac; your question and selected context go to the provider you choose. See the [Privacy Policy]({{ '/privacy/' | relative_url }}).

#### How do I report a bug or request a feature?

Email [3303398283@qq.com](mailto:3303398283@qq.com), preferably with `[Perchslate]` in the subject. Do not attach private notes, keys, or passwords.
