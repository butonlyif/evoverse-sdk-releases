# 维护者指南 / Maintainers

中文在前，英文在后，内容一致。

## 中文

### 1. 角色

| 角色 | 权限 | 说明 |
|---|---|---|
| 维护者 Maintainer | 仓库设置、Release 发布、标签、分类配置、政策文件 | 对仓库治理负最终责任 |
| 版主 Moderator | Discussions 管理（标签、移动分类、关闭、锁定） | 执行行为准则的第一线，升级给维护者 |
| 社区成员 Community member | 浏览、发帖、回复 | 自愿参与 |

角色通过 GitHub 协作者和团队分配。当前协作者只有仓库所有者 butonlyif（兼任维护者），尚未设置团队和版主；名单变更后同步更新本文件。

### 2. 职责

维护者：

- 巡检新帖，添加标签（`bug`、`feature`、`documentation`、`sdk-improvement`），必要时移动分类。
- 把确认需要修改 SDK 的讨论转换为 Issue，进入设计、实现、测试流程；在原讨论中回链；修复发布后回到原讨论说明版本和结果。
- 审核工程复盘 Discussion；处理资料更正与删除请求，按 `DATA-USAGE-POLICY.md` 操作并留下处理记录。
- 按 `SECURITY.md` 处理安全报告。
- 维护社区政策文件；政策变更在 Announcements 公布。
- 对违反行为准则的行为做出警告、临时封禁或永久封禁的决定。

版主：

- 日常巡检：移动分类、添加标签、把重复问题合并并链接到原帖、关闭长期无活动的讨论。
- 回答或引导问题；把需要 SDK 变更的帖子升级给维护者。
- 只在必要时锁定激烈争论的帖子，并说明原因。
- 把行为准则举报私下转交维护者；不公开讨论举报内容。

### 3. 行为

- 维护者和版主同样遵守 `CODE_OF_CONDUCT.md`，并保持耐心和专业。
- 执行行为准则使用 Contributor Covenant 的处理阶梯：纠正、警告、临时封禁、永久封禁。处理决定和理由私下记录。
- 举报人的身份和举报内容保密；不向被举报者透露举报人。
- 与举报或争议有利益关系时，交由另一位维护者处理。

### 4. 响应预期

社区由志愿者维护，以下是目标，不是保证。

| 事项 | 目标时限 |
|---|---|
| 新讨论首次回应 | 3 个工作日 |
| Q&A 首次回应 | 2 个工作日 |
| 行为准则举报确认 | 2 个工作日 |
| 安全报告确认 | 3 个工作日 |
| 资料删除请求确认与处理 | 3 个工作日内确认，30 天内处理 |
| 无活动讨论关闭 | 30 天无活动 |

### 5. 升级路径

1. 社区成员向版主反馈：使用 GitHub 的举报功能，或联系 `15083908+butonlyif@users.noreply.github.com`。
2. 版主升级给维护者：超出纠正级别的行为准则执行、安全问题、资料删除请求、内容争议。
3. 维护者升级给仓库所有者（butonlyif）：知识产权投诉、法律事项、跨仓库决策、永久封禁的申诉。
4. GitHub 平台层面的问题使用 GitHub 自带的举报渠道。

申诉：在被处理决定后的 30 天内联系 `15083908+butonlyif@users.noreply.github.com`，由未参与原决定的维护者复核。

## English

### 1. Roles

| Role | Permissions | Notes |
|---|---|---|
| Maintainer | Repository settings, Release publishing, labels, category configuration, policy documents | Final responsibility for repository governance |
| Moderator | Discussions management (labels, category moves, closing, locking) | First line for Code of Conduct enforcement; escalates to maintainers |
| Community member | Browse, post, reply | Voluntary participation |

Roles are assigned through GitHub collaborators and teams. Currently the only collaborator is the repository owner butonlyif (also maintainer); no teams or moderators have been appointed yet. This file is updated whenever the list changes.

### 2. Responsibilities

Maintainers:

- Review new posts, add labels (`bug`, `feature`, `documentation`, `sdk-improvement`) and move categories when needed.
- Convert discussions that require an SDK change into Issues that enter the design / implementation / test workflow; link back to the original discussion; after a fix is released, return to the discussion and state the version and outcome.
- Review engineering retrospective Discussions; handle correction and removal requests per `DATA-USAGE-POLICY.md` and keep a processing record.
- Handle security reports per `SECURITY.md`.
- Maintain the community policy documents; announce policy changes in Announcements.
- Decide on warnings, temporary bans and permanent bans for Code of Conduct violations.

Moderators:

- Daily patrol: move categories, add labels, merge duplicate questions with a link to the original post, close discussions inactive for a long period.
- Answer or route questions; escalate posts that need an SDK change to maintainers.
- Lock heated threads only when necessary, and state the reason.
- Pass Code of Conduct reports to maintainers privately; do not discuss reports publicly.

### 3. Conduct

- Maintainers and moderators follow `CODE_OF_CONDUCT.md` as well, and stay patient and professional.
- Code of Conduct enforcement uses the Contributor Covenant ladder: correction, warning, temporary ban, permanent ban. Decisions and reasons are recorded privately.
- Reporter identity and report content are kept confidential; the reporter is never disclosed to the reported person.
- When involved in a report or dispute, hand it over to another maintainer.

### 4. Response expectations

The community is maintained by volunteers; the following are targets, not guarantees.

| Item | Target |
|---|---|
| First response to new discussions | 3 business days |
| First response to Q&A | 2 business days |
| CoC report acknowledgement | 2 business days |
| Security report acknowledgement | 3 business days |
| Removal request acknowledgement and processing | Acknowledged within 3 business days, processed within 30 days |
| Inactivity period before closing | 30 days without activity |

### 5. Escalation path

1. Community member to moderator: use GitHub's reporting features or contact `15083908+butonlyif@users.noreply.github.com`.
2. Moderator to maintainer: Code of Conduct enforcement beyond correction, security issues, data removal requests, content disputes.
3. Maintainer to the repository owner (butonlyif): intellectual property complaints, legal matters, cross-repository decisions, appeals of permanent bans.
4. GitHub platform-level issues use GitHub's own reporting channels.

Appeals: within 30 days after a decision, contact `15083908+butonlyif@users.noreply.github.com`; a maintainer who was not involved in the original decision reviews the case.
