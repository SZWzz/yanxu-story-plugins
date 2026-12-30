# Yanxu Story 插件

[Yanxu Story](https://github.com/SZWzz/yanxu-story) 的官方第一方插件索引。每个插件都维护在**独立的仓库**里：独立的代码、测试、版本号、CI 和 GitHub Release。本仓库只放索引和安装说明，不放插件代码。

| 插件 | 独立仓库 | 最新发布 | 说明 | 权限 |
|---|---|---|---|---|
| **Note Statistics** (`note_stats`) | [yanxu-story-plugin-note-stats](https://github.com/SZWzz/yanxu-story-plugin-note-stats) | [Releases](https://github.com/SZWzz/yanxu-story-plugin-note-stats/releases/latest) | 无界面的笔记统计与手稿健康检查，提供只读 Agent 工具 `count_words`、`story_overview`、`manuscript_health` | `log`、`agent:tools`、`story:read`、`notes:read` |
| **Open Task Search** (`search_open_tasks`) | [yanxu-story-plugin-search-open-tasks](https://github.com/SZWzz/yanxu-story-plugin-search-open-tasks) | [Releases](https://github.com/SZWzz/yanxu-story-plugin-search-open-tasks/releases/latest) | 在搜索框输入 `@task` / `@tasks` 找出未完成的复选框任务，支持到期日、优先级、标签、人员过滤和只读 Agent 工具 `list_tasks`、`task_summary` | `notes:read`、`log`、`agent:tools` |
| **Command Code Quota** (`commandcode_quota`) | [yanxu-story-plugin-commandcode](https://github.com/SZWzz/yanxu-story-plugin-commandcode) | [Releases](https://github.com/SZWzz/yanxu-story-plugin-commandcode/releases/latest) | 只读的 Command Code 余额与 5 小时 / 每周 / 每月额度页面，可在 Agent 输入框下方显示额度读数；移植自 [fuqiancheng/dsh-commandcode-quota](https://github.com/fuqiancheng/dsh-commandcode-quota) | `log`、`network`、`provider:read`、`storage`、`ui:pages` |
| **男频系统流与悬疑反转题材包** (`genre_male_system_mystery`) | [yanxu-story-plugin-male-system-mystery](https://github.com/SZWzz/yanxu-story-plugin-male-system-mystery) | [Releases](https://github.com/SZWzz/yanxu-story-plugin-male-system-mystery/releases/latest) | 官方示例题材包 #1：金手指规则 / 悬疑反转台账资料类型、章节蓝图字段槽、只读技能与知识、`on_chapter_audit` 确定性审计钩子（advisory findings，可豁免，不阻断保存） | `story:read`、`log` |
| **女频商业短篇生产包** (`genre_short_commercial`) | [yanxu-story-plugin-short-commercial](https://github.com/SZWzz/yanxu-story-plugin-short-commercial) | [Releases](https://github.com/SZWzz/yanxu-story-plugin-short-commercial/releases/latest) | 官方示例题材包 #2（纯声明式、零权限、无 Python 进程，全平台即装即用）：短篇选题与开局对比卡 / 发后数据复盘卡资料类型、短篇节拍蓝图字段、只读技能与知识 | 零权限 |

## 安装

1. 在上面表格进入插件仓库的 **Releases**，下载最新的 `.yxplugin` 包和同一 Release 中的 `SHA256SUMS`。
2. 校验下载文件：`SHA256SUMS` 里的路径带 `dist/` 前缀，把两个文件放进同一个目录后运行 `sed 's#  dist/#  #' SHA256SUMS | sha256sum -c -`（或手动比对 `sha256sum <id>-<version>.yxplugin` 的输出）。
3. 在 Yanxu Story 打开 **设置 → 插件 → 安装插件**，选择 `.yxplugin`。应用会验签并展示插件名、版本、发布者、公钥指纹和申请权限，确认后再信任并启用。

插件市场未配置时，应用会提示手动安装 `.yxplugin`，这是本地版的默认行为。宿主部署方配置了签名插件市场后，「设置 → 插件 → 发现」里也可能直接列出这些官方插件；市场是否可用以宿主的实际配置为准。

## 发布者与验签

各官方插件由同一把第一方发布者密钥（Ed25519）签名，发布包在各自仓库的 Release 工作流里生成：

- 公钥指纹：`sha256:ad6eff768d4876936325a232ef79d6eaf43c805aea0172390e5eaab1c92a4562`
- 公钥（base64）：`5U6G6ArcPp/Fg4a4AmzgfyVN5MS7Yb/ByFZBq0QRc2g=`

私钥只保存在维护者本机和各插件仓库的加密 Actions secret `PLUGIN_SIGNING_KEY` 中，不进入任何仓库或 Release。安装时若界面显示的指纹与上面不一致，请不要信任该包。公钥指纹发生变化属于发布者身份变更，需要同步更新宿主信任记录。

## 宿主兼容

各插件在各自的 `manifest.json` 中声明要求；各插件在各自 `manifest.json` 中声明 `min_app_version`（既有插件为 **0.6.3**；schema 3 题材包需要宿主 **0.6.4a3** / `0.6.4` 及以上，以各自清单为准），`python` 为 `>=3.11`。更早的宿主版本未经验证。具体版本要求以各插件仓库当前清单为准，本索引不复制版本号。

## 包格式与共享 SDK

插件以签名的 `.yxplugin`（zip）分发，内部包含 `manifest.json`、`signature.json`、`plugin/` 代码，可选 `wheels/` 离线依赖和根目录的说明 / 许可文件（`README.md`、`LICENSE`、`NOTICE`）。发布者用 Ed25519 签名，签名覆盖清单原文的规范 JSON，以及除 `manifest.json`、`signature.json` 外每个文件的 SHA-256。

`.yxplugin` 的签名与归档校验由 MIT 许可的共享库 **[`yanxu-plugin-sdk`](https://github.com/SZWzz/yanxu-plugin-sdk)**（当前 0.2.0，标签 [`v0.2.0`](https://github.com/SZWzz/yanxu-plugin-sdk/tree/v0.2.0)）定义，宿主固定使用随应用分发并校验过摘要的构建，不从包索引临时拉取。SDK 导出：

- `pack_package(source, key_path, out)`、`keygen(path)` —— 生成密钥对、打包并签名；
- `read_package(path)`、`verify_package(blob)` —— 验签并返回 `PackageInfo`（`manifest`、`fingerprint`、`public_key_b64`、`archive_sha256`、`files`）；
- `fingerprint_of`、`canonical_json`、`ALLOWED_PERMISSIONS`、`MANIFEST_SCHEMAS` 与带稳定错误码的 `PackageError`。

SDK 的 `ALLOWED_PERMISSIONS` 当前列出 `notes:read`、`notes:write`、`network`、`storage`、`log`、`agent:tools`、`ui:pages`、`story:read`、`story:propose`、`provider:read`；允许的 manifest schema 为 1 和 2。SDK 源码在 [SZWzz/yanxu-plugin-sdk](https://github.com/SZWzz/yanxu-plugin-sdk)，`main` 分支与 `v0.2.0` 标签均通过 CI（Python 3.11 / 3.12）。它**尚未发布到 PyPI**；0.2.0 的 wheel 与 `SHA256SUMS` 附在 [v0.2.0 Release](https://github.com/SZWzz/yanxu-plugin-sdk/releases/tag/v0.2.0)，下载后先校验再安装：`pip install yanxu_plugin_sdk-0.2.0-py3-none-any.whl`。该 wheel（SHA-256 `8e21f45c9aae22cc719765e0c472f65783dca36f7986f1d3057d07a24d072311`）与主应用 `vendor/plugin-sdk` 中固定并校验的副本逐字节一致；本地开发也可从仓库用 `pip install -e ".[dev]"`。各插件仓库自带的 `scripts/pack_plugin.py` 负责本地和 CI 打包，签出的包可以用 SDK 验签；其中 `commandcode_quota` 的打包脚本对 `contributes.slots`、`contributes.settings` 等清单字段还做了更严格的校验，SDK 的通用校验不覆盖这些额外约束。

SDK 仓库的 Release 工作流由 `v*` 标签触发：验证标签与 `pyproject.toml` 版本一致、运行 lint 和测试、从标签源码构建 wheel，再把 wheel 与 `SHA256SUMS` 附到该标签的 GitHub Release。后续版本（例如 0.3.0）应重新构建并发布自己的 wheel，主应用再按新的摘要 pin 住。其他仓库若要固定 SDK，请用 git tag 引用（例如 `git+https://github.com/SZWzz/yanxu-plugin-sdk@v0.2.0`），不要依赖会漂移的分支。**SZWzz/yanxu-plugin-sdk 已公开**（MIT），上面的仓库链接、Release 下载和 git 安装方式在匿名访问下可用。三个插件仓库和本索引仓库也已公开；主应用 `SZWzz/yanxu-story` 仍为私有。

SDK 负责的是**包格式、签名与验签**，不是运行时插件 API。编写插件所需的入口类、生命周期、hook、宿主路由与权限行为，请阅读 Yanxu Story 主仓库的 `docs/PLUGINS.md`，并参考各插件仓库的 `plugin/main.py` 与测试。

## 开发与发布

每个插件仓库可以独立克隆、开发和发布：

```bash
git clone https://github.com/SZWzz/yanxu-story-plugin-note-stats.git
cd yanxu-story-plugin-note-stats
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
pytest
ruff check .
```

每个仓库都有自己的 `scripts/pack_plugin.py`，CI 运行测试、lint 和打包冒烟测试；推送 `v*` 标签会触发 Release 工作流：先跑测试，再用 `PLUGIN_SIGNING_KEY` 签名，最后把 `dist/<id>-<version>.yxplugin` 和 `dist/SHA256SUMS` 附到该仓库的 GitHub Release。发布流程使用各仓自带的打包脚本，消费这些包的一方（宿主、市场服务端等）用固定版本的 `yanxu-plugin-sdk` 验签。各插件独立打标签、独立发版，互不阻塞。

## 许可

各插件均采用 MIT 许可，以各自仓库的 `LICENSE` 为准。`commandcode_quota` 保留上游 dsh-commandcode-quota 的 MIT 许可与署名，见该仓库的 `NOTICE`。Yanxu Story 应用本身另行授权。
