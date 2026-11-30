# liumo 项目规范

## 项目定位与核心功能

liumo（留墨）是运行于本机 macOS 的个人微信公众号文章归档工具，基于 Python 3.14 标准库与 SQLite 实现（核心解析用 BeautifulSoup / markdownify，显式页面读取按需加载 Playwright + 本机 Chrome）。

- 单号 RSS 自动追更：通过 Wechat2RSS 公开 RSS 发现猫笔刀新文章，保存 Markdown、本地配图与元数据快照，带去重、失败恢复、上海时区门控与本机通知。
- 手动链接归档（`save`）：使用项目专用 Chrome 会话立即读取任意公开公众号标准图文，独立保存原文正文与本地配图。
- 历史导入与完整性维护（`history` / `verify` / `repair`）：支持按上海日期范围导入给定 RSS 输入，并提供三类归档的离线只读核验与显式单篇恢复。

## 核心目录结构

```text
liumo/
├── liumo/          # 正式产品代码（RSS 追更、手动 save、历史导入、完整性核验/修复、共享模块）
├── tests/          # 分层测试（产品逻辑、显式本地浏览器回归、旧实验构造回归）
├── tools/          # 只读静态质量检查与分层测试入口（不进入产品运行链）
├── docs/           # 现行技术说明、验收结项报告与历史实验约束存档
├── examples/       # 脱敏输入样本、构造页面与 LaunchAgent plist 模板
├── evidence/       # 不含凭证的脱敏验证摘要与来源索引
├── validation/     # 历史可行性验证与显式原页诊断（含 validation/js/ 离线 JS 语法分析）
├── goal/           # 既有 V1 重定向施工清单（保留历史，不搬移、不覆盖）
└── goals/          # 既有独立 Goal 记录（保留历史；新增 Goal 按全局规则入 .tmp/goals/）
```

本机运行数据与会话由 `.gitignore` 隔离，不入 Git：`archives/`（`maobidao/`、`manual/`、`mvp-samples/`）、`state/`（`maobidao/`、`manual/`）、`.auth/`（`manual-article/`）与 `.tmp/`；正式运行不依赖 `.tmp/`。

## 文档入口

- 项目说明与使用手册：[README.md](README.md)
- 当前进度与验证快照：[ROADMAP.md](ROADMAP.md)
- 产品定义、数据流与选型边界：[PRODUCT_DESIGN.md](PRODUCT_DESIGN.md)
- 开发环境、依赖分组与分层测试：[docs/development.md](docs/development.md)
- 自动追更与后台调度：[docs/maobidao-mvp.md](docs/maobidao-mvp.md)、[docs/maobidao-scheduler.md](docs/maobidao-scheduler.md)
- 手动链接归档与历史导入：[docs/manual-archive.md](docs/manual-archive.md)、[docs/history-import.md](docs/history-import.md)
- 完整性核验与单篇修复：[docs/archive-integrity.md](docs/archive-integrity.md)
- 分支、标签与公开边界：[docs/version-control.md](docs/version-control.md)
- 历史实验约束存档与权限说明：[docs/legacy-experiment-constraints.md](docs/legacy-experiment-constraints.md)、[docs/execution-permissions.md](docs/execution-permissions.md)

## 约定与注意事项

- 依赖与运行环境：使用项目 `.venv/`，核心依赖见 `requirements-core.txt`，显式页面读取另需 `requirements-browser.txt`（根 `requirements.txt` 保留兼容入口），旧抓包环境独立于 `.venv-capture/`。浏览器驱动仅在显式请求页面时延迟加载。
- 模块边界与设计约束：正式共享实现位于 `liumo/`（`common.py`、`render.py`、`browser.py`、`schedule.py`、`notify.py`），旧实验可单向引用正式模块，**`liumo/` 严禁导入 `validation`**（由 `tools.check` 静态校验）。新文章发现与单篇归档分离；内容主存储为可独立阅读的文件，运行时不默认接入大模型；不预建通用爬虫或插件框架；exporter 仅作设计参考，不复制上游源码。
- `complete` 与范围口径：`complete` 按 `archive_kind` 分别定义 -- RSS 为 `rss_snapshot`，手动原文为 `manual_page_snapshot`，均只代表对应类型的正文、配图与元数据齐全，不代表含评论或原页截图的整页归档。原页截图记为 `deferred`，评论记为 `not_requested`；RSS 原文发布时间保持待核实，手动入口独立核对。账本 `complete` 与文件完整性分开报告。
- 自动追更与后台调度：按 `Asia/Shanghai` 每天 22:00、22:30、23:00、23:30 检查，离线恢复后在窗口外补查一次（错过多次合并），本机通知暂不接微信。初始化时已有列表仅记为 `baseline`、不自动补历史，**不要对已初始化的正式环境重复执行 `init`**。用户级后台任务固定为 `local.liumo.maobidao`（`/Users/chenge/Library/LaunchAgents/local.liumo.maobidao.plist`），只调用项目 `tick`。
- 手动、历史与核验隔离：`save` 使用独立账本 `state/manual/`、归档 `archives/manual/` 与会话 `.auth/manual-article/`；`history` 使用独立账本与目录，按 RSS `pubDate` 转 `Asia/Shanghai` 筛选日期（含首尾），缺失或无效时间单列，来源保留窗口不足须报告缺口，不能把可见窗口存完等同全年覆盖。`verify` 与 `repair` 均为显式离线操作，不进入每分钟 `tick`；修复须先校验新产物再发布引用，并保留旧文件。
- 暂缓范围与历史实验：`stormzhang` 自动追更、微信读书来源及抓包／代理／证书／评论实验退出当前 MVP，旧原页诊断仅保留显式 `validation page-sample`，不自动运行。旧实验曾附加的逐轮授权门槛已作废，但旧代码可能仍硬编码保护，复用前须先按现行范围重构验证。`validation/js/` 中 Acorn 仅经 stdin／内存离线解析，不执行文章脚本，输出限定类别与计数，依赖仅装于该目录且禁用生命周期脚本。
- Git 与文档同步：`dev` 为日常开发分支，`main` 为集成验证分支，同步优先 `--ff-only`（分叉先核对，不自动合并提交），基线使用指向 `main` 的附注 tag 再切回 `dev`。`PRODUCT_DESIGN.md` 中「已确认」与「建议／待验证」须严格区分，未验证候选不得写成已确定方案；影响项目状态的改动同步更新 `ROADMAP.md` 并使用操作时北京时间。

## 项目红线

- 严禁静默覆盖、删改或用 AI 改写替代原文与已有归档；检测到同源内容变化时保留旧结果并报告。
- 严禁伪造 `article.png`、将 RSS 完整性冒充已对照原文验证、将无权限／付费／删除／身份未知文章标为 `complete`，或追溯改写历史失败记录。
- 严禁读取或复用其他应用的账号会话，严禁在正式运行链中引入评论抓取、公共代理、抓包、系统代理修改或证书安装；遇登录失效、验证码、付费墙或访问受限时立即停止并记录，由用户正常完成验证。
- 严禁覆盖同名但非本项目配置的 LaunchAgent 或触碰其他系统任务；安装、启停、恢复前须核对配置身份。
- `liumo` 与 `guixu` 独立维护，归档结果不得自动触发归墟入库，也不复制归墟知识编译体系。

## 常用命令与验证

入口查看与依赖安装（新建隔离环境时）：

```bash
.venv/bin/python -m liumo --help
.venv/bin/python -m validation --help
.venv/bin/python -m pip install -r requirements-core.txt      # 仅核心 RSS / 历史 / 核验
.venv/bin/python -m pip install -r requirements-browser.txt   # 含显式 save 页面读取
```

日常局部改动（静态检查与产品逻辑定向快验）：

```bash
.venv/bin/python -m tools.check --static-only
.venv/bin/python -m tools.check --suite product
```

跨模块核心改动或发布前（全量分层校验，显式启用本地浏览器，跳过不等于通过）：

```bash
.venv/bin/python -m tools.check --suite all
# 等价原始 unittest 入口：
LIUMO_BROWSER_TESTS=1 .venv/bin/python -m unittest discover -s tests -v
```
