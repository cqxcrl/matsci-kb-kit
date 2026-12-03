# 架构

## 插件结构（双平台）

```
matsci-knowledge-base/
├── .claude-plugin/        Claude Code 清单 + 本地 marketplace（matsci-local）
├── .qoder-plugin/         Qoder 清单（字段同构；skills 指向 ./skills/）
├── .mcp.json              MCP 声明（默认 Qoder 变体；Claude Code 换用见 docs/MCP.md）
├── skills/                9 个技能（插件级注册，两平台共用）
├── tools/                 77 个 Python 工具 + 1 个期刊白名单数据文件
│   └── kb_mcp_server.py   库内只读 MCP server（12 工具，零第三方依赖）
├── scaffold/              建库模板（dirs/meta/CLAUDE.md；bases/ 与 obsidian/ 为可选层）
├── scripts/kb_init.py     建库引擎（幂等；--update-tools 升级工具）
├── mcp/server.py          插件 MCP server（20 工具，含写工具双钥门禁）
└── docs/                  随包文档（本目录）
```

三个结构性决定：

- **双清单并存**：`.claude-plugin/plugin.json` 与 `.qoder-plugin/plugin.json` 字段同构
  （name/version/description/skills），一份技能与工具两平台共用，不出平台分叉。
- **技能在插件级注册，`kb_init` 不复制 skills 进 vault**：避免「插件一份 + 库内一份」
  的双份漂移。库内只有工具与数据；技能由插件运行时提供。
- **scaffold 的可选层**：`scaffold/bases/`（.base 视图）与 `scaffold/obsidian/`（最小配置）
  仅在建库加 `--with-obsidian` 时物化。默认产物是纯 Markdown，任何编辑器可读。

**真源表述**：`tools/`、`skills/`、`scaffold/CLAUDE.md`、`docs/TOOLS.md`、`docs/METHODOLOGY.md`
是**生成物**——由一个私有源库经构建管线（include 白名单过滤 + 去个人化 scrub +
fail-closed 泄漏扫描）导出，真源不在此仓库。生成物请勿手改；`plugin.yaml` 记录
源 commit 与逐文件 sha256。本插件是去个人化派生作品，不含源库知识内容与个人信息
（见 NOTICE.md）。

## 数据分层（建库后的 vault）

```
<vault>/
├── wiki/            知识层（你会不断长大的一层）
│   ├── concepts/ entities/ sources/ topics/ outputs/ experiments/
│   ├── index.md tags.md log_ops.md log_insights.md
│   └── .index/      派生索引（可重建，已 gitignore）
├── raw/             资料层（一手资料；工具**只读**不写）
│   ├── pdf/ text/ clippings/ assets/ notes/
├── tools/           工具层（kb_* 检索 / lit_* 文献流水线 / qc_* 质检）
├── projects/        工程层（可选）
└── _archive/        归档（只移不删；--update-tools 的旧工具备份也落这里）
```

**关键区分**：`wiki/` 是**知识**（人/AI 维护、进 git）；`raw/` 是**资料**（原始、只读）；
`wiki/.index/` 是**派生数据**（可随时重建，不进 git）。

`wiki/experiments/` 预留给 `type: experiment` 页（实验方案）。类型→目录的映射只有一份
（`kb_lib.TYPE_DIR`），`kb_selftest` 断言它与 `PAGE_DIRS` 一致。本插件不随包实验方案
生成工具，该目录由人/AI 写入；其余知识页同样由人/AI 写。

## 检索链路

```
kb_build_index.py  →  wiki/.index/{meta,meta_full,bm25,lite}.json
kb_semantic_search.py --build  →  embeddings.npy（可选）
kb_corpus.py --build  →  .index/corpus/（raw 全文块）

            ┌── kb_rag.py        传统 RAG：BM25 / 向量 / RRF 融合 / CrossEncoder 精排
查询 ───────┼── kb_agentic.py    Agentic RAG：规划 → 分层检索 → 图扩展 → 停止判据
            ├── kb_route.py      分层 L1(综合)/L2(文献卡)/L3(原文)  ← 取证首选
            ├── kb_search.py     检索原语（被上面几个复用）
            └── kb_corpus.py     原文块检索（可回指 文件:行号）

kb.py 是这些的统一 CLI 入口（ask / search / route / corpus / index / serve / …），
并兼容旧的裸查询与 --route / --corpus / --resolve 写法。
```

`kb_route` 的三层**不混排**：L1 是「本库的综合」（二手），L3 是「某篇论文某一段」（一手），
可信度不同，混排会让 AI 把二手综合当一手证据。

### 编排层（v0.5.0）

`kb_intent.py` 是意图判断的**单一真源**：入口分类（simple / agentic）、L1/L2/L3 预算、
页面召回模式、图扩展门控都只在这里维护，`kb_route` / `kb_agentic` 只消费画像。
`kb.py ask` 默认按意图调整预算（比较 6/8/6、机制 5/8/8、争议 5/8/10…），
`--no-adaptive` 可关；图扩展默认 `auto`（仅明确多跳/关系意图才跑，`always|never` 覆盖）；
L1/L2 页面召回默认 `auto`（争议类 hybrid、其余 bm25；`auto_fast` 供尾延迟敏感场景）。

`kb_terms.py` 只做**术语扩展**不做翻译：中文 query 追加英文学术术语，原中文 token 保留。
`kb_chunk_dense.py` 提供 L3 块级多语稠密索引（BGE-M3）；`kb_corpus` 的模式为
`bm25` / `dense` / `hybrid` / `hybrid_rerank`，其中 `hybrid_rerank` 是 `kb.py ask/route`
的 L3 默认。索引缺失、模型不匹配或精排失败都**明确报错**，不静默退回 BM25。
`kb.py serve` 提供常驻检索服务（`/health` `/search` `/ask` `/route` `/corpus` `/graph`），
避免 Agentic 多步检索反复支付进程初始化与模型加载成本。

### 一条硬规则：hybrid 不静默降级

`kb_rag.retrieve()` 的默认 `mode="hybrid"` 同时要求①嵌入索引②本地 Reranker
（`sentence-transformers` 的 CrossEncoder）。任一缺失就抛 `RetrievalUnavailable`
→ CLI **退出码 3**，而**不是**悄悄退回 BM25。

> 为什么这么设计：静默降级会让调用方以为拿到了融合+精排的结果，实际只有 BM25。
> 在「证据承重」的方法论下，这种假成功比报错危险得多。
> 依赖不全时的正确写法是**显式** `--mode bm25`——意图写在命令行里，不靠猜。

Reranker 默认**只读本地模型**；首次下载必须显式加 `--allow-download`，
避免在离线/受控环境里意外联网。

## 评测与答案验证

检索升级不能靠感觉，`kb_eval.py` 用人工 gold set（页面级 + 原文块级）跑
`bm25 / hybrid / route / agentic` 四条路径，输出 Recall@K、MRR、nDCG@K 与延迟；
`kb_eval_compare.py` 对两份报告做 before/after 对照，硬闸只覆盖页面/块指标。
gold set 必须人工标注并先用 `--validate-gold` 校验收录页、行号与逐字引文；
工具**不生成** gold set，也不把“没跑成”记成 0 分。

`kb_verify_answer.py` 做答案级**机械核验**（不阻断交付）：引用路径存在、
引号内文本能在 evidence 中逐字找到、数字/单位能在 evidence 中找到同单位近似值、
`single_source_claims` / `l2_l3_conflicts` 标记未丢失。语义争议不做自动判定。

## 质检层（qc_*）

质检不是一套 lint 的别名，而是三类不同的判据：

| 类 | 工具 | 判什么 |
|---|---|---|
| **结构** | `qc_schema_check` `qc_base_check` | frontmatter 合不合法；Bases 视图的选中集合有没有被**静默收窄** |
| **证据** | `qc_evidence_base` `qc_evidence_audit` `qc_evidence_note` `qc_sources_drift` `qc_si_backfill` | 一个论断的**承重等级**（一手/二手/单源），以及 `sources:` 有没有语义漂移 |
| **工程** | `qc_proj_sources` `qc_proj_names` `qc_proj_assets` | `projects/*/` 内的卡片、命名矩阵与图片链接（只读审计） |

共同纪律：**默认干跑**，`--apply` 才写；写前备份、写后复算。
判断（哪页该补源、哪页该降级）由人/模型给 decisions JSON，**工具只重算数字、不猜结论**。

## 文献流水线（lit-watch）

```
lit_discover → lit_digest → lit_fetch → lit_extract → lit_ingest → lit_finish
  OpenAlex      摘要/勾选     OA 全文     PDF→md/图     建卡骨架      收尾
              (Unpaywall)                            + 骨架门禁   index/log/索引
                    │                                     │
                    ├─ lit_si            补 SI（判据只认 PDF 声明句式）
                    ├─ lit_browser_fetch 反爬站点兜底（真实浏览器，可选依赖）
                    ├─ lit_manual_import 手工下载收编
                    └─ lit_enrich        建卡后的**证据化**二次加工（quote 机械校验）
```
配置唯一来源 `tools/lit_config.yaml`（路径一律相对库根）。每日无人值守由
`lit_daily.py` 驱动，调度放在 **OS 侧**（cron / Task Scheduler），**不在 MCP 范围**。

**退出码是信号，不是成败**：`lit_fetch` 4 = 全部下载失败；`lit_si` 4 = 有 SI 但一份没取到；
`lit_ingest` 2 = 页面写好了但**补链没做完**；`lit_gapscan` 1 = 索引读不到、权重已失真。
把非 0 一律当"失败"或一律当"成功"都会做错决定。

## 空库与索引（一个关键设计）

`kb_build_index.py` 在**0 页面**时也会写出**合法的空索引**（`count:0` / `n_docs:0` / schema 一致）。
因此：
- 全新空库 `kb_search` 返回「0 命中」，**不会** `exit(2)`；
- `kb_route` / `kb_serve` 等依赖索引的入口在空库下也优雅退化。

若索引**缺失**（不是空），`kb_search.load_index()` 仍会明确报错提示你重建——
这是刻意的：**「索引存在但为空」和「索引不存在」是两回事**，后者是真故障，
用静默的空结果掩盖它比报错更危险。

> 同一条原则也解释了上面的 hybrid 不降级：**空结果是合法状态，缺依赖不是**。

## 为什么工具不写死库路径

所有工具用 `os.path.dirname(os.path.dirname(os.path.abspath(__file__)))` 派生库根
（`tools/kb_lib.py:VAULT`）。于是整个库目录可随意改名、迁移、复制，工具无需改一行。
`kb_init.py` 同样靠 `__file__` 定位插件自带的 scaffold 与 tools——库放哪、叫什么名字
都不用改配置。

## 建库与升级（kb_init）

- `python scripts/kb_init.py --target <路径>`：幂等建库（已存在文件默认不覆盖，
  `--force` 才覆盖），末尾跑一次索引构建（空库也产出合法空索引）。
- `--update-tools`：插件升级后对已有库重新物化 `tools/`——旧工具整体备份到
  `_archive/tools-backup-<时间戳>/`，`lit_config.yaml`（用户配置）保留，知识数据不动。
- `--with-obsidian`：额外铺设可选层（.base 视图 + .obsidian 最小配置）。
- `--check-deps`：只检查核心 4 包（pyyaml/jieba/numpy/PyMuPDF），缺了给出安装命令。

## MCP

本仓库提供**两个** MCP server，用途不同：

| server | 工具数 | 写能力 | 说明 |
|---|---:|---|---|
| `mcp/server.py`（插件级） | 20 | 有（`--allow-write` + `apply=true` 双钥） | 随插件安装，`.mcp.json` 默认指向它；含 `kb_init`，可从零建库 |
| `tools/kb_mcp_server.py`（库内） | 12 | **无（只读）** | 零第三方依赖，随库复制；只暴露检索/取证/核验，路径门禁只允许 `wiki/` 与 `projects/` 的 `.md` |

`mcp/server.py` 以 subprocess 调用库自己的 CLI（`python tools/<脚本>.py ... --json`），
所以你无需常驻服务——若你另外起了 `kb_serve`，它会被 `kb.py` 自动优先使用（加速），
否则退化为进程内。写工具需 `--allow-write` + 调用方 `apply=true` 双钥。

vault 是**懒解析**的：`--vault` > `MATSCI_KB_VAULT` 环境变量 > 当前目录；vault 未就绪时
server 仍可启动，仅 `kb_init` 可用（它走插件自带的 `scripts/kb_init.py`，不依赖已有库），
从零建库后再重启或传 `--vault`。详见 docs/MCP.md。

工具清单不手写：`kb_manifest.py` 用 AST **静态**扫出每个工具的参数、默认值与
「推荐用哪个 `kb.py` 子命令」（**不导入、不执行**被扫描脚本），`kb.py tools` 据此输出
机器可读清单，给 Agent 自己发现能力用。MCP 侧的工具注册表真源是 `mcp/server.py` 的
`TOOLS` 列表——加 MCP 工具要改 `server.py`。
