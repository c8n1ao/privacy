---
description: "Privacy Policy for the Dorsal Fin (背鳍记账) app."
---
# 隐私政策 / Privacy Policy

**Dorsal Fin · 背鳍记账**

最后更新 / Last updated: 2026年12月 / December 2026

---

## 中文版

### 总览

背鳍记账（Dorsal Fin）是一款本地优先的个人记账应用。你的账目数据默认只存储在你自己的设备上，我们不运营任何用于收集你财务数据的服务器。应用不要求注册账号，不收集你的姓名、邮箱、电话或任何联系方式。

### 我们存储在设备上的数据

- 你的账本、账户、交易、预算、标签、借贷记录全部存储在你设备本地的 SQLite 数据库中。
- 所有数据经 **AES-256** 加密后存储；加密密钥保存在操作系统安全存储中（iOS/macOS：钥匙串 Keychain；Android：EncryptedSharedPreferences）。
- 如你启用生物识别解锁（Face ID、Touch ID 或指纹），认证由操作系统完成，我们无法访问你的生物识别数据。
- 语言、主题、通知时间等偏好设置仅保存在本地，不上传。

### iCloud 备份（可选，iOS / macOS）

- 你可选择将数据备份到 iCloud 私有数据库（CloudKit）。备份数据在离开设备前已经过 AES-256 加密，Apple 服务器上仅保存密文，无法解读内容。
- 加密密钥存储在你的系统钥匙串（Keychain）中，并通过 iCloud 钥匙串在你的 Apple 设备间同步（端到端加密，Apple 无法读取密钥内容）；密钥不会以其他形式上传。
- 你也可以在应用内导出加密的备份密钥，用于在新设备上恢复数据；该密钥仅由你本人保管。
- 数据恢复（从 iCloud 恢复或导入备份文件）由你主动触发，应用不会自动上传或下载。

### 广告

- 应用内展示的广告（横幅与开屏广告）由 Google AdMob 提供，用于支持应用免费使用。
- 我们请求的是**非个性化广告**：广告不基于你的行为、兴趣或历史进行定向。应用不请求 App Tracking Transparency 授权，不访问广告标识符（IDFA）。
- AdMob SDK 为实现广告投放与频次控制，可能收集设备标识符与广告展示相关的使用数据，此类数据不与你的身份关联。详见 Google 隐私政策：https://policies.google.com/privacy
- 广告数据与你的记账数据完全隔离——AdMob 无法访问你的账目内容。

### 我们不收集的数据

- 无埋点、无行为分析、无崩溃收集 SDK。
- 不收集位置、浏览历史、搜索历史、健康数据。
- 你的财务数据不上传、不分析、不共享、不用于广告。

### 数据删除

- 应用内删除单条记录即时生效；卸载应用将删除全部本地数据。
- 若已启用 iCloud 备份，可在 iOS 设置中管理本应用的 iCloud 数据（包括删除备份）。

### 儿童隐私

本应用不面向 13 岁以下儿童，也不会有意收集儿童的个人信息。

### 政策变更

本政策如有更新，我们将在应用新版本发布时同步修订本页面，并更新生效日期。

### 联系我们

如对本政策有任何疑问，请联系：

📧 micheliafigo2888@gmail.com

---

## English Version

### Overview

Dorsal Fin is a local-first personal finance app. Your financial records are stored on your own device by default. We do not operate any server that collects your financial data. No account registration is required — we do not collect your name, email, phone number, or any contact information.

### Data Stored on Your Device

- Your books, accounts, transactions, budgets, tags, and loans are stored in a local SQLite database on your device.
- All data is encrypted with **AES-256** before storage; encryption keys are kept in the operating system's secure storage (iOS/macOS: Keychain; Android: EncryptedSharedPreferences).
- If you enable biometric unlock (Face ID, Touch ID, or fingerprint), authentication is handled by your operating system; we cannot access your biometric data.
- Language, theme, and reminder preferences are stored locally only and never uploaded.

### iCloud Backup (Optional, iOS / macOS)

- You may choose to back up your data to your iCloud private database (CloudKit). Backup data is encrypted with AES-256 before leaving your device; only ciphertext is stored on Apple's servers.
- The encryption key is stored in your system Keychain and syncs across your Apple devices via iCloud Keychain (end-to-end encrypted; Apple cannot read it). It is never uploaded in any other form.
- You may also export an encrypted backup key from the app to restore data on a new device; that key is held only by you.
- Restoring data (from iCloud or from an imported backup file) is triggered by you; the app never uploads or downloads automatically.

### Advertising

- Ads shown in the app (banner and app-open ads) are provided by Google AdMob to keep the app free.
- We request **non-personalized ads only**: ads are not targeted based on your behavior, interests, or history. The app does not request App Tracking Transparency authorization and does not access the advertising identifier (IDFA).
- The AdMob SDK may collect device identifiers and ad-impression usage data to deliver ads and manage frequency. This data is not linked to your identity. See Google's privacy policy: https://policies.google.com/privacy
- Ad data is fully isolated from your financial records — AdMob cannot access your ledger content.

### Data We Do Not Collect

- No analytics, no behavioral tracking, no crash-reporting SDKs.
- No location, browsing history, search history, or health data.
- Your financial data is never uploaded, analyzed, shared, or used for advertising.

### Data Deletion

- Deleting a record in the app takes effect immediately; uninstalling the app deletes all local data.
- If iCloud backup is enabled, you can manage this app's iCloud data (including deleting the backup) in your iOS Settings.

### Children's Privacy

This app is not directed to children under 13, and we do not knowingly collect personal information from children.

### Changes to This Policy

If this policy changes, we will update this page with the release of the corresponding app version and revise the effective date.

### Contact

For questions about this policy, contact:

📧 micheliafigo2888@gmail.com
