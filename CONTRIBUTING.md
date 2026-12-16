# 参与指南 / Contributing Guide

Evoverse 社区论坛位于本仓库的 GitHub Discussions：<https://github.com/butonlyif/evoverse-sdk-releases/discussions>
浏览不需要登录；发帖、回复和上传需要 GitHub 账号。中文和英文都欢迎。中文在前，英文在后，内容一致。

## 中文

### 1. 社区的用途与边界

- 这里用于提问、分享经验、展示项目和提交工程复盘，也是 SDK 改进需求的来源之一。
- 社区讨论不是 SDK 的规范事实：只有维护者确认并转换为正式 Issue、文档或设计变更后，才成为正式内容。
- 社区参与是自愿的，不承诺技术支持 SLA；响应预期见 `MAINTAINERS.md`。
- 行为规范见 `CODE_OF_CONDUCT.md`；上传复盘资料的规则见 `DATA-USAGE-POLICY.md`；安全问题见 `SECURITY.md`，不要公开张贴漏洞。

### 2. 分类导航

| 分类 | 用途 |
|---|---|
| Announcements | 维护者发布公告；发帖权限由维护者控制 |
| Getting Started | 安装、环境配置、第一次使用 |
| FPGA Engineering | FPGA 设计、RTL、Efinity 工具链、时序、调试 |
| SoC & AI Engineering | RK3588 等 SoC 侧开发、BSP、AI 部署 |
| Hardware & Catalog | 板卡、载板、Jacket、接口、Catalog 数据 |
| Q&A | 具体技术问题与报错排查 |
| Project Showcase | 展示你做出来的项目 |
| Engineering Retrospectives | 工程复盘资料与经验 |
| Ideas & Development | 产品建议与改进讨论 |

### 3. 如何提问（Q&A）

发帖前先搜索已有讨论。提问时请包含：

1. SDK 版本：命令行运行 `evoverse --version`，或查看 IDE 中 Welcome 页面显示的版本。
2. 板卡 ID：`evoverse info <board-id>`；Catalog 位置与同步状态：`evoverse catalog status --json`。
3. 工具链版本：Efinity 版本、RK3588 工具链 / BSP 版本（如涉及）、Python、Node、IDE（Trae CN 或 VS Code）和操作系统。
4. 最小复现：从新建工程到问题出现的最短步骤；能附最小工程更好。
5. 预期结果与实际结果。
6. 日志：相关的构建、编译、仿真日志片段。张贴前删除 Token、密钥、密码、内部地址和客户数据。

问题解决后，请把有用的回复标记为答案（Q&A 分类的 "Mark as answer"），方便后来者。

### 4. 报告 Bug 与提出建议

- Bug：在 Q&A 或对应的工程分类发帖，标题以 `[Bug]` 开头，并按第 3 节提供信息。维护者确认后会加上 `bug` 标签，并按需转换为 Issue。
- 安全问题：不要在 Discussions 发帖，按 `SECURITY.md` 私密报告。
- 建议：在 Ideas & Development 发帖，标题以 `[Idea]` 开头，说明使用场景、当前痛点和期望效果。维护者会加上 `feature` 或 `sdk-improvement` 标签。

### 5. 分享项目（Project Showcase）

说明项目目标、使用的板卡与硬件、技术栈、图片或视频、代码仓库链接与许可证，并如实说明哪些部分已经验证（仅编译通过、已烧录、已在板上测试）。

### 6. 提交工程复盘（Engineering Retrospectives）

复盘资料能帮助 Evoverse 团队发现 Agent 理解、RTL / 工程生成、编译验证、调试和 Adapter 流程中的问题，也让其他开发者少走弯路。

通过 SDK 一键上传（功能发布后）：

1. 在 IDE 的 Welcome 页面进入 Community，选择提交工程复盘。
2. SDK 只扫描约定的复盘目录，展示完整文件清单、大小和排除原因；密钥、凭证等高风险文件会被拦截，你可以手动增删文件。
3. 勾选两项确认：你有权公开这些资料；你已阅读并同意 `DATA-USAGE-POLICY.md`。
4. 选择身份：以你的 GitHub 身份公开，或匿名分享（由 Evoverse Community Bot 代为发布，公开页面不显示你的 GitHub 账号；匿名不等于不可追踪）。
5. SDK 把 ZIP 发布到本仓库的 GitHub Releases，并在 Engineering Retrospectives 创建一条 Discussion，包含说明、包 ID、SHA-256 和下载链接。

功能发布前，可以手动提交：在 Engineering Retrospectives 发帖，写明背景、环境（SDK 版本、板卡 ID、工具链）、过程、结果与经验，把资料打成 ZIP 作为附件上传。附件过大时请在帖中说明，由维护者通过邮件告知上传方式。上传前请自行删除密钥、凭证、客户数据和专有 RTL。

### 7. 不要张贴的内容

- 访问令牌、API Key、私钥、密码。
- 客户保密数据、商业秘密、第三方受限资料、专有 RTL，或你无权公开的代码。
- 他人个人信息（住址、电话、邮箱等）。

### 8. 语言

中文或英文都可以，不要求翻译。如果你愿意在中文帖子里附一段英文摘要，会帮助更多开发者参与，但这不是必须的。

### 9. 维护者如何分诊

1. 维护者定期巡检新帖，补充标签（`bug`、`feature`、`documentation`、`sdk-improvement`），必要时移动分类。
2. 需要修改 SDK 的内容由维护者转换为 Issue，进入设计、实现、测试流程，并在原讨论中回链。
3. 修复发布后，维护者回到原讨论说明版本和结果。
4. 长期无活动的讨论可能被关闭以保持列表整洁，时限见 `MAINTAINERS.md`。
5. 本仓库的 Issues 已启用，可以直接开 Issue。

## English

### 1. Purpose and boundaries of the community

- This is the place to ask questions, share experience, showcase projects and submit engineering retrospectives; it is also one of the sources of SDK improvement requests.
- Community discussions are not SDK specification facts: content becomes official only after maintainers confirm it and convert it into a formal Issue, document or design change.
- Participation is voluntary and no support SLA is promised; response expectations are in `MAINTAINERS.md`.
- Behavior is governed by `CODE_OF_CONDUCT.md`; rules for uploaded retrospective materials are in `DATA-USAGE-POLICY.md`; security issues are handled per `SECURITY.md`. Do not post vulnerabilities publicly.

### 2. Categories

| Category | Use it for |
|---|---|
| Announcements | Maintainer announcements; posting is controlled by maintainers |
| Getting Started | Installation, environment setup, first use |
| FPGA Engineering | FPGA design, RTL, Efinity toolchain, timing, debugging |
| SoC & AI Engineering | SoC-side development such as RK3588, BSP, AI deployment |
| Hardware & Catalog | Boards, carriers, jackets, interfaces, Catalog data |
| Q&A | Specific technical questions and troubleshooting |
| Project Showcase | Show what you have built |
| Engineering Retrospectives | Engineering retrospective materials and lessons |
| Ideas & Development | Product suggestions and improvement discussions |

### 3. How to ask a question (Q&A)

Search existing discussions before posting. Please include:

1. SDK version: run `evoverse --version` on the command line, or read the version shown on the Welcome page in your IDE.
2. Board id: `evoverse info <board-id>`; Catalog location and sync state: `evoverse catalog status --json`.
3. Toolchain versions: Efinity version, RK3588 toolchain / BSP version (if relevant), Python, Node, IDE (Trae CN or VS Code) and operating system.
4. Minimal reproduction: the shortest steps from a fresh project to the problem; a minimal project is even better.
5. Expected result and actual result.
6. Logs: relevant build, compile or simulation log excerpts. Remove tokens, keys, passwords, internal addresses and customer data before posting.

Once your question is answered, mark the helpful reply as the answer ("Mark as answer" in the Q&A category) so others can find it.

### 4. Reporting bugs vs. proposing ideas

- Bug: post in Q&A or the matching engineering category with a title starting with `[Bug]`, providing the information from section 3. Once confirmed, maintainers add the `bug` label and convert it into an Issue when needed.
- Security issue: do not post in Discussions; report privately per `SECURITY.md`.
- Idea: post in Ideas & Development with a title starting with `[Idea]`, describing the use case, the current pain point and the expected outcome. Maintainers add the `feature` or `sdk-improvement` label.

### 5. Sharing a project (Project Showcase)

Describe the goal, the board and hardware used, the technology stack, pictures or video, a link to the code repository and its license, and state honestly what has been verified (compile only, programmed, tested on the board).

### 6. Submitting an engineering retrospective

Retrospective materials help the Evoverse team find problems in Agent understanding, RTL / project generation, compile verification, debugging and Adapter flows, and help other developers avoid the same pitfalls.

One-click upload through the SDK (once the feature is shipped):

1. Open Community on the Welcome page in your IDE and choose to submit an engineering retrospective.
2. The SDK scans only the agreed retrospective directories and shows the complete file list, sizes and exclusion reasons; high-risk files such as keys and credentials are blocked, and you can add or remove files manually.
3. Tick two confirmations: you have the right to publish these materials; you have read and agree to `DATA-USAGE-POLICY.md`.
4. Choose an identity: publish under your GitHub identity, or share anonymously (posted by the Evoverse Community Bot; the public page does not show your GitHub account. Anonymous does not mean untraceable).
5. The SDK publishes the ZIP to this repository's GitHub Releases and creates a Discussion in Engineering Retrospectives containing the description, package id, SHA-256 and download link.

Until the feature ships, you may submit manually: post in Engineering Retrospectives with the background, environment (SDK version, board id, toolchain), process, outcome and lessons, and attach your materials as a ZIP. If the attachment is too large, say so in the post and the maintainers will tell you how to deliver it by email. Remove keys, credentials, customer data and proprietary RTL before uploading.

### 7. What not to post

- Access tokens, API keys, private keys, passwords.
- Customer-confidential data, trade secrets, third-party restricted material, proprietary RTL, or code you are not allowed to publish.
- Other people's personal information (home address, phone number, email, etc.).

### 8. Language

Chinese or English are both welcome; no translation is required. Adding a short English summary to a Chinese post helps more developers take part, but it is not mandatory.

### 9. How maintainers triage

1. Maintainers review new posts regularly, add labels (`bug`, `feature`, `documentation`, `sdk-improvement`) and move categories when needed.
2. Content that requires an SDK change is converted by maintainers into an Issue, enters the design / implementation / test workflow, and the Issue is linked back to the original discussion.
3. After a fix is released, maintainers return to the original discussion and state the version and outcome.
4. Discussions inactive for a long period may be closed to keep the list tidy; the time limit is in `MAINTAINERS.md`.
5. Issues are enabled on this repository and can be opened directly.
