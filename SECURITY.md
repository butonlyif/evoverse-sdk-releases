# 安全政策 / Security Policy

中文在前，英文在后，内容一致。

## 中文

### 支持的版本

只支持最新发布的 SDK 版本。请在 <https://github.com/butonlyif/evoverse-sdk-releases/releases> 查看并升级到最新版本后再报告问题。

SDK 发布包包含 SDK 扩展、efinity-adapter、rk3588-adapter 和随附的 CLI 工具，它们都属于支持范围。

以下不属于本项目的维护范围，请向各自厂商报告：Efinity 工具链、RK3588 工具链与 BSP、Python、Node、IDE（Trae CN 或 VS Code）和操作系统。但如果 SDK 以不安全的方式配置或调用这些工具，那属于 SDK 的问题。

### 哪些情况属于安全问题

属于范围：

- SDK 扩展或随附 CLI 执行了非预期的命令，或在工作区之外读写文件。
- 泄露密钥：Token 被写入日志、工程文件、Webview 或复盘包清单。
- 复盘打包时，本应被拦截的密钥、凭证、绝对路径或个人数据被打进 ZIP。
- 上传代理接受路径穿越、符号链接或压缩炸弹的 ZIP，或可被绕过鉴权、速率限制，或被用于向 Releases 写入任意内容。
- 打开恶意的工程文件或 Catalog 内容时，SDK 执行了任意代码。
- 发布的 Release 附件（ZIP 或 VSIX）被篡改，或与公布的哈希不一致。
- 随附的第三方依赖中存在的漏洞。

不属于范围：

- Efinity、RK3588 工具链 / BSP、IDE、操作系统等第三方工具自身的漏洞。
- 需要物理接触用户未锁定的机器，或需要用户主动攻击自己的配置才能触发的问题。
- 没有可演示影响的一般性"建议加固"。
- 社区行为问题（见 `CODE_OF_CONDUCT.md`）和资料删除请求（见 `DATA-USAGE-POLICY.md`）。

### 如何报告

- **不要在 Discussions、Issues、Pull Request 或提交记录中公开张贴漏洞细节。**
- 请通过 GitHub 私密漏洞报告（Private vulnerability reporting）报告：<https://github.com/butonlyif/evoverse-sdk-releases/security/advisories/new>。报告内容只有维护者可见。
- 报告时请包含：受影响的 SDK 版本、涉及的组件（SDK 扩展 / efinity-adapter / rk3588-adapter / CLI / 上传代理）、问题描述、复现步骤、实际影响、已删除密钥的日志或截图、建议的修复方式（如有），以及你是否知道该问题已被公开利用。
- 请勿在他人系统上测试，也不要用包含真实密钥的 ZIP 作为概念验证。
- 维护者确认收到的时限：3 个工作日；修复目标时限：30 天内修复或提供缓解措施。
- 修复后会发布新版本，并在发布说明中公告。

## English

### Supported versions

Only the latest published SDK version is supported. Check <https://github.com/butonlyif/evoverse-sdk-releases/releases> and upgrade to the latest version before reporting an issue.

The SDK release includes the SDK extension, efinity-adapter, rk3588-adapter and the bundled CLI tools; all of them are in scope.

The following are not maintained by this project and should be reported to their respective vendors: the Efinity toolchain, RK3588 toolchain and BSP, Python, Node, the IDE (Trae CN or VS Code) and the operating system. If the SDK configures or invokes those tools in an unsafe way, however, that is an SDK issue.

### What counts as a security issue

In scope:

- The SDK extension or bundled CLI executing unintended commands, or reading and writing files outside the workspace.
- Leaking secrets: tokens written to logs, project files, the Webview or retrospective package manifests.
- Keys, credentials, absolute paths or personal data that should have been blocked ending up in a retrospective ZIP.
- The upload proxy accepting ZIP packages with path traversal, symbolic links or compression bombs, or allowing authentication or rate limits to be bypassed, or being usable to write arbitrary content to Releases.
- The SDK executing arbitrary code when opening a malicious project file or Catalog content.
- Published Release assets (ZIP or VSIX) being tampered with or not matching the published hash.
- Vulnerabilities in bundled third-party dependencies.

Out of scope:

- Vulnerabilities in third-party tools such as Efinity, the RK3588 toolchain / BSP, the IDE or the operating system.
- Issues that require physical access to the user's unlocked machine or the user attacking their own configuration.
- General "hardening suggestions" without a demonstrable impact.
- Community conduct matters (see `CODE_OF_CONDUCT.md`) and data removal requests (see `DATA-USAGE-POLICY.md`).

### How to report

- **Do not post vulnerability details publicly in Discussions, Issues, Pull Requests or commits.**
- Report privately through GitHub private vulnerability reporting: <https://github.com/butonlyif/evoverse-sdk-releases/security/advisories/new>. Only the maintainers can see the report.
- Please include: the affected SDK version, the component involved (SDK extension / efinity-adapter / rk3588-adapter / CLI / upload proxy), a description, reproduction steps, the actual impact, logs or screenshots with secrets removed, a suggested fix if you have one, and whether you know of public exploitation of the issue.
- Do not test on systems you do not own, and do not use a ZIP containing real secrets as a proof of concept.
- Acknowledgement of security reports: within 3 business days; fix target: within 30 days, either fixed or mitigated.
- Once a fix is available a new version is published and announced in the release notes.
