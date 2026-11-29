# Precautions and Privacy Notice

**[简体中文](注意事项与隐私说明.md) | [English](PRECAUTIONS.en.md)**

This notice applies to Little Sailboat v2.0.5 (macOS and Windows).

## 1. Scope and Boundaries

- Little Sailboat is an independent desktop environment and network management tool. It is not an official Anthropic product and has no affiliation or partnership with Anthropic.
- The software does not provide, bundle, or sell proxy nodes, subscriptions, or third-party accounts. Please prepare a compliant network environment yourself before use.
- While isolation and fail-closed controls help reduce environment mismatch risks, account standing remains subject to the service provider's current policies and your actual usage.

## 2. Local Settings and Restoration

- **Automatic Snapshot and Restore**: Before enabling protection, the app captures a snapshot of your original network settings. Stopping protection or using One-Click Restore in Settings restores your system proxy, network, timezone, and CLI configuration.
- **System Authorization**: System-level actions such as enabling the virtual adapter (TUN) or synchronizing the system timezone may prompt for administrator permission when required.
- **Account Cleanup Notice**: The Post-Ban Cleanup tool in Settings removes local credentials, caches, and environment records for the selected account. Confirm you no longer need that local data before running it.

## 3. Privacy and Data Collection

- **Sensitive Data Stays Local**: Your account credentials, chat contents, subscription URLs, node lists, and original public IP are processed and stored strictly on your device and are never uploaded to any remote server.
- **Anonymous Usage Statistics**: To improve stability, the client sends only anonymized basic telemetry (such as app version and OS platform) containing no personal identity or business data. You can disable Send Anonymous Usage Statistics anytime under Settings → Privacy Policy to stop reporting immediately.
- **Log Sanitization**: Diagnostic logs are stored locally. Before sharing logs in an issue report, remove any personal directory paths, keys, or subscription links.

## 4. External Network Requests

During latency checks, exit region verification, or update checks, the client issues read-only requests to public IP geolocation APIs and GitHub Releases. Those external services can see the outbound IP used for that request.

## 5. Platform Notes

- The macOS release is locally signed. If macOS Gatekeeper prompts on first launch, open System Settings → Privacy & Security and click Open Anyway.
- For questions or bug reports, please open an issue on the [GitHub Issues](https://github.com/zhongyuanl/xiaofanchuan/issues) page.
