---
name: kb-query
description: 在本知识库里检索并回答问题（传统 RAG、Agentic RAG、分层证据、原文回指）。用户提出需要库内证据的问题、要求比较机制/争议/趋势或核对原文时使用。首选 kb.py ask/search，不要先读 index.md 全表或手工 grep。
---

# 库内检索与作答

工作目录为库根。**统一首选入口是 `kb.py`**；旧 `kb_search.py`、`kb_route.py` 等是兼容层。
先用 `python tools/kb.py tools --json` 查看 AST 静态生成的工具清单，不要凭记忆猜冷门脚本参数。

## 第一原则：先选策略，再分层验证

| 问题 | 规范命令 |
|---|---|
| 定义、术语、单点事实 | `python tools/kb.py ask "什么是固态电解质" --strategy simple --json` |
| 比较、机制、争议、趋势、多子问题、证据核验 | `python tools/kb.py ask "比较 A 与 B 并核对证据" --strategy agentic --json` |
| 不确定 | `python tools/kb.py ask "<问题>" --strategy auto --json` |
| 显式传统检索 | `python tools/kb.py search "SSE 水解" --mode hybrid -k 10 --json` |
| 兼容分层包 | `python tools/kb.py route "<查询>" --budget 5,5,8` |
| 只查原文 | `python tools/kb.py corpus "<原文字段>" -k 8 --json` |

传统 `hybrid` 的顺序是 **BM25 + 向量候选 → RRF → 本地 CrossEncoder → Top-K**；RRF 不等于 Rerank。
精排不可用、索引过期或推理失败时明确失败，不会静默退回 BM25。纯 `--mode bm25` 可用于快速词项排查，
但不能声称经过语义召回或精排。

Agentic 模式是有界的**证据检索器**：默认最多 6 步，支持外部 JSON 子查询计划、图扩展、证据去重和停止原因。
最终综合由调用方模型依据 `synthesis_request` 完成；`ready_for_synthesis` 不等于「已经生成答案」。
外部计划格式为 `{"subqueries": ["子问题 1", "子问题 2"], "reason": "..."}`，用 `--plan plan.json` 传入。

| 层 | 内容 | 证据地位 |
|---|---|---|
| L1 | concept / entity / topic | **本库的当前综合**——二手概括 |
| L2 | source | **单篇论文的主张** + `source_reliability` |
| L3 | raw 全文块 | **原文字面表述**，可回指 `文件:行号` |

🔴 **混排会让 Agent 把二手综合当一手证据引用**。引用 L1 时必须意识到它需要 L2/L3 支撑。
留意 `signal.top_score` 与 `low_confidence`：**BM25 没有分数下限，任何查询都会凑满 k 条**；
普遍低分应视为**知识空白**，而不是硬答。

## L3 块级检索模式（2026-11-20）

L3 的 raw 全文大多是英文，中文 query 直接 BM25 会漏。`kb_corpus` 默认启用
`kb_terms` 中文→英文学术术语扩展（只追加、不改原 query；元素符号 + “掺杂”自动映射为
`vanadium-doped` 等）。2026-11-20 在 50 条 gold v2 上的最终结果：

- BM25 + 术语扩展：块 R@8 0.600 / MRR 0.330；
- **BGE-M3 + 标题前缀的 `hybrid_rerank`：块 R@8 0.667 / MRR 0.436**，已设为 `kb.py ask/route`
  的 L3 默认；route p50 1.19 s、agentic p50 3.31 s（5–15 s 内）。

```bash
python tools/kb.py ask "<复杂问题>" --strategy agentic            # 默认 hybrid_rerank
python tools/kb.py ask "<问题>" --corpus-mode bm25                # 精确词法/快速排查
python tools/kb.py corpus "<查询>" -k 8                           # 低层 corpus 默认 bm25+术语扩展
python tools/kb.py corpus "<查询>" --mode hybrid_rerank           # 显式块级混合+精排
```

⚠️ `hybrid_rerank` 需先 `python tools/kb.py index chunk-embed`（当前索引 46,568 块 / BGE-M3 1024 维 /
190.7 MB / 标题+正文 / 512 token）。缺索引时 `kb.py ask` 会明确报错，不会静默退回 BM25。
CLI 首次查询含模型加载约 25 s；`python tools/kb.py serve start --warm` 后热态 1–5 s。
CUDA 已装（torch 2.11.0+cu128 / RTX 3060 6 GB）；CPU 下 hybrid 约 13.5 s，不建议默认。

## 自适应预算与图扩展（2026-11-20）

`kb.py ask` 默认启用**按意图调整 L1/L2/L3 预算**（`--no-adaptive` 可关闭）：

- 比较：L1 6 / L2 8 / L3 6；
- 机制：L1 5 / L2 8 / L3 8；
- 争议：L1 5 / L2 8 / L3 10；
- 数字/证据核验：L1 3 / L2 6 / L3 12；
- 多跳：L1 6 / L2 8 / L3 6；
- 多条命中时逐层取 max；未命中任何意图时回退 5/5/8。

图扩展默认 `--graph-policy auto`：**只有明确多跳/关系意图才跑**（“从…到…”“推理链”“路径”“谁引用谁”），
普通比较/机制不再空转。可显式 `--graph-policy always|never`；`--no-graph` 等价 never。
机制/争议类页面召回弱时，优先用 `--no-adaptive` 对照，确认不是预算收窄造成的。

## L1/L2 页面召回模式（2026-11-20）

`kb.py ask/route` 默认 `--page-mode auto`：**争议类用 hybrid，其余用 bm25**。
在 gold v3 的 mechanism+controversy（45 条）上：

| 页面模式 | R@10 | MRR | nDCG@10 | p50 |
|---|---:|---:|---:|---:|
| bm25 | 0.456 | 0.837 | 0.513 | 1.18 s |
| hybrid | 0.483 | 0.744 | 0.498 | 5.67 s |
| **auto（争议 hybrid + 其余 bm25）** | **0.491** | **0.864** | **0.548** | **1.22 s** |
| auto_fast（争议 bm25+扩展） | 0.474 | 0.848 | 0.529 | 1.43 s |

- 机制类：bm25 最好；hybrid 反而降 nDCG。
- 争议类：hybrid 显著最好（R 0.408→0.567、nDCG 0.456→0.610）；auto 只在争议题付这个成本。
- `dense` 单路最差（R 0.366）；`hybrid_rrf` MRR 高但 recall/nDCG 低于 bm25。
- 全量 100 条 auto：页面 R@10 0.618→0.633、nDCG 0.571→0.585；但争议题 p95 11.9 s，
  尾延迟敏感用 `auto_fast`（p95 2.19 s）。
- 显式覆盖：`--page-mode bm25|dense|hybrid_rrf|hybrid|auto_fast`；`--page-expand` 可让 L1/L2 也用中英术语扩展。

## 常驻服务与本地精排

多次检索应使用常驻服务，避免每次进程重复初始化模型：

```bash
python tools/kb.py serve start --warm
python tools/kb.py serve status
python tools/kb.py serve stop
python tools/kb.py doctor --check-reranker
```

CLI 默认优先走服务，只有连接失败才在进程内执行；**HTTP 400/503 是真实错误，不会当成离线重试**。
`--no-server` 可显式绕开服务。端点包括 `/ask`、`/search`、`/route`、`/corpus`、`/resolve`、`/graph`。
BM25/meta 索引签名变化会自动重载索引并使图缓存失效；语料缓存也按文件签名重载。

⚠️ **两个调用方必须知道的端点边界**（2026-10-28 定稿）：

- `/corpus` 在**语料索引缺失**时返回 **503**（此前是 `count:0` 的假成功）——不要读成「库内无原文」。
  它**不会**自动发现「索引存在、只是落后于 raw」的陈旧；那由 `python tools/kb.py index corpus` 或
  `lit_doctor` 的收尾门禁报告。
- `/graph?path=A,B` 默认 **6 跳**，可用 `&depth=` 放宽；超出上限返回 `depth_limited:true`，
  **不等于「真不可达」**。深度上限为 50。

默认精排模型是 `BAAI/bge-reranker-base`，默认只读本地文件；可用 `MATSCI_RERANKER_MODEL` 指定本地模型。
首次下载必须显式 `--allow-download` 或 `MATSCI_RERANKER_ALLOW_DOWNLOAD=1`。
`doctor --check-reranker` 才真正测试加载，仅看配置不算通过。

## 检索-验证-综合循环

1. **检索**：简单问题取传统 Top-K；复杂问题取 Agentic 证据包。
2. **验证**：读 L2/L3 的 `source_reliability` / `evidence_base` / `si_status`，必要时打开原路径核对。
3. **交叉比对**：多个 source 对同一数字/结论比对，标注一致、分歧和适用条件。
4. **单源即标**：仅一篇支撑的结论必须写 `> ⚠️ 单源论断：...`。
5. **需要更多证据**：`kb.py corpus` 拿 L3 原文块，不靠 grep 代替语料检索。
6. **综合**：只依据 evidence 作答；关键结论附路径/行号，`gaps` 非空时明确证据不足。

### 自适应检索深度

| 问题类型 | 策略 |
|---|---|
| 简单事实（定义、数值） | `ask --strategy simple`，先读 Top-3 |
| 综合分析（机制对比、趋势） | `ask --strategy agentic`，保留 supporting_queries |
| 争议性 / 前沿 | Agentic + L3，逐一标注各方立场与证据强度 |
| 核对「页面数字是否忠于原文」 | 必须检查 L3 路径/行号/quote，**不要靠 grep** |
| 多跳关系 | Agentic 默认图扩展；也可用 `kb_graph.py --path A B` 等专用图工具 |

## 🔴 断言「库内无 X」之前必跑 `kb_where.py`

```bash
python tools/kb_where.py "X"
```

它跨**四个目录**检索并**逐目录报告命中数**：`raw/`、`wiki/`、
`projects/综述工程/references/`、`projects/综述工程/`。

**为什么必须**：2026-09-26 有三处独立检索都断言某篇全文不在库内，且都「写明了检索范围」——
但范围只有 `raw/`+`wiki/`，而全文一直在 `references/` 里。
⇒ **「已声明范围」≠「范围完备」**；缺省值最危险，因为它从不被写出来、因而不被审查。
对「缺失」的断言，证据强度天然低于对「存在」的断言：`grep → 0 命中` 只能证明「在我搜过的地方没有」。

## 索引维护与上下文预算

修改知识页或 raw 后按影响面刷新：

```bash
python tools/kb.py index build
python tools/kb.py index embed
python tools/kb.py index corpus
python tools/kb.py doctor
```

嵌入索引检查页面缺失/幽灵和同名内容哈希；语料索引逐文件检查 SHA-256。不要删哈希清单或放宽检查来让旧索引通过。
优先 `--json` 取精简结果，按需再读具体页面全文；L3 索引很大，只在前两层不足或必须原文核验时启用。

## 作答后

有长期价值的回答，询问用户是否保存到 `wiki/outputs/`；并追加 `wiki/log_ops.md`。
