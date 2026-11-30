# liumo（留墨）

运行于本机 macOS 的个人微信公众号文章归档工具，采用 Python 3.14 标准库与 SQLite 实现。内容主存储为可独立阅读的本地 Markdown、配图与元数据文件，默认自动追更不打开微信原文、不读取账号会话、不请求评论。

`complete` 按 `archive_kind` 分别定义：RSS 为 `rss_snapshot`，手动原文为 `manual_page_snapshot`，均只代表对应类型的正文、配图与元数据在归档时齐全，不含评论（`not_requested`）与原页截图（`deferred`）；RSS 原文发布时间保持待核实，手动入口单篇独立核对。

## 核心功能

- **猫笔刀单号 RSS 自动追更**：读取 Wechat2RSS 公开 RSS，保存 Markdown、本地配图、公开原链接与元数据，带去重、失败恢复、上海时区门控与 Mac 本机通知。
- **任意公众号手动链接归档（`save`）**：按需调用项目专用 Chrome 会话立即读取任意公开公众号标准图文，独立保存原文正文与本地配图，不等待 RSS。
- **给定 RSS 历史导入（`history`）**：按 `Asia/Shanghai` 日期范围导入给定 RSS 输入，独立账本与目录，处理完成与来源覆盖缺口分开报告。
- **离线完整性核验与单篇修复（`verify` / `repair`）**：离线只读核验三类账本指向的正文与配图，支持显式单篇恢复并保留旧快照。

## 快速开始

运行前提：macOS（arm64）、Python 3.14、系统 `/usr/bin/curl`；显式 `save` 页面读取另需本机 Chrome 与 Playwright 依赖。项目默认沿用 `.venv/`，新建隔离环境可按需分组安装：

```bash
.venv/bin/python -m pip install -r requirements-core.txt      # 仅核心 RSS / 历史 / 核验
.venv/bin/python -m pip install -r requirements-browser.txt   # 含显式 save 页面读取
```

常用入口：

```bash
.venv/bin/python -m liumo --help
.venv/bin/python -m liumo status
.venv/bin/python -m liumo verify
.venv/bin/python -m liumo check
.venv/bin/python -m liumo tick
.venv/bin/python -m liumo save 'https://mp.weixin.qq.com/s/aZD7YZl0Fjsjsa7MHVyMoA'
```

> 当前 Mac 正式基线已初始化，**不要重复执行 `init`**。仅新环境首次启用时执行：
>
> ```bash
> .venv/bin/python -m liumo init
> ```
>
> `init` 记录启用时间并将当时列表已有条目记为 `baseline`，不自动补历史，也不会覆盖现有初始化状态。

## 使用说明

### 主要子命令

- `check`：立即检查 RSS，默认串行处理最多 3 篇待处理文章（`--limit 1` 至 `--limit 5`）。
- `tick`：仅在北京时间 22:00、22:30、23:00、23:30 到期或需要恢复补查时执行，错过多次合并；普通空闲心跳不请求 RSS。
- `status`：查看启用时间、检查统计与待处理项；未初始化返回 `not_initialized`，不创建空数据库。只报告账本状态（`integrity_checked=false`），不代表文件完整性已核验。
- `verify` / `repair`：离线只读核验 RSS、手动与历史归档；`repair --scope rss|manual|history --key <article-key>` 显式单篇恢复，先校验新产物再更新索引，保留旧文件。
- `retry`：有限重试未完成任务（含耗尽自动次数的条目）；遇来源或访问拒绝先排查原因，不盲目重试。
- `history`：按上海日期范围导入给定 RSS 输入，用法与退出码见 [历史导入说明](docs/history-import.md)。
- `save URL`：立即归档单篇公开公众号文章，重复成功结果校验后直接复用，`--refresh` 保留新读取结果；详见 [链接归档说明](docs/manual-archive.md)。
- `source` / `sample`：`source` 输出安全列表摘要（不打印 HTML）；`sample` 在独立样本目录保存 1 篇当前 RSS 技术样本，不影响正式基线。

### 本机数据与后台调度

运行状态、归档正文、浏览器会话与临时目录均由 `.gitignore` 隔离在本机，不入 Git：

- 自动追更：账本与锁在 `state/maobidao/`，归档在 `archives/maobidao/<article-key>/<attempt-id>/`，技术样本在 `archives/mvp-samples/`。
- 手动归档：账本在 `state/manual/`，归档在 `archives/manual/`，专用浏览器会话在 `.auth/manual-article/`。
- 快照结构：每份快照包含 `article.md`、`images/` 与 `metadata.json`（图片使用相对路径与校验值，无伪造 `article.png`）。

后台调度采用用户级 LaunchAgent（模板见 [examples/local.liumo.maobidao.plist](examples/local.liumo.maobidao.plist)），每分钟轻量调用 `tick`，实际触发由 Python 按 `Asia/Shanghai` 判定；无新增时不通知。可生成审阅副本：

```bash
.venv/bin/python -m liumo plist --output .tmp/maobidao-mvp/review.plist
```

### 质量检查与测试

```bash
.venv/bin/python -m tools.check --static-only
.venv/bin/python -m tools.check --suite product
.venv/bin/python -m tools.check --suite browser
.venv/bin/python -m tools.check --suite legacy
.venv/bin/python -m tools.check --suite all
```

`product` 无需 Chrome、Node 或抓包环境；`browser`、`legacy` 与 `all` 显式启用本地浏览器测试（跳过不等于通过）。旧原页诊断已迁至显式命令 `validation page-sample`，退出日常运行链。

## 相关文档

- [项目进度与验证](ROADMAP.md)
- [产品定义与架构边界](PRODUCT_DESIGN.md)
- [开发环境、依赖分组与测试入口](docs/development.md)
- [单号 RSS MVP 使用与恢复](docs/maobidao-mvp.md)
- [后台调度与停用恢复](docs/maobidao-scheduler.md)
- [手动链接归档说明](docs/manual-archive.md)
- [历史导入说明](docs/history-import.md)
- [归档完整性核验与单篇修复](docs/archive-integrity.md)
- [分支、标签与公开范围管理](docs/version-control.md)（源码仓库：[benarchen/liumo](https://github.com/benarchen/liumo)）
- [历史验证命令存档](docs/legacy-validation-commands.md)
