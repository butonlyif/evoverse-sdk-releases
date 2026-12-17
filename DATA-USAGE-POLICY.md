# 数据使用政策 / Data Usage Policy

本政策适用于通过 Evoverse SDK 工程复盘上传功能或手动方式提交到本仓库（`butonlyif/evoverse-sdk-releases`）的工程复盘资料，包括 ZIP 包、包清单（manifest）和对应 Discussion 中的说明文字。中文在前，英文在后，内容一致。

状态：草案。SDK 一键上传功能尚未发布；本文描述的是发布后将执行的规则。

## 中文

### 1. 资料的公开属性

- 通过 SDK 一键上传的复盘资料会被**公开发布**：ZIP 包作为本仓库 GitHub Releases 的附件（<https://github.com/butonlyif/evoverse-sdk-releases/releases>），同时在 Engineering Retrospectives 分类创建一条公开 Discussion，包含说明、包 ID、SHA-256 和下载链接。
- 任何人都可以查看和下载这些资料。Evoverse 维护方无法阻止第三方复制或另行使用已公开的内容。
- 删除资料不能收回已经被第三方下载的副本。
- 请勿上传商业秘密、客户隐私、第三方受限资料、专有 RTL 或你无权公开的内容。

### 2. "匿名"的准确含义

- 匿名分享指：Discussion 和资料由 Evoverse Community Bot 代为发布，公开页面**不显示**上传者的 GitHub 账号。
- 匿名**不等于保密，也不等于不可追踪**。上传代理为保证滥用防护和审计，可能保留最少量的记录（例如上传时间、包大小、哈希），具体字段见第 6 节。
- 以 GitHub 身份公开发布时，页面会显示你的账号。
- 手动在 GitHub 网页提交的资料不具备匿名选项。

### 3. 维护方如何使用资料

Evoverse 维护方承诺：

- 仅将提交的资料用于改进 Evoverse SDK / Adapter / Skill 以及工程生成、编译、验证、调试能力，以及用于公开社区的经验共享。
- 不出售资料，不用于广告，不用于无关的产品或项目，不向无关第三方提供。
- **不将资料用于训练或微调机器学习模型，也不用于构建数据集**，除非贡献者另行明确授权。该授权独立于上传时的确认勾选，默认不授予。
- 尊重原作者和合法权利人的知识产权；提交资料不构成权利转让。
- 限定维护人员访问范围，并保留访问和处理记录。

### 4. SDK 的 ZIP 安全检查

打包前，SDK 在客户端执行以下检查，并在上传前展示完整文件清单、大小和排除原因；只有你确认的文件才会被打包。

- 默认只扫描约定的复盘资料目录，不扫描整个工作区。
- 拦截高风险文件：`.env`、私钥、Token、凭证、浏览器配置、个人目录、客户数据。
- 对可疑文本执行密钥 / 个人信息扫描；无法确定的项要求你手动确认或排除。
- 排除 `.git`、依赖目录（如 `node_modules`）、缓存、构建输出和无关的大文件。
- 保留相对目录结构，但清除绝对路径和用户名信息。
- manifest 只包含包 ID、时间、SDK 版本、Adapter / 工具版本、板卡 ID、项目类型、文件清单、SHA-256 和身份显示模式；不写入本地绝对路径、账号名或访问凭证。

上传代理在服务端再次校验：文件大小、ZIP 路径安全（拒绝路径穿越、符号链接）、压缩炸弹风险、文件类型、SHA-256 和上传速率。单包大小上限与客户端一致（100 MiB）。

具体参数：密钥扫描采用 GitHub secret scanning 规则加上常见的 API Key / Token / 私钥模式，规则清单随上传代理实现一同公布；单包大小上限 100 MiB（104,857,600 字节），单个文件上限 10 MiB（超出单文件上限的文件被排除并列出原因，超出整包上限则拒绝打包）；文件类型采用黑名单，拦截可执行文件与二进制库（exe、dll、so、dylib、lnk），脚本（sh、bat、cmd、ps1）按文本处理、经密钥 / 个人信息扫描后允许，允许文档、图片、日志和源码文本文件。

### 5. 更正与删除

如需更正或删除已发布的资料：

1. 在本仓库开一个 Issue，或邮件联系维护者：`15083908+butonlyif@users.noreply.github.com`。
2. 提供 Discussion 链接，或包 ID / SHA-256。
3. 维护者会处理 Release 附件、Discussion（编辑、关闭或删除）、索引引用和上传代理的临时文件，并留下处理记录。
4. 我们无法收回第三方已下载的副本；GitHub 页面历史和搜索引擎缓存也可能保留内容。
5. 处理期限：确认请求后 30 天内完成处理。

### 6. 保留

- Release 附件：随对应的复盘 Discussion 保留，直到作者申请删除或维护者依据行为准则处理。附件按月或按季度归组到 Release 中。
- 上传代理临时文件：按最短必要时间清除，具体时长 24 小时。
- 上传代理审计记录（用于滥用防护，可能含上传时间、包大小、哈希等最少信息）：保留期限 90 天。
- 维护者的访问和处理记录：保留期限 1 年。
- 安全事件按 `SECURITY.md` 处理。

### 7. 政策变更

政策变更会在 Announcements 分类公布。变更只适用于公布之后的新上传；已上传资料按上传时的政策执行，法律法规或安全需要除外。

## English

This policy covers engineering retrospective materials submitted to this repository (`butonlyif/evoverse-sdk-releases`) through the Evoverse SDK retrospective upload feature or manually, including the ZIP package, the package manifest and the description text of the corresponding Discussion.

Status: draft. The SDK one-click upload feature has not shipped yet; this document describes the rules that will apply once it does.

### 1. Public nature of the materials

- Retrospective materials uploaded through the SDK are **published publicly**: the ZIP becomes an asset of this repository's GitHub Releases (<https://github.com/butonlyif/evoverse-sdk-releases/releases>), and a public Discussion is created in the Engineering Retrospectives category containing the description, package id, SHA-256 and download link.
- Anyone can view and download these materials. The Evoverse maintainers cannot prevent third parties from copying or otherwise using published content.
- Removing materials cannot recall copies that third parties have already downloaded.
- Do not upload trade secrets, customer private data, third-party restricted material, proprietary RTL or content you are not allowed to publish.

### 2. What "anonymous" means

- Anonymous sharing means the Discussion and materials are posted by the Evoverse Community Bot and the public page does **not** display the uploader's GitHub account.
- Anonymous does **not** mean confidential, and does **not** mean untraceable. The upload proxy may keep minimal records for abuse prevention and auditing (for example upload time, package size, hash); see section 6 for details.
- When you publish under your GitHub identity, the page shows your account.
- Materials submitted manually on the GitHub website have no anonymous option.

### 3. How the maintainers use the materials

The Evoverse maintainers commit to:

- Using submitted materials only to improve the Evoverse SDK / Adapters / Skills and their engineering generation, compile, verification and debugging capabilities, and for public community experience sharing.
- Not selling the materials, not using them for advertising, not using them for unrelated products or projects, and not providing them to unrelated third parties.
- **Not using the materials to train or fine-tune machine-learning models and not using them to build datasets**, unless the contributor gives separate, explicit authorization. That authorization is separate from the confirmation ticked at upload time and is not granted by default.
- Respecting the intellectual property rights of the original authors and lawful rights holders; submitting materials does not transfer any rights.
- Limiting maintainer access and keeping access and processing records.

### 4. The SDK's ZIP safety check

Before packaging, the SDK runs the following checks on the client and shows the complete file list, sizes and exclusion reasons before upload; only the files you confirm are packaged.

- By default only the agreed retrospective directories are scanned, never the whole workspace.
- High-risk files are blocked: `.env`, private keys, tokens, credentials, browser profiles, personal directories, customer data.
- Suspicious text is scanned for secrets / personal information; items that cannot be classified require your manual confirmation or exclusion.
- `.git`, dependency directories (such as `node_modules`), caches, build outputs and unrelated large files are excluded.
- The relative directory structure is preserved, but absolute paths and user names are stripped.
- The manifest contains only the package id, time, SDK version, Adapter / tool versions, board id, project type, file list, SHA-256 and identity display mode; local absolute paths, account names and access credentials are never written.

The upload proxy validates again on the server: file size, ZIP path safety (path traversal and symbolic links are rejected), compression-bomb risk, file types, SHA-256 and upload rate. The per-package size limit matches the client (100 MiB).

Parameters: secret scanning follows the GitHub secret scanning rules plus common API key / token / private-key patterns, and the rule list is published together with the upload proxy implementation; the per-package size limit is 100 MiB (104,857,600 bytes) and the per-file limit is 10 MiB (files above the per-file limit are excluded with the reason shown; a package above the limit is rejected); file types use a denylist that blocks executables and binary libraries (exe, dll, so, dylib, lnk), treats scripts (sh, bat, cmd, ps1) as text and allows them after the secret / personal-information scan, and allows documents, images, logs and source text files.

### 5. Correction and removal

To request correction or removal of published materials:

1. Open an Issue on this repository, or contact the maintainers by email at `15083908+butonlyif@users.noreply.github.com`.
2. Provide the Discussion link, or the package id / SHA-256.
3. The maintainers handle the Release asset, the Discussion (edit, close or delete), index references and the upload proxy's temporary files, and keep a processing record.
4. We cannot recall copies that third parties have already downloaded; GitHub page history and search engine caches may also retain content.
5. Processing time: within 30 days after the request is acknowledged.

### 6. Retention

- Release assets: kept together with the corresponding retrospective Discussion until the author requests removal or the maintainers act under the Code of Conduct. Assets are grouped into Releases by month or quarter.
- Upload proxy temporary files: deleted after the shortest necessary time; the exact duration is 24 hours.
- Upload proxy audit records (used for abuse prevention; may contain minimal information such as upload time, package size and hash): retention period 90 days.
- Maintainer access and processing records: retention period 1 year.
- Security incidents are handled per `SECURITY.md`.

### 7. Policy changes

Policy changes are announced in the Announcements category. Changes apply only to uploads made after the announcement; already uploaded materials stay under the policy in force at upload time, unless law or security requires otherwise.
