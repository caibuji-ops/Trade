# AI 基础设施被低估板块——基本面分析框架计划书

**版本**: v1.0
**目标交付物**: 可在 VS Code + Google Colab (A100) 环境下运行的 Python 分析框架
**实施方**: Claude Code
**预计工期**: 4 周（4 个阶段）
**作者立场**: 资深行业研究员（科技/基建交叉领域）

---

## 0. 执行摘要

本计划书构建一套**针对 AI 基础设施被低估板块**的基本面分析与同业对标系统。核心论点：AI 算力 Capex 浪潮的真正瓶颈已从 GPU 转移到电力、热管理、先进封装设备和光模块连接——这些子行业目前仍按传统工业/半导体周期股估值，存在结构性重估空间。

系统将完成三件事：(1) 自动化抓取 15-25 只目标股票的基本面、估值、供应链、催化剂数据；(2) 构建多因子评分模型并执行同业对标；(3) 输出"威胁清单"与"利好清单"作为投研决策辅助。

**这不是自动化交易系统，也不是黑盒预测模型。这是一个把分析师 80% 的机械数据采集和比率计算工作自动化的研究增强工具。**

---

## 1. 投资论点与覆盖范围

### 1.1 为什么是"AI 物理层"？

市场对 AI 主题的定价已分化为两层：

- **第一层（被充分定价）**: NVDA、AMD、AVGO、MSFT、META 等。这些公司的远期 P/E 已包含强劲假设，预期与现实之间留白很小。
- **第二层（定价错位）**: 支撑 AI 计算运转的物理基础设施供应商。仍以工业品周期股的估值方法被覆盖（EV/EBITDA 8-15x），但需求曲线已悄然脱钩进入科技股式的多年增长。

支持这一论点的三组事实：
1. 美国能源信息署（EIA）和美国能源部（DOE）多个独立预测均显示数据中心用电量将在 2028 年前从约 4% 升至 6.7-12% 占全美总用电量。
2. 大型变压器全球交期已从 50 周左右延长到 120-150 周（根据多家电气设备厂商的 Q3 2025 业绩电话会披露）。
3. HBM 用 TCB（Thermo-Compression Bonding）键合机为 BESI/ASMPT/KLIC 三家寡头供货，且产能扩张周期约为 18-24 个月。

### 1.2 覆盖范围（Coverage Universe）

按四个篮子组织，共 22 只标的：

**篮子 A — 电力与冷却基础设施（核心仓位，5 只）**

| Ticker | 公司 | 论点要点 |
|---|---|---|
| VRT | Vertiv Holdings | 数据中心精密空调、配电、UPS 龙头；液冷转型 |
| ETN | Eaton | 电气元件、配电柜；数据中心订单簿可见度 18+ 月 |
| GEV | GE Vernova | 重型燃机+电网设备；天然气调峰发电直接受益 |
| PWR | Quanta Services | 电网施工承包商；输配电产能扩张唯一通道 |
| MOD | Modine Manufacturing | 数据中心冷却设备；从汽车热管理转型成功 |

**篮子 B — 半导体后段与特殊设备（次核心，5 只）**

| Ticker | 公司 | 论点要点 |
|---|---|---|
| AMAT | Applied Materials | 半导体设备综合龙头；先进封装、HBM 受益 |
| LRCX | Lam Research | 蚀刻、沉积；3D NAND + HBM 双驱动 |
| KLAC | KLA Corp | 量测设备近垄断；先进制程升级直接受益 |
| ONTO | Onto Innovation | 先进封装量测；纯度高的 HBM 概念 |
| KLIC | Kulicke & Soffa | TCB 键合机；HBM 寡头供应商之一 |

**篮子 C — 光连接与网络（机会仓，4 只）**

| Ticker | 公司 | 论点要点 |
|---|---|---|
| CIEN | Ciena | 光网络设备；DCI（数据中心互联）核心供应商 |
| COHR | Coherent Corp | 800G 光模块；CPO 共封装光学转型 |
| FN | Fabrinet | 光模块代工；NVDA、CIEN 关键供应链 |
| LITE | Lumentum | 高速光器件；800G→1.6T 升级周期 |

**篮子 D — HPC 转型矿企（投机仓，4 只）**

| Ticker | 公司 | 论点要点 |
|---|---|---|
| IREN | Iris Energy | BTC 矿企转 AI 主机托管；持有可再生能源资产 |
| CIFR | Cipher Mining | 同上，得州电力布局 |
| WULF | TeraWulf | 核电托管 AI 概念 |
| APLD | Applied Digital | HPC 数据中心运营商 |

**篮子 E — 同业对标基准（4 只，仅作对照不持仓）**

| Ticker | 用途 |
|---|---|
| NVDA | AI 算力侧基准 |
| MSFT | 超大规模云客户基准 |
| ASML | 半导体设备欧洲对标 |
| EQIX | 数据中心 REIT 对标 |

### 1.3 适用对象与不适用对象

**适用**: 中长线（持有期 6-24 个月）多头研究、主题投资思路验证、相对价值挖掘。

**不适用**: 高频交易、当日 swing 信号生成、宏观资产配置。如果需要做后者，附件中的 Multi-Layer Swing Trading System 已经覆盖了那一层逻辑，不重复建设。

---

## 2. 分析框架（四维结构）

每只标的从以下四个维度评分，每个维度独立打分后加权汇总。

### 2.1 维度一：行业结构与竞争力（权重 25%）

**衡量指标**:
- 5 年毛利率均值与标准差（毛利率稳定 = 定价权强）
- 客户集中度（最大前 5/前 10 客户占收入比，从 10-K 解析）
- 多年合同积压（Backlog）金额及增速
- 研发费用占收入比及其趋势
- 专利数量增长率（USPTO API）

**输出**: "护城河强度分"（0-100），分项得分可视化。

### 2.2 维度二：财务与估值（权重 35%）

**核心比率**:
- 增长性: 收入 CAGR(3Y/5Y)、远期收入增长一致预期、有机增长 vs 并购增长拆分
- 盈利质量: 经营利润率趋势、ROIC、自由现金流/净利润转换率
- 资产负债健康: 净负债/EBITDA、利息覆盖倍数、运营资本周转
- 估值: EV/EBITDA、远期 P/E、P/FCF、PEG（与公司 5 年中位数对比、与同业中位数对比）

**关键技术**:
- 所有估值倍数同时报告**历史相对估值**（公司自身 5Y 分位数）和**横向相对估值**（同业 z-score）
- 价格端用日频，财务端用季频
- DCF 选用三阶段模型（高速增长 5 年 / 衰减 5 年 / 永续 2.5%）作为合理估值锚

### 2.3 维度三：供应链与瓶颈映射（权重 20%）

这是 AI 物理层标的与传统科技股最大差异所在。

**追踪要点**:
- 库存周转天数（DIO）变化——异常上升提示需求转弱或备货过激
- 应收账款天数（DSO）变化——异常上升提示客户付款能力下降
- 资本支出占收入比（Capex Intensity）——产能扩张节奏
- 上下游企业相对景气度（用关联企业的财报数据交叉验证）

**关联映射**: 系统维护一份"供应链关联图"。例如 KLIC（HBM 键合机）的需求由 SK Hynix、三星、美光的 HBM Capex 驱动；FN（光模块代工）的需求由 NVDA、CIEN 的发货量驱动。当上游某节点出现异常，自动提示下游可能受影响的标的。

### 2.4 维度四：催化剂与风险（权重 20%）

**催化剂模板**（每个标的至少识别 3 个未来 6 个月内的催化剂）:
- 财报日期与一致预期
- 重大产品发布日期
- 行业大会（OFC、SEMICON、Hot Chips、GTC）
- 大客户 Capex 指引变化（NVDA、MSFT、META、AMZN、GOOGL 季度 Capex）
- 监管事件（出口管制、补贴政策）

**风险模板**:
- 客户集中度风险（Top 1 客户 > 20% 收入即标红）
- 库存周期风险（DIO 同比上升超 20%）
- 估值风险（远期 P/E 高于 5Y 90% 分位）
- 地缘政治风险（中国/台湾收入暴露）
- 技术更替风险（被新架构替代的可能性）

**输出**: 每个标的一个"催化剂日历" + "红黄灯风险卡"。

---

## 3. 数据架构

### 3.1 数据源分层

**第一层（免费，必须）**:

| 数据 | 来源 | Python 库 | 备注 |
|---|---|---|---|
| 价格、成交量、基本指标 | Yahoo Finance | `yfinance` | 日频，免费但偶有断流 |
| 财报原始数据 | SEC EDGAR | `sec-edgar-downloader`, `python-edgar` | XBRL 解析，权威源 |
| 宏观与利率 | FRED | `fredapi` | 免费 API key |
| 能源/电价 | EIA | `requests` 直接调用 | 免费 API key |
| 半导体出货 | SEMI / WSTS | 手动 + 网页抓取 | 部分需订阅 |
| 行业新闻 | RSS（Bloomberg/Reuters/SemiAnalysis 等公开 RSS） | `feedparser` | |
| 财报电话会议文本 | Seeking Alpha 公开页 / Motley Fool | `requests` + `beautifulsoup4` | 注意速率限制 |

**第二层（建议付费，关键质量提升）**:

| 数据 | 推荐来源 | 大致价格 | 价值 |
|---|---|---|---|
| 干净的财务数据（Point-in-time） | Tiingo Power 计划或 Polygon.io Stocks Starter | $30-100/月 | 避免 yfinance 的断流和重述偏差 |
| 一致预期（Consensus Estimates） | Refinitiv I/B/E/S 通过 EOD Historical Data 转售 | $20-80/月 | yfinance 的预期数据稀疏且滞后 |
| 内部交易与机构持仓 | SEC Form 4/13F 直接 + WhaleWisdom | 免费/付费混合 | |
| 财报电话会议结构化文本 | Quartr.com API 或 AlphaSense 试用 | 视情况 | |

**关键原则**: 先用免费数据把整个流水线打通，再选择性引入付费数据替换最薄弱的环节。**不要等付费数据齐了才开工**。

### 3.2 数据库 Schema

使用 **DuckDB** 作为分析层（列式、无需服务、原生支持 Parquet），SQLite 作为元数据层。

核心表设计：

```sql
-- 标的元信息
CREATE TABLE securities (
    ticker TEXT PRIMARY KEY,
    company_name TEXT,
    sector TEXT,
    sub_sector TEXT,
    basket TEXT,          -- A/B/C/D/E
    cik TEXT,             -- SEC CIK
    inception_date DATE,
    notes TEXT
);

-- 日度价格
CREATE TABLE prices_daily (
    ticker TEXT,
    date DATE,
    open DOUBLE, high DOUBLE, low DOUBLE, close DOUBLE,
    adj_close DOUBLE, volume BIGINT,
    PRIMARY KEY (ticker, date)
);

-- 季度财务（Point-in-time，as_of 字段记录"当时已知"日期，避免回测时未来函数）
CREATE TABLE financials_quarterly (
    ticker TEXT,
    period_end DATE,           -- 财报期末
    filed_date DATE,           -- 报送日（关键！）
    fiscal_year INT, fiscal_q INT,
    revenue DOUBLE, cogs DOUBLE,
    gross_profit DOUBLE, operating_income DOUBLE,
    net_income DOUBLE,
    cfo DOUBLE, capex DOUBLE, fcf DOUBLE,
    total_assets DOUBLE, total_debt DOUBLE,
    inventory DOUBLE, accounts_receivable DOUBLE,
    rd_expense DOUBLE, sga_expense DOUBLE,
    shares_diluted DOUBLE,
    PRIMARY KEY (ticker, period_end)
);

-- 估值快照（每日一条，方便做相对估值历史分位）
CREATE TABLE valuation_daily (
    ticker TEXT, date DATE,
    market_cap DOUBLE, enterprise_value DOUBLE,
    pe_ttm DOUBLE, pe_fwd DOUBLE,
    ev_ebitda_ttm DOUBLE, ev_ebitda_fwd DOUBLE,
    p_fcf DOUBLE, peg DOUBLE,
    PRIMARY KEY (ticker, date)
);

-- 一致预期
CREATE TABLE estimates (
    ticker TEXT, as_of DATE,
    metric TEXT,              -- 'revenue_fy1', 'eps_fy1' 等
    value DOUBLE,
    n_analysts INT,
    PRIMARY KEY (ticker, as_of, metric)
);

-- 10-K/10-Q 文本片段（按 Item 切分）
CREATE TABLE filings_sections (
    ticker TEXT, accession_number TEXT,
    filing_type TEXT,         -- '10-K', '10-Q', '8-K'
    filed_date DATE,
    item TEXT,                -- 'Item 1A', 'Item 7', 等
    text_md TEXT,
    PRIMARY KEY (accession_number, item)
);

-- 自动识别的事件（催化剂、警报）
CREATE TABLE events (
    event_id TEXT PRIMARY KEY,
    ticker TEXT, event_date DATE,
    event_type TEXT,          -- 'earnings', 'guidance_change', 'insider_buy', 等
    severity TEXT,            -- 'info', 'positive', 'warning', 'critical'
    payload_json TEXT,
    created_at TIMESTAMP
);

-- 因子分数（每周更新）
CREATE TABLE factor_scores (
    ticker TEXT, score_date DATE,
    moat_score DOUBLE, financial_score DOUBLE,
    supply_chain_score DOUBLE, catalyst_score DOUBLE,
    composite_score DOUBLE,
    rank_within_basket INT,
    PRIMARY KEY (ticker, score_date)
);
```

**Point-in-time 原则极其重要**: 任何回测或历史比较都必须使用 `filed_date` 而非 `period_end` 作为可见时点，否则 ROIC、估值倍数等比率会引入未来函数，使所有结果失真。

### 3.3 数据更新节奏

- **日级**: 价格、成交量、估值快照
- **周级**: 因子评分、相对排名、新闻情绪汇总
- **季级（财报季触发）**: 财务数据、一致预期、10-Q 解析
- **年级**: 10-K 完整解析、风险因素提取

调度建议：本地 cron 或 GitHub Actions 跑日度任务；A100 Colab 实例按需手动触发跑 NLP 重活。

---

## 4. 模块拆分（这是 Claude Code 的工程蓝图）

```
ai_infra_alpha/
├── pyproject.toml                   # 用 uv 或 poetry 管理
├── README.md
├── config/
│   ├── universe.yaml                # 22 只标的的元信息
│   ├── data_sources.yaml            # API 端点、密钥占位符
│   ├── factors.yaml                 # 因子权重、阈值
│   └── settings.yaml                # 全局参数（路径、缓存 TTL）
├── ai_infra_alpha/
│   ├── __init__.py
│   ├── data/
│   │   ├── ingest_prices.py         # yfinance 包装，断点续传
│   │   ├── ingest_edgar.py          # SEC XBRL 解析
│   │   ├── ingest_macro.py          # FRED + EIA
│   │   ├── ingest_filings.py        # 10-K/Q 文本下载
│   │   ├── ingest_estimates.py      # 一致预期（付费数据替换点）
│   │   ├── ingest_news.py           # RSS 聚合
│   │   ├── storage.py               # DuckDB 连接池、schema 迁移
│   │   └── validate.py              # 数据质量检查（缺失、跳变、重复）
│   ├── analytics/
│   │   ├── ratios.py                # 所有比率的纯函数实现
│   │   ├── valuation.py             # DCF、相对估值
│   │   ├── peer_compare.py          # z-score、热力图、雷达图数据
│   │   ├── factors.py               # 四维度打分、合成
│   │   └── trend.py                 # 趋势检测（用于供应链/库存预警）
│   ├── nlp/
│   │   ├── filings_parser.py        # 10-K 按 Item 切分、Risk Factors 提取
│   │   ├── sentiment_finbert.py     # FinBERT 批量推理（A100 加速）
│   │   ├── llm_summary.py           # 本地 LLM 摘要（Llama 3 70B 或 Qwen 2.5 72B）
│   │   ├── transcript_qa.py         # 财报会问答抽取
│   │   └── risk_extractor.py        # 风险因素结构化
│   ├── models/
│   │   ├── threat_detector.py       # 红黄灯规则引擎
│   │   ├── catalyst_engine.py       # 催化剂日历生成
│   │   ├── revenue_lstm.py          # LSTM 收入预测（A100 训练）
│   │   └── peer_discovery.py        # 用 10-K 嵌入找隐藏同业
│   ├── reports/
│   │   ├── company_card.py          # 单股研报模板（输出 markdown + 图表）
│   │   ├── peer_dashboard.py        # 同业对标仪表
│   │   ├── basket_summary.py        # 篮子级别周报
│   │   └── plotting.py              # matplotlib/plotly 公用函数
│   └── utils/
│       ├── logging.py
│       ├── cache.py                 # diskcache 包装
│       └── colab.py                 # Colab/Drive 持久化辅助
├── notebooks/
│   ├── 00_setup_colab.ipynb         # A100 环境配置、密钥载入
│   ├── 01_data_audit.ipynb          # 数据质量初查
│   ├── 02_universe_build.ipynb      # 全量拉取首次填库
│   ├── 03_ratios_factors.ipynb      # 比率与因子复算演示
│   ├── 04_peer_compare.ipynb        # 同业对标输出
│   ├── 05_nlp_pipeline.ipynb        # NLP 端到端（A100 GPU 启用）
│   ├── 06_threat_catalyst.ipynb     # 威胁/利好规则演示
│   └── 07_full_report.ipynb         # 端到端跑一只标的出报告
├── scripts/
│   ├── daily_update.py              # cron 入口
│   ├── weekly_factors.py
│   ├── quarterly_refresh.py
│   └── run_full_pipeline.py
├── data/                            # gitignore，本地缓存
│   ├── duckdb/
│   ├── parquet/
│   └── filings/
└── tests/
    ├── test_ratios.py
    ├── test_ingest.py
    └── fixtures/
```

**Claude Code 的执行顺序**（关键！按这个顺序它就不会走偏）:
1. 先建 `pyproject.toml` + `config/` + `storage.py` + `universe.yaml`，确保骨架立起来。
2. 再按 `ingest_prices.py → ingest_edgar.py → ingest_macro.py` 顺序写 ingest 层，每写完一个跑 notebook 验证。
3. 第三步写 `ratios.py`（纯函数好测试）和 `peer_compare.py`。
4. 第四步上 NLP（这部分必须在 Colab 里跑，本地没 A100）。
5. 最后整合 `reports/` 和 `scripts/`。

---

## 5. 量化模型规范

### 5.1 多因子合成评分

四个维度各自打分（0-100），合成评分公式：

```
Composite = 0.25 * Moat + 0.35 * Financial + 0.20 * SupplyChain + 0.20 * CatalystRisk
```

**重要**: 合成分不是用来直接做交易的，它是个**排序工具**。两只标的得分相差 5 分以内视为同档；只有相差 15 分以上才认为有显著差异。

### 5.2 同业对标引擎

对每个篮子内的标的，对每个核心指标做：
1. **Z-score 标准化**：`z = (x - peer_mean) / peer_std`
2. **截尾**：`z = clip(z, -3, +3)` 防止极值扭曲热力图
3. **方向调整**：成本类、估值类指标符号取反，使所有 z 值都满足"越高越好"

输出三种可视化：
- 热力图（标的 × 指标矩阵，颜色编码 z-score）
- 雷达图（单股 vs 同业中位数）
- 历史 z-score 时序（追踪相对位置变化）

### 5.3 威胁检测规则（Threat Detector）

每条规则输出 `(ticker, threat_type, severity, evidence)`：

| 规则 | 触发条件 | Severity |
|---|---|---|
| 客户集中度过高 | 10-K 中识别出 Top 1 客户 > 20% 收入 | warning |
| 客户集中度极端 | Top 1 客户 > 30% 收入 | critical |
| 库存异常累积 | DIO 同比上升 > 25% 且 > 历史 90% 分位 | warning |
| 应收异常增长 | DSO 同比上升 > 20% 且收入增速 < DSO 增速 | warning |
| 毛利率连续承压 | 连续 3 季度毛利率同比下降 | warning |
| 估值极端 | 远期 P/E > 5Y 90% 分位 且 > 同业 75% 分位 | warning |
| 内部人净卖出 | 过去 6 个月内部人净卖出 > 流通市值 0.5% | info |
| 一致预期下修 | 过去 90 天 EPS FY1 一致预期下修 > 5% | warning |

### 5.4 利好检测规则（Catalyst Engine）

| 规则 | 触发条件 | 类型 |
|---|---|---|
| 业绩超预期 | EPS 实际 vs 一致预期 beat > 5% | positive |
| 上调指引 | 季报指引中位数 > 一致预期 | positive |
| 大客户 Capex 上调 | 关联超大规模客户上调 Capex 指引 | positive |
| 估值修复机会 | 远期 P/E < 5Y 25% 分位 且基本面无恶化 | positive |
| 内部人净买入 | 过去 6 个月内部人净买入 > 流通市值 0.3% | positive |
| 大型合同公告 | 8-K 中识别出 Backlog 增长 > 单季收入 50% | positive |
| 行业政策利好 | NLP 在新闻流中识别到关联政策利好 | info |

### 5.5 LSTM 收入预测（可选 A100 应用）

参考 E-TRENDS（文献综述 2.2）和 WD-LSTM（2.5）。

**特征工程**:
- 公司自身：过去 8 季度收入、毛利率、库存、Capex
- 行业：同篮子中位数收入增速、半导体出货指数（SEMI）、电力需求指数（EIA）
- 宏观：利率、PMI、ISM

**模型**: 双向 LSTM + 注意力，输出未来 4 季度收入分布（中位数 + 5/95 分位）。

**用途**: 与卖方一致预期对比，识别"市场低估"或"市场高估"的方向（这本身就是因子之一）。

**A100 资源消耗**: 训练全量 22 只标的约 1-2 小时，推理可批量化。

### 5.6 本地 LLM 用于财报会议分析（A100 核心应用）

**模型选择**: 优先 `Qwen2.5-72B-Instruct` 或 `Llama-3.3-70B-Instruct` 4-bit 量化版（约 40GB 显存，A100 80GB 可单卡跑）。

**任务**:
1. **管理层语调变化检测**：把同公司连续 4 个季度的电话会议 Q&A 部分喂给 LLM，让它输出"语调向更乐观/更谨慎/无变化"的分类，并给出证据片段。
2. **风险因素年度比对**：把 10-K 的 Item 1A 和上一年的 Item 1A 同时给 LLM，让它输出"新增的风险"与"删除的风险"。新增风险通常预示具体担忧。
3. **结构化抽取**：从财报会议中抽取毛利率指引、Capex 指引、客户名称提及次数等结构化字段。

**关键工程实践**: 用 vLLM 或 TGI 起本地推理服务，prompt 模板严格固定，输出强制 JSON schema（用 outlines 或 jsonformer）。

---

## 6. 报告输出层

### 6.1 单股研报卡（Company Card）

每只标的生成一份 markdown 报告，包含：
- 一句话论点（2 行内）
- 四维度评分柱状图
- 估值历史分位图
- 同业对标雷达图
- 当前威胁清单（红黄灯）
- 当前利好清单
- 未来 6 个月催化剂日历
- 关键财务表格（5 年历史 + 2 年预测）

### 6.2 篮子周报（Basket Summary）

每个篮子生成一份周报，包含：
- 篮子内排名变化
- 本周触发的威胁/利好事件
- 篮子内估值散点图
- 相关性矩阵

### 6.3 全市场扫描报告

每月一次，跨所有 22 只标的：
- Top 5 综合得分提升最快的标的
- Top 5 估值最便宜（同业 z-score 最低）的标的
- Top 5 风险信号最多的标的

---

## 7. 技术栈

```toml
# 核心数据栈
python = "^3.11"
pandas = "^2.2"
numpy = "^1.26"
duckdb = "^1.0"
pyarrow = "^15"

# 数据获取
yfinance = "^0.2"
sec-edgar-downloader = "^5"
fredapi = "^0.5"
requests = "^2.31"
beautifulsoup4 = "^4.12"
feedparser = "^6.0"

# 量化与建模
scikit-learn = "^1.4"
statsmodels = "^0.14"
scipy = "^1.12"

# NLP / LLM (Colab A100)
transformers = "^4.40"
torch = "^2.3"
vllm = "^0.5"           # 本地 LLM 服务
sentence-transformers = "^2.7"
finbert-tone = "*"
outlines = "^0.0.43"    # 强制 JSON 输出

# 可视化
matplotlib = "^3.8"
seaborn = "^0.13"
plotly = "^5.20"

# 工具
pyyaml = "^6.0"
loguru = "^0.7"
diskcache = "^5.6"
tqdm = "^4.66"
pydantic = "^2.7"

# 测试
pytest = "^8.1"
pytest-cov = "^5.0"
```

### 7.1 Colab + A100 环境配置要点

1. **持久化**: 用 Google Drive 挂载持久化 DuckDB 文件和 Parquet 缓存。所有数据路径走 `/content/drive/MyDrive/ai_infra_alpha/data/`。
2. **密钥管理**: 用 Colab Secrets（左侧钥匙图标）管理 FRED_API_KEY、EIA_API_KEY 等，不要写进 notebook。
3. **VS Code 远程**: 用 `colab-ssh` 或本地 SSH 反向隧道到 Colab，VS Code 通过 Remote-SSH 直接编辑 Colab 实例上的代码。
4. **A100 利用率**: NLP 模块用 vLLM 起服务，其他模块通过 HTTP 调用，避免反复加载模型。
5. **任务隔离**: 数据 ingest（CPU）走本地或低配 Colab，NLP/LSTM（GPU）专跑 A100 实例。

---

## 8. 实施路线图

### Phase 1（Week 1）— 数据骨架
- [ ] `pyproject.toml`、目录结构、`config/universe.yaml`
- [ ] `storage.py`（DuckDB schema 创建、迁移）
- [ ] `ingest_prices.py` + `ingest_macro.py` + 跑通 22 只标的的日频价格
- [ ] `ingest_edgar.py` + 跑通 22 只标的的近 5 年季报
- [ ] `validate.py` + 数据质量首次审计 notebook
- **里程碑**: 数据库里有完整 22 只标的、5 年季频财务、20 年日频价格

### Phase 2（Week 2）— 分析核心
- [ ] `ratios.py` 全量比率（含单元测试）
- [ ] `valuation.py` 含 DCF
- [ ] `peer_compare.py` z-score 引擎
- [ ] `factors.py` 四维评分合成
- [ ] notebook 04 完整跑通同业对标输出
- **里程碑**: 给定任意标的，可输出同业对标雷达图 + 因子评分

### Phase 3（Week 3）— NLP 与 LLM 层（Colab A100）
- [ ] `filings_parser.py` 10-K Item 切分
- [ ] `sentiment_finbert.py` 批量情绪
- [ ] `llm_summary.py` + vLLM 服务起来
- [ ] `risk_extractor.py` 风险因素年度比对
- [ ] notebook 05 端到端跑通 NLP 流程
- **里程碑**: 每只标的有结构化 risk factors、管理层语调变化标记

### Phase 4（Week 4）— 模型整合与报告
- [ ] `threat_detector.py` 8 条威胁规则
- [ ] `catalyst_engine.py` 7 条利好规则
- [ ] `revenue_lstm.py`（可选，A100 训练）
- [ ] `company_card.py`、`basket_summary.py`
- [ ] `daily_update.py`、`weekly_factors.py` 自动化脚本
- [ ] notebook 07 端到端出一份完整研报
- **里程碑**: 每只标的可一键生成完整研报

---

## 9. 验证与风险控制

### 9.1 数据验证

每次 ingest 后自动跑：
- **缺失检查**: 每只标的近 5 年季报无缺失（除非确实不存在）
- **跳变检查**: 收入、净利润季度同比变化 > 200% 自动标红人工复核
- **重复检查**: 同一 (ticker, period_end) 不能有重复
- **未来函数检查**: `filed_date >= period_end` 必须成立

### 9.2 模型验证

- **回归测试**: 选取已知历史事件（如 2022 年 NVDA Capex 见顶、2023 年生成式 AI 启动），验证系统当时是否能正确生成对应威胁/利好信号。
- **同业一致性**: 同一篮子内的标的，因子分数排序结果应与卖方一致评级排序有一定相关性（不要求完全一致，但极端背离要解释）。
- **过拟合防御**: 文献综述 4.9 强调的陷阱必须避免——所有比率计算必须是 point-in-time，回测窗口必须用走步法（walk-forward）。

### 9.3 已知风险

1. **yfinance 数据质量**: 历史财报偶有重述未跟新、停牌期数据缺失。**对策**: 关键节点用 SEC EDGAR 直接交叉验证。
2. **一致预期数据稀疏**: 免费源的预期数据更新慢、覆盖窄。**对策**: 这是付费数据的最优先替换点。
3. **小盘股流动性陷阱**: D 篮子（HPC 矿企）部分标的流动性差，估值倍数容易失真。**对策**: 给 D 篮子标的单独的展示警告 banner。
4. **行业分类错位**: 标准 GICS 分类把 VRT 归为工业、AMAT 归为信息技术，做"AI 物理层"主题需要自定义分类。**对策**: 用 `basket` 字段而非 GICS 做同业组定义。

---

## 10. 关键设计决策回顾

| 决策点 | 选择 | 替代方案 | 理由 |
|---|---|---|---|
| 分析层数据库 | DuckDB | PostgreSQL / SQLite | 无服务、列式、原生 Parquet，单机分析最优 |
| 数据混合策略 | 免费为主 + 付费补关键缺口 | 全免费 / 全付费 | 性价比最优；先跑通再升级 |
| LLM 部署 | vLLM 本地服务（A100） | OpenAI API | 数据隐私 + 可重复 + 成本可控 |
| 因子合成 | 加权线性 | XGBoost / Ridge | 可解释性优先；分析师工具不是黑盒 |
| 报告格式 | Markdown + 图表 | PDF / HTML 仪表盘 | 易于版本控制、Claude Code 友好、AI 可读 |
| 调度 | 本地 cron + 手动 Colab | Airflow | 一人项目，重型调度过度工程 |

---

## 11. 给 Claude Code 的具体交接说明

### 11.1 必读项

实施前必须先看：
1. 本计划书全文
2. `config/universe.yaml`（我会另起一个文件给你 22 只标的的元信息草稿）
3. SEC EDGAR API 文档（XBRL 解析容易踩坑）

### 11.2 必须遵守的工程纪律

1. **每个 ingest 模块必须支持断点续传**——网络问题不能让脚本从头跑。
2. **所有比率函数写成纯函数 + pytest 测试**——`def gross_margin(df: pd.DataFrame) -> pd.Series` 这种签名。
3. **NLP 模块的输出必须是结构化 JSON**——禁止把 LLM 的自由文本直接灌进数据库。
4. **任何涉及历史比较的代码必须使用 `filed_date` 而不是 `period_end`**——这是回测正确性的关键。
5. **所有外部 API 调用必须有 retry + backoff + 速率限制**——用 `tenacity`。
6. **所有数据落盘前必须经过 `validate.py`**——失败即报错，不静默继续。

### 11.3 不要做的事

- 不要把整个 pipeline 写成一个大 notebook。模块化，notebook 只做演示。
- 不要在代码里硬编码 ticker 列表或 API 密钥，全部走 config 文件 + Colab Secrets。
- 不要加你"觉得有用但没要求"的功能——比如自动下单、Telegram 推送、网页界面。这些不在本计划范围内。
- 不要选择 numpy/pandas 之外的更"现代"但生态薄的数据库工具（如 polars-only 方案）——除非你写完整套适配器；现阶段稳定优先于性能。

---

## 12. 局限性声明

本框架定位于**研究增强工具**，不是投资建议系统：

1. 输出的"威胁/利好"信号是规则触发结果，不构成买卖建议。
2. 因子评分基于历史数据和当前规则，无法预测黑天鹅事件（地缘冲突、监管突变、技术架构跳变）。
3. 在小盘股和并购活跃公司上，财务比率可能严重失真，需人工复核。
4. AI 算力 Capex 周期持续性是本框架核心假设之一，如该假设破裂（如生成式 AI 商业化大幅低于预期），整套覆盖范围的论点都需要重审。

最终的投资决策应结合分析师本人的研究判断、风险偏好和持仓约束，并征询有执照的投资顾问意见。

---

**文档结束。**
