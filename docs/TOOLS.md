# 工具索引


>
> 📚 **配套文档**（2026-10-11 从 CLAUDE.md 析出，CLAUDE.md 只留指针）：
>
> 🔧 **文献流水线（lit-watch）**：引擎是 `tools/lit_*.py`（2026-10-10 扩容：新增体检、摘要勾选、
> 手工收编、批量台账、入库收尾、每日发现、期刊白名单维护）。
> 2026-10-26 新增 `lit_browser_fetch.py`：浏览器兜底（真实 Edge + 类人鼠标），
> 自动下载失败时补正文与 SI；协议见插件 `skills/lit-browser-fetch/`。

## 主工具链 (tools/)

### 2026-10-24 统一调用层

**LLM/脚本首选 `kb.py`，旧脚本作为薄兼容层保留。** 不需要在数十个脚本中逐个猜参数；
先用 `python tools/kb.py tools --json` 获取 AST 静态生成的机器可读清单（不导入、不执行被扫描工具）。

| 需求 | 规范命令 |
|---|---|
| 简单事实：BM25/向量/RRF/本地精排/Top-K | `python tools/kb.py ask "什么是固态电解质" --strategy simple --json` |
| 复杂比较、机制、争议、证据核验 | `python tools/kb.py ask "比较 A 与 B 并核对证据" --strategy agentic --json` |
| 显式传统检索 | `python tools/kb.py search "SSE 水解" --mode hybrid -k 10 --json` |
| 兼容分层证据包 | `python tools/kb.py route "固态电解质" --budget 5,5,8` |
| 原文块回指 | `python tools/kb.py corpus "旋涂法" -k 8 --json` |
| 索引维护 | `python tools/kb.py index build` / `index embed` / `index corpus` |
| 健康检查 | `python tools/kb.py doctor --check-reranker` |
| 检索质量评测（gold set） | `python tools/kb.py eval --gold projects/诊断工程/eval/gold_v3.json` |
| 块级稠密索引（Phase 1 实验） | `python tools/kb.py index chunk-embed` |
| 块级混合检索 | `python tools/kb.py corpus "放电容量" --mode hybrid_rerank` |
| 常驻服务 | `python tools/kb.py serve start --warm` / `serve status` / `serve stop` |
| 文献证据化二次加工 | `python tools/kb.py lit enrich request --page sources/X.md` |

### 检索质量评测（Phase 0，2026-11-20）

`kb_eval.py` 是**检索质量**的尺子，补的是 `kb_baseline.py` 没覆盖的维度
（`kb_baseline` 当前只实现 9 项结构指标，见其 `--coverage` 输出）。

- gold set：`projects/诊断工程/eval/gold_v1.json`（30 条，六类：定义/比较/机制/数字/多跳/争议）；
  标注规范见同目录 `README.md`。
- 先校验：`python tools/kb.py eval --validate-gold`（页面存在、行号越界、quote 逐字匹配）。
- 跑基线：`python tools/kb.py eval`；默认四路径 `bm25 / hybrid / route / agentic`，
  指标为页面 Recall@10 / MRR / nDCG@10、块 Recall@8 / MRR / nDCG@8、p50/p95 延迟。
- 报告落 `projects/诊断工程/eval/reports/`，**刻意不放 `raw/notes/`**：
  那里在语料索引范围内，写报告会让语料索引立刻“缺文件”。
- 评测前先 `index build` / `index embed` / `index corpus`；索引过期会拒绝运行（`--allow-stale` 可强行继续，但会记警告）。

### 块级稠密（Phase 1，实验）

L3 的 BM25 在「中文 query ↔ 英文 raw 全文」上命中率低（50 条 gold set 块 R@8 = 0.20）。
2026-11-20 实测：**BM25 + `kb_terms` 英文学术术语扩展**把块 R@8 提到 **0.60**、MRR 0.133→0.330，
p50 约 0.36 s。随后 **BGE-M3 + 标题前缀 + hybrid_rerank** 进一步到
**块 R@8 0.667 / MRR 0.436**（p50 833 ms），已设为 `kb.py ask/route` 的 L3 默认。

| L3 配置 | 块 R@8 | 块 MRR | p50 |
|---|---:|---:|---:|
| bm25 + 术语扩展 | 0.600 | 0.330 | 355 ms |
| dense（BGE-M3 + 标题） | 0.600 | 0.391 | 25 ms |
| hybrid | 0.600 | 0.447 | 430 ms |
| **hybrid_rerank（默认）** | **0.667** | **0.436** | 833 ms |

route p50 1.19 s / p95 1.46 s；agentic p50 3.31 s / p95 4.76 s，在 5–15 s 内。
低层 `kb.py corpus` 默认仍是 `bm25`（精确词法排查）；缺块索引时 `kb.py ask` 会明确报错，
需先 `python tools/kb.py index chunk-embed`。CLI 首次查询含模型加载约 25 s；
`python tools/kb.py serve start --warm` 后热态 1–5 s。
构建/查询默认只读本地缓存；首次下载模型需 `MATSCI_CHUNK_ALLOW_DOWNLOAD=1`，
可用 `MATSCI_CHUNK_EMBED_MODEL` 指定模型。

### 自适应预算与图扩展（2026-11-20）

`kb.py ask` 默认按查询意图调整 L1/L2/L3 预算：比较 6/8/6、机制 5/8/8、争议 5/8/10、
数字核验 3/6/12、多跳 6/8/6；多条命中逐层取 max，未命中回退 5/5/8。`--no-adaptive` 关闭。
图扩展默认 `--graph-policy auto`：只有明确多跳/关系意图才跑（“从…到…”“推理链”“路径”“谁引用谁”），
普通比较/机制不再空转；`always|never` 可显式覆盖，`--no-graph` 等价 never。

**L1/L2 页面召回**默认 `--page-mode auto`：争议类用 hybrid，其余用 bm25。
gold v3 mechanism+controversy（45 条）实测：

| 页面模式 | R@10 | MRR | nDCG@10 | p50 |
|---|---:|---:|---:|---:|
| bm25 | 0.456 | 0.837 | 0.513 | 1.18 s |
| hybrid | 0.483 | 0.744 | 0.498 | 5.67 s |
| **auto（争议 hybrid + 其余 bm25）** | **0.491** | **0.864** | **0.548** | 1.22 s |
| auto_fast（争议 bm25+扩展） | 0.474 | 0.848 | 0.529 | 1.43 s |

机制类 BM25 最好，争议类 hybrid 显著最好；`dense` 单路最差，`hybrid_rrf` MRR 高但 recall 低。
全量 100 条 auto：页面 R@10 0.618→0.633、nDCG 0.571→0.585，但争议题 p95 升至 11.9 s；
尾延迟敏感用 `auto_fast`（p95 2.19 s）。显式覆盖 `--page-mode bm25|dense|hybrid_rrf|hybrid`；
`--page-expand` 让 L1/L2 也用中英术语扩展。

`hybrid` 的 RRF 只负责候选融合，**不等于精排**。融合候选必须由本地 CrossEncoder 重排；
模型缺失、索引过期或推理失败时明确失败，不退回 BM25 冒充混合检索。默认模型为
`BAAI/bge-reranker-base`，可用 `MATSCI_RERANKER_MODEL` 指向本地模型；首次下载必须显式使用
`--allow-download` 或 `MATSCI_RERANKER_ALLOW_DOWNLOAD=1`。

> 语义嵌入模型与 CrossEncoder **默认都只读本地缓存**（2026-11-20 起；旧实现即使已缓存也会先向 HF 发 HEAD，
> 断网时多次指数退避）。首次下载分别用 `MATSCI_ST_ALLOW_DOWNLOAD=1` /
> `MATSCI_RERANKER_ALLOW_DOWNLOAD=1` 显式授权；`kb_eval.py` 还会设 `HF_HUB_OFFLINE=1`，
> 保证评测不因网络重试卡住。

### 常驻服务端点（`kb.py serve`）

一次「查询分解 + 多跳 + 交叉比对」要 5–20 次检索，CLI 每次都要重付进程初始化与模型加载；
所以 Agentic RAG 的前置条件是**先起服务**，不是优化项。全部 GET + JSON：

| 端点 | 用途 |
|---|---|
| `/health` `/stats` | 服务/索引状态（含 `graph_loaded`） |
| `/search?q=&k=10&mode=bm25\|semantic\|hybrid` | 检索（含 type 过滤） |
| `/ask?q=&strategy=auto\|simple\|agentic` | 自动选择传统 RAG 或 Agentic RAG |
| `/resolve?q=` | 别名解析 |
| `/route?q=&budget=5,5,8&no_corpus=1` | 分层上下文包（L1/L2/L3 不混排） |
| `/corpus?q=&k=8` | raw 全文分块检索（语料索引缺失时返回 **503**，不是「库内无原文」） |
| `/graph?node=<页名>&hops=1` | 知识图谱邻域（`direction` / `type` / `limit`，`truncated` 明示截断） |
| `/graph?path=A,B` | 最短**有向**路径（沿出链；默认 6 跳，`depth_limited` ≠ 不可达） |
| `/graph?hubs=1&top=20` / `bridges=1&top=20` | 入度最高枢纽页 / 割点骨架页（条数用 `top`） |
| `/graph?stats=1` | 节点/边/连通块/孤立页计数 |

`kb.py index build` 后索引签名变化会自动重载并清空图缓存；`&reload=1` 可强制重载。

### 只读 MCP 接口（`tools/kb_mcp_server.py`）

把库暴露成 **MCP stdio server**，**不注册任何写工具**。12 个工具：
`kb_health` / `kb_search` / `kb_get_page` / `kb_route` / `kb_agentic` / `kb_corpus` /
`kb_methods` / `kb_param_windows` / `kb_exp_evidence` / `kb_verify_quote` /
`kb_graph` / `kb_resolve`。零第三方依赖；所有检索仍走库内 CLI（单一真源）。

> ⚠️ 插件缓存里的 `mcp/server.py`（Qoder 插件目录）是**部署副本**，插件升级可能覆盖。
> 库内本文件才是持久源；改插件副本前备份 `.bak-YYYYMMDD`，升级后重跑 `--list-tools` /
> `--selftest`，确认工具数与库内一致。

```json
{
  "mcpServers": {
    "matsci-kb": {
      "command": "<库外路径>",

      "timeout": 180000
    }
  }
}
```

- 自检：`python tools/kb_mcp_server.py --selftest`；工具清单：`--list-tools`；
  生成配置：`--print-config`。
- 路径门禁：`kb_get_page` / `kb_verify_quote` 只允许 `wiki/` 与 `projects/` 下的 `.md`。
- **只读边界**：本服务器只读；宿主 agent 自己的 Write/Edit/Bash 不受它约束。
  要硬隔离，用独立账户或容器只读挂载（见下方「只读与数据安全」）。
- `kb_route` 是首选检索入口（L1 概念/主题页 → L2 文献卡 → L3 原文块）；
  `kb_search` 默认 BM25，semantic/hybrid 首次可能加载模型。
- `kb_param_windows` / `kb_exp_evidence` 的窗口是库内论文**实际写过的值分布**，
  不是推荐值/最优值；跨体系不可搬用。

### 只读与数据安全

- **防误操作**（默认）：MCP 无写工具 + `kb.py`/`lit_*` 的 `--apply` 纪律 +
  `.qc/backups/` + git。宿主 agent 仍可能用自身文件工具写库——这是**纪律性只读**。
- **防恶意/防泄漏**（需要时）：给消费者单独 Windows 用户并对库目录设只读 ACL，
  MCP/HTTP 服务以该用户运行；或用 WSL/容器 `:ro` 挂载；或只给只读镜像。
- **云侧 agent**：不要把本地库目录直接暴露给云端；只给导出/摘要，或走公网鉴权网关，
  并先做数据分级（未发表数据、论文全文、项目卡）。

| 工具 | 用途 | 用法示例 |
|------|------|----------|
| `kb_mcp_server.py` | 只读 MCP 接口（12 工具：health/search/get_page/route/agentic/corpus/methods/param_windows/exp_evidence/verify_quote/graph/resolve） | `python tools/kb_mcp_server.py --selftest` |
| `kb_lib.py` | 共享库（被其他工具导入；DOI 归一、frontmatter 解析/重组、代码剔除、lit 配置加载）。`--selftest` 跑底座不变量 | `python tools/kb_lib.py --selftest` |
| `kb.py` | **统一首选入口**：ask/search/route/corpus/index/serve/lit/qc/doctor/eval/verify-answer/eval-compare/tools | `python tools/kb.py ask "<问题>" --json` |
| `kb_rag.py` | 传统 RAG 引擎：BM25、向量、RRF、强制本地 CrossEncoder、Top-K | 由 `kb.py search/ask` 调用 |
| `kb_eval.py` | 检索质量评测：gold set 校验 + bm25/hybrid/route/agentic 四路径 Recall@K/MRR/nDCG + 延迟 + 编排步级指标 | `python tools/kb.py eval --validate-gold` |
| `kb_eval_compare.py` | 两份 eval report 的 before/after 对照（mechanism/controversy 子集；页面/块硬闸） | `python tools/kb.py eval-compare --before old/report.json --after new/report.json` |
| `kb_intent.py` | 查询意图画像（编排层唯一真源）：labels/primary/budget/page/graph/entry；50 条夹具 + E1 反例自检 | `python tools/kb_intent.py --selftest` |
| `kb_agentic.py` | 模型无关 Agentic RAG：意图画像、规划、有界分层检索、图扩展、步级可观测（elapsed/index_version）、显式 gap、自适应停止（marginal_zero / sufficient_evidence）、单源/冲突、可选 reflect | 由 `kb.py ask --strategy agentic` 调用 |
| `kb_verify_answer.py` | 答案级验证（可选标注）：引用路径/行号、quote 逐字、数字/单位、单源/冲突标记 | `python tools/kb.py verify-answer --answer a.md --evidence run.json` |
| `kb_manifest.py` | AST 静态工具/参数清单与规范替代入口 | `python tools/kb.py tools --json` |
| `lit_enrich.py` | 模型无关二次加工：逐字证据校验、默认干跑、备份、幂等写页 | `python tools/kb.py lit enrich request --page sources/X.md` |
| `kb_build_index.py` | BM25/元数据索引引擎（规范入口为 `kb.py index`） | `python tools/kb.py index build` |
| `kb_search.py` | 旧检索兼容层（新调用用 `kb.py search`） | `python tools/kb_search.py "固态电解质"` |
| `kb_route.py` | 分层证据引擎（L1/L2/L3；新调用用 `kb.py route`） | `python tools/kb.py route "<问题>"` |
| `kb_semantic_search.py` | 嵌入索引与向量检索引擎 | `python tools/kb.py index embed` |
| `kb_corpus.py` | raw 全文分块索引与检索（真实行号+字符区间回指；支持 bm25/dense/hybrid/hybrid_rerank） | `python tools/kb.py index corpus` |
| `kb_chunk_dense.py` | 块级多语稠密索引（可配置 bge-m3 / MiniLM；构建/搜索/RRF 融合；默认只读本地） | `python tools/kb.py index chunk-embed` |
| `kb_terms.py` | 中文 query → 英文学术术语扩展（L3 跨语言检索；只追加、不改原 query） | `python tools/kb_terms.py --selftest` |
| `kb_graph.py` | 多跳推理 / 枢纽与桥接页 | `python tools/kb_graph.py --path A B` |
| `kb_where.py` | **「库内有没有 X」四目录检索**（逐目录报命中数；NULL 断言前必跑） | `python tools/kb_where.py "graphene"` |
| `kb_backlinks.py` | 链接图分析与补链建议 | `python tools/kb_backlinks.py --suggest` |
| `kb_lint.py` | 分级 lint 检查（`--quick` / `--deep` / `--fix`） | `python tools/kb_lint.py --quick` |
| `kb_lint_deep.py` | 扩展检查族 A–F（由 `kb_lint --deep` 调度；也可 `--selftest`） | `python tools/kb_lint_deep.py --selftest` |
| `kb_toolcheck.py` | **实跑**每个工具的 `--selftest`/`--help` + 编译 + 写盘防呆 | `python tools/kb_toolcheck.py` |
| `kb_stats.py` | 知识库统计仪表板 | `python tools/kb_stats.py` |
| `kb_cite.py` | GB/T 7714 引用格式化 | `python tools/kb_cite.py --page sources/xxx.md` |
| `kb_selftest.py` | 底座不变量自检（frontmatter/换行/出链/QC 目录解析） | `python tools/kb_selftest.py` |
| `lit_doctor.py` | **文献流水线体检**（46 项：配置/去重对账/欠账/索引/双运行时/任务） | `python tools/lit_doctor.py`（`--fix` 安全修复） |
| `lit_daily.py` | 每日发现（配置驱动、可续跑、退出码 0/2/3/4） | `python tools/lit_daily.py --resume` |
| `lit_discover.py` | 单方向检索（tier 阈值、分片并行、`cursor` 翻页） | `python tools/lit_discover.py "<查询>" "近一周" --limit 20` |
| `lit_digest.py` | 每日摘要渲染与勾选（取代三段手工 JSON） | `python tools/lit_digest.py --pick "battery#1"` |
| `lit_fetch.py` | 取 OA 全文（**零验证优先**：Europe PMC/PMC PoW → OpenAlex 仓库副本 → Unpaywall → 出版社；自动串 `lit_si`；全失败退 4） | `python tools/lit_fetch.py --in <picks.json> --outdir raw/pdf` |
| `lit_si.py` | **SI 存在性判定 + 自动获取**（判据只认原文；Nature/Elsevier/Wiley 可自动） | `python tools/lit_si.py scan "<pdf>"` ／ `fetch "<pdf>" --apply` |
| `lit_browser_fetch.py` | **浏览器兜底**：真实 Edge + 类人鼠标过验证，补正文与 SI；**按域配额/冷却/熔断**（`lit_config.yaml: rate_policy`），`elsevier`/`iop`/`aip` 默认 0；默认干跑；0/3/4/2（被推迟≠失败）；`--probe` 探域健康 | `python tools/lit_browser_fetch.py --probe` ／ `--latest --apply --import` |
| `lit_manual_import.py` | 手工下载 PDF 收编入库（DOI 匹配+改名+台账） | `python tools/lit_manual_import.py` |
| `lit_batch.py` | 批量提取/建卡的欠账台账（单篇失败不中断整批） | `python tools/lit_batch.py --status` |
| `lit_extract.py` | 单 PDF 图文提取（原子写；`--json` 产物报告） | `python tools/lit_extract.py "<pdf>" --json` |
| `lit_ingest.py` | 建卡骨架 **＋ 骨架门禁**（退出码 0/1/2 有语义） | `python tools/lit_ingest.py --all-text --apply` |
| `lit_finish.py` | 入库收尾（index.md 行 / log_ops.md / 索引） | `python tools/lit_finish.py --since 2026-10-09 --apply` |
| `lit_gapscan.py` | 缺口扫描 → 下一轮检索式（带出处与信号） | `python tools/lit_gapscan.py --queries` |
| `lit_catalogue.py` | 去重目录构建（缓存增量；缩水 >5% 拒绝覆盖） | `python tools/lit_catalogue.py --stats` |
| `lit_journals.py` | 期刊白名单维护（多学科池、按名解析 ISSN、调 tier） | `python tools/lit_journals.py --list` |
| `kb_dois.py` | 库内 DOI 清单（去重键之一；缓存增量） | `python tools/kb_dois.py` |
| `qc_base_check.py` | 五个 `.base` 选中集合重算 + 漂移守门 | `python tools/qc_base_check.py --check` |
| `qc_proj_sources.py` | 项目卡字段门禁（全量 PASS 基线） | `python tools/qc_proj_sources.py --dir projects/myproj-review/sources` |
| `qc_proj_names.py` | 项目卡 ↔ PDF/Extract/SI **命名归属矩阵**（只读；stem/完整标题/DOI/词元/首页标题多判据） | `python tools/qc_proj_names.py --project projects/myproj-review` |
| `qc_proj_assets.py` | 项目 Extract **图片链接审计**（只读；括号配平解析，不用 `[^)]+`） | `python tools/qc_proj_assets.py --project projects/myproj-review` |

> ⚠️ **运行产物落点 2026-10-10 起**：`raw/notes/lit-watch/`（配置键 `paths.runs_dir`，
> 经 `kb_lib.lit_runs_dir(cfg, 子目录)` 派生）。`_archive/lit-watch/lit-runs/` 只剩一次性历史件。
> 详表见 skill `lit-watch` 的「产物去哪了」一节。

---

### kb_lib.py — 共享库

被其他工具导入的公共函数库，不直接运行。

主要功能：
- YAML frontmatter 解析（轻量实现，不依赖 pyyaml）
- 中文分词（jieba）+ 英文/化学式切分
- 别名映射构建
- 字段加权 token 计算

---

### kb_build_index.py — 索引构建

产出文件到 `wiki/.index/`：
- `meta.json` — **AI 查询整份读入**的元数据（2026-10-15 实测 939 KB）
- `meta_fm.json` — 🆕 预取的 frontmatter 限定词（`source_reliability` /
  `evidence_base` / `si_status`），**检索层按需加载**（247 KB）。刻意与 `meta.json`
  分开：后者是每次查询整份读入的文件，内嵌这 247 KB 会让它 +26%
- `meta_full.json` — 内部版（含出链/hash/fm，工具专用）
- `bm25.json` — BM25 倒排索引
- `meta_lite.json` — 精简索引。⚠️ **目前没有任何工具读它**（仅 `kb_stats` /
  `kb.py --doctor` 列其大小）。实测 712 KB —— 旧文档写的「<500KB」是**失效声明**，已更正。
  按本库「已声明 ≠ 已生效」纪律：别把这份未接线的设计当成正在起作用的功能。

```bash
python tools/kb_build_index.py            # 增量构建（只重算变化的页面）
python tools/kb_build_index.py --full     # 全量重建
python tools/kb_build_index.py --lite     # 额外生成 meta_lite.json（无消费者，见上）
python tools/kb_build_index.py --embed    # 同时构建嵌入索引
python tools/kb_build_index.py --stats    # 只打印统计
python tools/kb_build_index.py --add sources/新论文.md  # 增量添加指定页面
```

---

### kb_search.py — 旧检索兼容层

新调用用 `kb.py search/ask`。旧脚本支持三种模式：
1. **BM25**（旧脚本默认）：中文分词 + 字段加权 + 别名扩展
2. **语义**（`--semantic`）：嵌入向量余弦相似度
3. **混合**（`--hybrid`）：BM25 + 语义 RRF + 强制本地 CrossEncoder 精排

```bash
python tools/kb_search.py "固态电解质 界面 稳定性"
python tools/kb_search.py "SSE 水解" --type concept,entity
python tools/kb_search.py "MEE 极性指数" -k 5 --json
python tools/kb_search.py --resolve "SSE"              # 只做别名解析
python tools/kb_search.py --stats                       # 索引概览
python tools/kb_search.py --semantic "固态电解质界面"    # 语义检索
python tools/kb_search.py --hybrid "锂沉积效率"          # 混合检索
```

---

### kb_semantic_search.py — 语义检索

独立语义检索引擎，支持 sentence-transformers（首选）或 scikit-learn TF-IDF+SVD（降级）。

```bash
python tools/kb_semantic_search.py --build              # 构建嵌入索引
python tools/kb_semantic_search.py --add PAGE ...       # 增量更新
python tools/kb_semantic_search.py --query "固态电解质"  # 语义检索
python tools/kb_semantic_search.py --hybrid "锂沉积"     # 混合检索
```

依赖：`pip install sentence-transformers` 或 `pip install scikit-learn`

---

### kb_backlinks.py — 链接图分析

分析 wiki 链接图，找出孤立页面，生成补链建议。

```bash
python tools/kb_backlinks.py              # 概览：链接图统计 + 孤立页面
python tools/kb_backlinks.py --suggest    # 为孤立页面生成补链建议
python tools/kb_backlinks.py --suggest --type concept   # 只处理某类页面
python tools/kb_backlinks.py --page 固态电解质          # 查某页的入站/出站
```

---

### kb_lint.py — 分级 Lint

质量检查工具，分 Quick/Deep 两种模式。

```bash
python tools/kb_lint.py --quick                          # 最近 7 天 ingest 的页面
python tools/kb_lint.py --quick --days 3                 # 最近 3 天
python tools/kb_lint.py --quick --topic "锂金属电池"      # 指定主题
python tools/kb_lint.py --quick --pages sources/xxx.md    # 指定页面
python tools/kb_lint.py --deep                           # 全库深度检查
python tools/kb_lint.py --deep --json                    # JSON 输出
```

检查项：frontmatter 完整性、source 页专项、wikilink 有效性、出度/入度、warning 标记、entity 深度、topic 覆盖、index 一致性、重复别名、交叉引用密度、孤立页面、日志一致性。

---

### kb_stats.py — 统计仪表板

快速查看知识库整体健康状况。

```bash
python tools/kb_stats.py              # 完整统计概览
python tools/kb_stats.py --json       # JSON 格式输出
python tools/kb_stats.py --top 20     # 列出前 20 项
python tools/kb_stats.py --tags       # 详细标签分布
python tools/kb_stats.py --orphans    # 仅显示孤立页面
```

---

### kb_cite.py — GB/T 7714 引用格式化

从 wiki source 页生成标准引用字符串。

```bash
python tools/kb_cite.py --page sources/2022-示例卡片-示例期刊.md
python tools/kb_cite.py --page 2020-示例卡片-示例期刊
python tools/kb_cite.py --authors "Alpha G.M.; Beta S.T.; Gamma G." \
    --year 2022 --title "A Synthetic Example Title" --journal PNAS
python tools/kb_cite.py --page sources/xxx.md --copy    # 复制到剪贴板
```

输出示例：
```
[1] ALPHA G M, BETA S T, GAMMA G. 示例论文标题[J]. PNAS, 2022.
    DOI:10.1073/pnas.2200000001
```

---

## 依赖

- **必需**：Python 3.10+
- **检索分词**：`pip install jieba`
- **语义检索与本地精排（hybrid 必需）**：`pip install sentence-transformers`
- **纯语义检索的降级后端**：`pip install scikit-learn numpy`（不允许冒充 hybrid 精排）
- **PDF 提取**：`pip install PyMuPDF`
- **剪贴板**：`pip install pyperclip`（可选，用于 kb_cite.py --copy）

---

## 命名规范

所有主工具链文件遵循：
- 前缀：`kb_`
- 分隔符：下划线（非连字符）
- 后缀：`.py`
