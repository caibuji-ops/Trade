# CLAUDE.md

> 本文件是 Claude Code 在本项目内的操作手册。每次开始新任务时先读完此文件。
> 项目战略和 universe 见 `AI_Infra_Alpha_Plan_v2.md` 与 `config/universe_v2.yaml`。

---

## 1. 项目身份

**项目名**: `ai_infra_alpha`
**定位**: AI 主题股票的定价错位狩猎系统(基本面研究增强工具)
**用户**: 单一资深分析师,熟悉 Python、量化建模、半导体/科技/电力行业
**部署环境**: VS Code(本地编辑) + Google Colab A100(GPU 重活) + Google Drive(持久化)

**这不是什么**:
- ❌ 自动交易系统
- ❌ 实时高频信号生成器
- ❌ 网页或移动端应用
- ❌ 推荐引擎(它给分析师看的,不是给散户看的)

**这是什么**:
- ✅ 把分析师 80% 的机械数据采集和比率计算自动化的研究工具
- ✅ 一个能区分"已透支"和"被错价"的多因子评分系统
- ✅ 输出可解释的研报,每个数字都能追溯到原始数据

---

## 2. 必读上下文

开工前**按此顺序**读完:

1. `AI_Infra_Alpha_Plan_v2.md` — 战略、覆盖范围、模块结构、阶段路线
2. `config/universe_v2.yaml` — 18 只标的元信息
3. `priced_in_detector_spec.md` — Phase 2 核心模块的完整规范
4. 当前所在 Phase 对应的 notebook(如 `notebooks/02_universe_build.ipynb`)

如果用户的问题涉及具体技术问题(如"如何解析 SEC XBRL"),先 `view` 相关 SKILL.md(若存在),再回答。

---

## 3. 不可妥协的工程纪律

这九条是底线,违反任何一条都会破坏整个系统的有效性。

### 3.1 Point-in-time 是绝对底线

**任何**涉及历史数据的查询必须用 `filed_date`(报送日)而不是 `period_end`(财报期末)作为可见时点。

```python
# ❌ 错误 — 引入未来函数
df = financials.where(financials.period_end <= as_of)

# ✅ 正确 — 使用报送日,模拟"当时已知"
df = financials.where(financials.filed_date <= as_of)
```

任何回测、SRG 计算、估值历史比较违反此规则,所有结果都会失真,且这种 bug 在生产环境很难被发现。

### 3.2 数据缺失必须显式处理,不静默吞掉

```python
# ❌ 错误
def compute_srg(...):
    eps_now = get_consensus_eps(...)
    eps_6m_ago = get_consensus_eps(...)
    return (eps_now - eps_6m_ago) / eps_6m_ago * 100  # eps_6m_ago 可能是 None 或 0

# ✅ 正确
def compute_srg(...):
    eps_now = get_consensus_eps(...)
    eps_6m_ago = get_consensus_eps(...)
    if eps_now is None or eps_6m_ago is None or abs(eps_6m_ago) < 1e-6:
        return 0.0, {'note': 'consensus EPS unavailable', 'confidence': 'low'}
    return ...
```

每个返回 score 的函数都必须返回 `(score, evidence_dict)`,evidence 里说清楚发生了什么。

### 3.3 所有 ingest 模块必须支持断点续传

网络中断、API 限流、Colab 实例重启都不能让脚本从头跑。每个 ingest 函数:
1. 先查 db 看哪些 ticker × 日期组合已经有数据
2. 只 fetch 缺失的部分
3. 写入数据时用 `INSERT OR REPLACE`(DuckDB 用 upsert 模式)

### 3.4 永远不要硬编码 API key

所有密钥走 `os.environ` + Colab Secrets:

```python
# ❌ 永远不要
TIINGO_KEY = "abc123..."

# ✅ 正确
import os
TIINGO_KEY = os.environ.get("TIINGO_API_KEY")
if not TIINGO_KEY:
    raise RuntimeError("Set TIINGO_API_KEY (Colab Secrets or env var)")
```

`config/data_sources.yaml` 里只放占位符,不放实际值。

### 3.5 所有外部 API 调用必须 retry + backoff + 速率限制

用 `tenacity`:

```python
from tenacity import retry, wait_exponential, stop_after_attempt, retry_if_exception_type
import requests

@retry(
    wait=wait_exponential(multiplier=1, min=2, max=60),
    stop=stop_after_attempt(5),
    retry=retry_if_exception_type((requests.HTTPError, requests.Timeout)),
)
def fetch_with_retry(url, **kwargs):
    resp = requests.get(url, **kwargs, timeout=30)
    resp.raise_for_status()
    return resp.json()
```

加上每秒 N 次的速率限制(用 `ratelimit` 或自实现 token bucket)。

### 3.6 比率函数必须是纯函数 + pytest 测试

```python
# ai_infra_alpha/analytics/ratios.py
def gross_margin(income_stmt: pd.DataFrame) -> pd.Series:
    """Gross margin = (revenue - cogs) / revenue."""
    return (income_stmt['revenue'] - income_stmt['cogs']) / income_stmt['revenue']

# tests/test_ratios.py
def test_gross_margin_basic():
    df = pd.DataFrame({'revenue': [100, 200], 'cogs': [60, 140]})
    result = gross_margin(df)
    pd.testing.assert_series_equal(result, pd.Series([0.40, 0.30]))

def test_gross_margin_zero_revenue():
    df = pd.DataFrame({'revenue': [100, 0], 'cogs': [60, 0]})
    result = gross_margin(df)
    assert pd.isna(result.iloc[1])
```

`analytics/` 下任何函数没有对应测试,**视为未完成**。

### 3.7 LLM 输出必须强制 JSON schema

绝对不要把 LLM 的自由文本直接灌进 db。用 `outlines` 或 `jsonformer`:

```python
import outlines

schema = """{
    "type": "object",
    "properties": {
        "tone_change": {"enum": ["more_optimistic", "more_cautious", "no_change"]},
        "evidence": {"type": "string", "maxLength": 500}
    },
    "required": ["tone_change", "evidence"]
}"""

generator = outlines.generate.json(model, schema)
result = generator(prompt)  # 保证是合法 JSON
```

### 3.8 所有数据写入前过 `validate.py`

```python
def validate_financials(df: pd.DataFrame) -> ValidationReport:
    errors, warnings = [], []
    if (df['filed_date'] < df['period_end']).any():
        errors.append('filed_date < period_end (impossible)')
    if df.duplicated(['ticker', 'period_end']).any():
        errors.append('duplicate (ticker, period_end)')
    if (df['revenue'].pct_change(periods=4).abs() > 2.0).any():
        warnings.append('YoY revenue change >200% — review needed')
    return ValidationReport(errors=errors, warnings=warnings)
```

errors 非空 → 拒绝写入。warnings 非空 → 写入但记录到 `data/validation_log/`。

### 3.9 模块化纪律

- 单个 Python 文件不超过 500 行
- 一个模块一个职责。比如 `ingest_estimates.py` 只负责一致预期数据的拉取和入库,不要混入比率计算
- notebook 只用于演示和探索性分析,**核心逻辑必须在 `.py` 文件里**
- 不要为了"方便"在 utils 里堆通用函数。每个工具放到它最相关的模块

---

## 4. 当前阶段优先级

**今天的位置**: Phase 1 启动前 / Phase 1 进行中(以 git 状态为准)

每完成一个阶段,在本节顶部更新位置标记。

### Phase 1(Week 1)— 数据骨架

完成标准:
- [ ] `pyproject.toml` + 项目目录结构
- [ ] `config/universe_v2.yaml` 加载并校验
- [ ] DuckDB schema 建立(参考 v2 plan 第 4 节的表定义)
- [ ] 18 只标的的 5 年价格 + 季频财务全部入库
- [ ] **★ v2 新增**: `ingest_insider.py`(SEC Form 4)
- [ ] **★ v2 新增**: `ingest_short_interest.py`(月度数据)
- [ ] **★ v2 新增**: `ingest_estimates.py`(一致预期 EPS NTM,Tiingo 优先)
- [ ] `validate.py` 全面通过

### Phase 2(Week 2)— 错价检测引擎(★ 核心阶段)

完成标准:
- [ ] `analytics/ratios.py` + `analytics/valuation.py` + 测试通过
- [ ] **★** `analytics/priced_in_detector.py` 五个子指标完整实现 + 全部测试通过
- [ ] **★** 历史回归测试:PLTR 2024 Q4、SMCI 2024 Q1 顶部前 priced_in_score > +50
- [ ] **★** 历史回归测试:NVDA 2023 Q1 启动前 priced_in_score < -30
- [ ] `models/quadrant_classifier.py`
- [ ] `analytics/factors.py` 升级为 v2 的合成评分公式
- [ ] notebook 04: 跑通 18 只标的的四象限分类输出

**Phase 2 不通过不要进 Phase 3**。priced_in_detector 是 v2 的灵魂模块,如果它有 bug,后续所有报告都会有结构性偏差。

### Phase 3(Week 3)— NLP/LLM 层(Colab A100)

完成标准:
- [ ] `nlp/filings_parser.py`(10-K Item 切分)
- [ ] `nlp/sentiment_finbert.py`(批量推理)
- [ ] `nlp/llm_summary.py` + vLLM 服务(Qwen2.5-72B 或 Llama-3.3-70B 4bit)
- [ ] `nlp/risk_extractor.py`(年度 Item 1A 比对)
- [ ] notebook 05 端到端跑通

### Phase 4(Week 4)— 整合与报告

完成标准:
- [ ] `models/threat_detector.py` 8 条威胁规则
- [ ] `models/catalyst_engine.py` 7 条利好规则
- [ ] `reports/company_card.py`、`reports/basket_summary.py`、`reports/quadrant_map.py`
- [ ] `scripts/daily_update.py` cron 入口
- [ ] notebook 07 端到端出一份完整研报

---

## 5. 项目目录约定

```
ai_infra_alpha/
├── CLAUDE.md                          # 本文件
├── AI_Infra_Alpha_Plan_v2.md          # 战略
├── priced_in_detector_spec.md         # Phase 2 模块详细规范
├── pyproject.toml                     # uv 或 poetry 管理
├── config/
│   ├── universe_v2.yaml
│   ├── data_sources.yaml              # API 端点 + 占位符
│   ├── factors.yaml                   # 因子权重、阈值
│   └── settings.yaml                  # 全局参数
├── ai_infra_alpha/                    # 主包
│   ├── data/                          # ingest 层
│   ├── analytics/                     # 比率、估值、错价检测
│   ├── nlp/                           # 文本处理(GPU 重活)
│   ├── models/                        # 规则引擎、分类器、预测模型
│   ├── reports/                       # 输出生成
│   └── utils/                         # logging、cache、Colab helper
├── notebooks/                         # 演示用,不放核心逻辑
├── scripts/                           # cron 入口
├── data/                              # gitignore,本地缓存
│   ├── duckdb/
│   ├── parquet/
│   ├── filings/
│   └── validation_log/
└── tests/
    ├── test_ratios.py
    ├── test_priced_in_detector.py     # ★ Phase 2 关键
    └── fixtures/
```

**绝对不要**:
- 创建 `ai_infra_alpha/web/` 或 `dashboard/`(用户明确不要前端)
- 在根目录堆 `helper.py` / `tools.py` / `misc.py`(无归宿的工具函数是反模式)
- 把 Jupyter notebook 当主要交付物(notebooks 是演示,代码在 `.py` 里)

---

## 6. 常用命令

### 6.1 环境

```bash
# 一次性安装
uv sync                                        # 或 poetry install

# 运行测试
pytest tests/                                  # 全部
pytest tests/test_priced_in_detector.py -v    # 单文件
pytest tests/ --cov=ai_infra_alpha            # 含覆盖率

# 类型检查(可选但推荐)
mypy ai_infra_alpha/

# 格式化
ruff format .
ruff check . --fix
```

### 6.2 数据流水线

```bash
# 一次性首次填库(慢,半小时左右)
python -m ai_infra_alpha.scripts.initial_load

# 日度更新(快)
python -m ai_infra_alpha.scripts.daily_update

# 周度因子刷新
python -m ai_infra_alpha.scripts.weekly_factors

# 季度全量刷新(财报季后跑)
python -m ai_infra_alpha.scripts.quarterly_refresh

# 单股研报生成
python -m ai_infra_alpha.scripts.generate_report --ticker MU
```

### 6.3 Colab A100 工作流

VS Code 通过 SSH 连到 Colab,代码在 Colab 实例的 `/content/ai_infra_alpha/`:

```bash
# 在 Colab 终端
cd /content/ai_infra_alpha
git pull origin main
uv sync

# 启动 vLLM 服务(NLP 重活)
python -m ai_infra_alpha.nlp.serve_vllm --model qwen2.5-72b-instruct-awq

# 在另一终端跑 NLP 流水线
python -m ai_infra_alpha.scripts.run_nlp_pipeline
```

数据持久化必须落到 `/content/drive/MyDrive/ai_infra_alpha/data/`,Colab 实例销毁后才不会丢。

---

## 7. 项目特定的"陷阱清单"

这些是已知会让人浪费时间的坑,提前知道。

### 7.1 yfinance 数据质量陷阱

- 偶尔某个 ticker 返回空 DataFrame(API 抽风),不要假设非空。每次调用后 `assert not df.empty` 或返回 None
- 财报数据偶有重述,不会自动更新到老条目。SEC EDGAR 才是权威源
- `yf.Ticker.recommendations` 在某些标的上完全没数据,要做空值保护
- 历史远期 P/E **必须自构造**(`price / consensus_eps_ntm`),yfinance 没有现成历史

### 7.2 SEC EDGAR XBRL 陷阱

- 同一概念不同公司用不同 tag(`Revenue` vs `Revenues` vs `SalesRevenueNet`),需要 fallback chain
- 修订版 10-K/10-Q 会有新的 accession number,旧版不会消失。用 `filed_date` 最新者
- Form 4 区分 `transactionCode='P'`(买)和 `'S'`(卖),还有 `'A'`(授予)、`'M'`(行权),不要全部当买卖
- 10b5-1 标志位在 Form 4 的 footnote 中,需要文本解析。无法识别时归为 'discretionary' + 标记低置信度

### 7.3 一致预期数据陷阱

- yfinance 的预期数据稀疏到几乎没用。**第一笔付费数据预算应该花在这里**(Tiingo Power $30/月起步)
- 不同源的 EPS NTM 定义不一致(GAAP vs 非 GAAP、是否含 SBC)。一个项目内只用一个源,记录定义
- 预期数据更新有滞后,新出炉的财报后 1-2 天才会更新预期。SRG 计算需要错开这个窗口

### 7.4 短期持仓数据陷阱

- 美股短期持仓是**月度数据**(NYSE 中旬、月底两个 settlement date)。其他地方的"日度短期持仓"基本是估算
- 某些 ETF、新上市股票没有短期持仓数据,要做空值保护
- short_recovery 子指标在数据缺失时返回 50(中性),不要假装有数据

### 7.5 Tier 5 追踪股的特殊处理

VRT、MRVL、NVDA 在 universe 里仓位为 0,但**仍然必须每日更新数据**。它们是市场情绪温度计,跳过它们 → quadrant_map 失效、轮动信号失效。

```python
# ingest 时不要因为 target_allocation = [0, 0] 就跳过
if security.get('tracking_only'):
    # 仍然 ingest,只是不计入仓位汇总
    pass
```

### 7.6 vLLM 在 Colab 的 OOM

A100 80GB 跑 Qwen2.5-72B-Instruct-AWQ 4bit 量化版**勉强够用**,但 batch size 一定要小:

```python
# vLLM 启动参数
LLMArgs(
    model="Qwen/Qwen2.5-72B-Instruct-AWQ",
    quantization="awq",
    max_model_len=8192,             # 不要给到默认 32k
    gpu_memory_utilization=0.92,    # 不要 > 0.95
)
```

如果 OOM 频发,降级到 Qwen2.5-32B 或者用 Llama-3.3-70B-Instruct AWQ。

---

## 8. 写代码时的偏好

### 8.1 类型标注

所有公开函数(模块外可调用)必须有类型标注。私有函数推荐但非强制。

```python
def detect_priced_in(
    ticker: str,
    as_of: date,
    db: DuckDBPyConnection,
    *,
    financial_score: float | None = None,
) -> PricedInReport:
    ...
```

### 8.2 数据结构

- 配置和单股报告用 `dataclass(frozen=True)` 或 `pydantic.BaseModel`
- 表格类数据全部 pandas DataFrame,不要自创类
- 时间序列数据列名标准化:`date` 是 `pd.Timestamp`,`ticker` 是 `str`

### 8.3 日志

用 `loguru`,不用 `logging`。每个 ingest 任务记录:
- 开始时间
- 处理的 ticker × 时段
- 拉取到的行数
- 失败的 ticker 列表

```python
from loguru import logger
logger.info(f"Ingesting {ticker} prices from {start} to {end}")
```

### 8.4 文档字符串

每个公开函数的 docstring 包含:
- 一句话说做什么
- Parameters 段(参数语义)
- Returns 段(返回值语义,含范围/单位)
- 任何非显然的边界行为

```python
def compute_srg(ticker: str, as_of: date, db) -> tuple[float, dict]:
    """Compute Story-Reality Gap score.

    Compares current forward P/E (as percentile of 5Y history) against
    NTM EPS consensus revisions over the past 6 months. Estimates running
    ahead of consensus revisions indicates priced-in story.

    Parameters
    ----------
    ticker : str
    as_of : date
        Point-in-time cutoff. All data after this date is excluded.
    db : DuckDBPyConnection

    Returns
    -------
    score : float in [-100, 100]
        Negative = mispriced (low P/E percentile + strong upward revisions)
        Positive = priced in (high P/E percentile + flat or down revisions)
    evidence : dict
        Explanatory fields including pe_5y_percentile, eps_revision_6m_pct.
    """
```

---

## 9. 不要做的事(明确禁止清单)

- ❌ 不要加 Telegram/Discord 推送、Slack 集成
- ❌ 不要写自动下单逻辑(连"半自动"都不要)
- ❌ 不要做 Streamlit/Gradio dashboard
- ❌ 不要把 priced_in_detector 写成黑盒,evidence dict 是必需输出
- ❌ 不要为了"方便"用 polars 替代 pandas(生态薄,会增加未来维护成本)
- ❌ 不要在 Phase 1 阶段就开始优化性能。先正确,再快
- ❌ 不要"顺便加上"用户没要求的功能
- ❌ 不要写 LLM 自由文本到 db。强制 JSON schema
- ❌ 不要在代码里硬编码 ticker 列表或权重(全部走 config)
- ❌ 不要用 `print()` 调试。用 `loguru`
- ❌ 不要在 import 时执行重计算或 IO(放到函数体里,延迟执行)
- ❌不要尝试调用 Tiingo、FMP、Finnhub 等付费数据 API,即使你认为某个数据缺失会让模块工作不完整。所有数据严格使用免费源(yfinance、SEC EDGAR、FRED、EIA、NYSE/NASDAQ 公开数据)。数据缺失按 confidence='low' 处理。

---

## 10. 沟通约定

### 10.1 何时需要确认

以下情况必须停下问用户:
1. 计划文件(v2 plan、universe、spec)和用户消息冲突
2. 需要新购付费数据源(预算决定)
3. 一个 Phase 即将完成,需要确认进入下一 Phase
4. 发现某个标的的数据质量严重不可用,可能需要从 universe 移除
5. 历史回归测试不通过(PLTR/SMCI/NVDA 那三个)— 这意味着 priced_in_detector 有 bug

### 10.2 何时直接执行

- 写代码、改 bug、加测试、补文档
- 在 Phase 内的子任务调度
- 代码格式化、类型补充、docstring 完善
- 数据校验失败的处理(按 validate.py 规则即可)

### 10.3 报告进度

每完成一个 Phase 的子任务,简洁汇报:
```
✓ ingest_insider.py 完成,18 只标的过去 2 年 Form 4 全部入库
✓ tests/test_insider_ingest.py 通过(7/7)
- 警告:VST 缺少 2024 Q3 之前的 Form 4 数据,已标记低置信度
```

不要写大段总结,不要重复用户已经知道的东西。

---

## 11. 与 v1 的关系

`AI_Infra_Alpha_Plan.md`(v1)和 `universe.yaml`(v1)文件**保留在仓库**作为历史参考,但**不再实施**。任何与 v2 冲突的内容**以 v2 为准**。

如果发现 v2 文档有矛盾或不清楚,先看用户最近的对话(可能用户已经覆盖了某条),再问。

---

## 12. 版本与变更

| 日期 | 版本 | 变更 |
|---|---|---|
| 2026-04-25 | v1.0 | 初版 |

每次本文件有重大变更(规则修订、阶段切换),在此表加一行。

---

**操作手册结束。开工前最后一遍核查:point-in-time、数据缺失显式处理、断点续传、密钥不硬编码、ratio 函数有测试、LLM 输出强制 JSON。**
