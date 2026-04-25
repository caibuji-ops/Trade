# AI 物理层错价猎手——基本面分析框架计划书 v2

**版本**: v2.0(取代 v1.0)
**核心定位变化**: 从"AI 物理层主题研究"转向"AI 主题中的定价错位狩猎"
**目标交付物**: 可在 VS Code + Google Colab(A100)环境下运行的 Python 分析框架
**实施方**: Claude Code
**预计工期**: 4 周(4 阶段)

---

## 0. v2 相对 v1 的关键变更

| 维度 | v1(已废弃) | v2(本版) |
|---|---|---|
| 核心论点 | AI 物理层被工业股估值低估 | AI 主题内部存在严重定价分化,猎取错价 |
| 覆盖名单 | VRT、ETN、GEV、CLS、MRVL 为核心 | MU、DELL、HPE、AMKR、STX、WDC 为核心 |
| 主要风险 | "故事正确但已透支" | "故事尚未被市场认可" |
| 新增模块 | — | `priced_in_detector.py`(Phase 2 优先) |
| 新增维度 | — | "故事-现实差"评分(SRG) |
| 标的数量 | 22 | 18(15 主动覆盖 + 3 情绪追踪) |

**核心逻辑变更说明**: v1 版本的根本缺陷在于,把"AI 物理层"当作一个均质的板块。事实是,2025-2026 年 sell-side 已经对 VRT、ETN、GEV、CLS、MRVL 这些"标配 AI 基建"标的做了集中定价,远期 P/E 普遍 35-55x,目标价已被现价超越(MRVL 现价已高于卖方平均目标价 24%)。继续推荐这些标的等于让用户在情绪顶部加仓。v2 版本明确转向**搜寻同样在 AI 浪潮中、但被错误归类或被结构错配低估的标的**。

---

## 1. 投资论点(完全重写)

### 1.1 核心论点:AI 主题的"四象限"定价错位

把所有 AI 暴露标的放到一个二维坐标:横轴是**远期 P/E 在自身 5 年历史的分位**,纵轴是**未来 12 个月一致预期 EPS 的 6 个月修正幅度**。

- **右上(高估值 + 高一致上修)**: 系统已经全方位涨过,继续追涨需要假设事情比已经很好的预期还要好。VRT、CLS、MRVL、PLTR 在此象限。
- **左上(低估值 + 高一致上修)**: ★ **这是真正的错价区** ★ 基本面在持续向好但估值还没反映。MU、DELL、HPE 在此象限。
- **右下(高估值 + 一致下修)**: 危险区,情绪股开始出问题。需要规避。
- **左下(低估值 + 一致下修)**: 价值陷阱可能性大,需要逐个甄别。IBM、ORCL 部分时间在此。

**v2 系统的核心使命就是把标的精确定位到这四象限并跟踪迁移。**

### 1.2 为什么这些"过气大盘股"反而是最佳错价?

`MU/DELL/HPE` 这三只股票的共同特征——它们都被 GICS 分类放在"传统硬件/半导体周期股"这个旧标签下,但实际业务结构已经发生了根本性变化:

- **MU**: 计算 2026 年 HBM 收入占比已超过 35%,而其估值倍数仍按 50% NAND + 50% 周期性 DRAM 的旧业务结构定价。HBM 是寡头供应、长协定价、需求结构性增长,完全不应该用 7-12x 远期 P/E 估值。
- **DELL**: AI 服务器 backlog 达 $43B,接近其总市值的 40%。但市场仍然按"个人电脑+企业服务器周期股"的逻辑给 13.5x 远期 P/E。Super Micro 给 25x、Celestica 给 32x,DELL 的客户和技术能力都不弱于这两家。
- **HPE**: Juniper 整合后网络业务收入 +151% YoY、数据中心网络 +382% YoY,但因为整合刚一年,市场仍然把它当老 IT 公司估值。零售投资者眼中的"父辈持有的 HPE"正在变成 AI 网络平台。

这三只的共同护城河来自**分类错位**——它们活在分析师覆盖的错误 bucket 里。

### 1.3 二阶机会:STX、WDC、AMKR 已部分定价但仍合理

需要诚实告知:STX 在 2025 年已经上涨 219%,WDC 涨幅类似。它们不是"未发现的宝石"。但相对 VRT 远期 P/E 47x、MRVL 40x,STX 仍在 18x、WDC 在 28x 一线,且 2026 全年 HDD 产能已被超大规模厂商签约,2027 年也有长协覆盖。

**判定**: STX、WDC 处于"已部分定价但 risk/reward 仍优于 VRT 阵营"的位置。归类为二阶仓位,不是核心错价。AMKR(先进封装)同此逻辑——P/E 30x 与 36% EPS 增长匹配,合理但非 deep value。

---

## 2. 修订版覆盖范围(18 只标的)

### 2.1 Tier 1: 核心错价(3 只,目标仓位 30-50%)

| Ticker | 股价位置 | 远期 P/E | 论点 |
|---|---|---|---|
| **MU** | Micron Technology | ~7-12x | HBM 2026 全年签约,$100B HBM TAM 2028(提前 2 年),按 DRAM 周期股定价错误 |
| **DELL** | Dell Technologies | ~13.5x | $43B AI 服务器 backlog,被当作老 IT 估值 |
| **HPE** | HPE | ~17x | Juniper 整合后网络业务大跃进,整合溢价尚未反映 |

**仓位指引**: 三只合计 30-50% 总仓位,内部按流动性和确信度分配:MU 13-18%,DELL 10-15%,HPE 7-12%。

### 2.2 Tier 2: 二阶错价(3 只,目标仓位 15-25%)

| Ticker | 公司 | 远期 P/E | 论点 |
|---|---|---|---|
| **AMKR** | Amkor Technology | ~28-34x | 先进封装(2.5D for HBM/GPU),与 36% FY27 EPS 增长匹配 |
| **STX** | Seagate Technology | ~18x | HAMR 量产领先,2026 产能签约,nearline HDD 长协至 2027 |
| **WDC** | Western Digital | ~28x | 拆分后纯存储业务,Morningstar 公允价值 $277,2026 产能完全签约 |

**仓位指引**: 三只合计 15-25%,平均分配。

### 2.3 Tier 3: 复苏型机会(3 只,目标仓位 10-15%)

| Ticker | 公司 | 关键数据 | 论点 |
|---|---|---|---|
| **ORCL** | Oracle | 19% 折价(Morningstar) | OCI 拿下 OpenAI、Meta、xAI 大单,但仍按"老数据库公司"定价 |
| **NOW** | ServiceNow | 较 2025/7 高点 -47% | Now Assist ARR 破 $600M,目标 2026 底 $1B |
| **IBM** | IBM | Morningstar 列入 AI 防守 | 量子+混合 AI 基础设施,被低估的企业 AI 平台 |

### 2.4 Tier 4: AI 电力二阶受益(5 只,目标仓位 15-25%)

被监管利润率约束、估值天花板低,但 AI capex 落地最直接的现金流接收方。**这是真正还没透支的 AI 暴露**——utility 估值机制决定它们涨不到 VRT 那种倍数。

| Ticker | 公司 | 关键数据 | 论点 |
|---|---|---|---|
| **WEC** | WEC Energy Group | $23.7B 资本投资计划至 2028 | 美国中西部数据中心走廊,6.5-7% EPS 增长 |
| **ETR** | Entergy | $41B 资本计划 2026-2029 | 美国南部 AI 数据中心暴露,8%+ EPS 增长 |
| **DTE** | DTE Energy | $36.5B 五年计划 | 密歇根 AI 数据中心新增容量 |
| **PNW** | Pinnacle West | 亚利桑那 DC 走廊核心 | Morningstar 列为低估值,DC 容量增长直接受益 |
| **VST** | Vistra | 核电+天然气调峰组合 | 已被分析师下调过、有回撤,但 PPA 与超大规模锁定 |

**仓位指引**: 5 只合计 15-25%,平均分配,VST 上限 5%(波动性高于其他四只)。

### 2.5 Tier 5: 透支股追踪池(3 只,零仓位但纳入数据库)

这一组**不持有但每日跟踪**,作为市场情绪温度计。当这些"明星 AI 基建"开始 underperform MU/DELL/HPE 时,市场轮动信号触发,Tier 1 加仓窗口打开。

| Ticker | 用途 |
|---|---|
| **VRT** | sell-side 共识"AI 基建第一名"代表;远期 P/E 47x 的情绪温度计 |
| **MRVL** | 已经透支的"客户化 ASIC"故事;股价已超越平均目标价 24% |
| **NVDA** | AI 算力侧基准;既不是错价也不是透支,中性参考 |

### 2.6 标的总数与分配总览

```
Tier 1 (核心错价):     3 只 ×  ~14%  =  30-50%
Tier 2 (二阶错价):     3 只 ×  ~7%   =  15-25%
Tier 3 (复苏机会):     3 只 ×  ~4%   =  10-15%
Tier 4 (电力二阶):     5 只 ×  ~4%   =  15-25%
Tier 5 (情绪追踪):     3 只 ×  0%    =  0%(仅跟踪)
─────────────────────────────────
合计:                  18 只
```

具体仓位是研究池设计目标,不是执行指令。实际仓位由 Phase 4 的合成评分系统按当时数据动态决定。

---

## 3. 新增核心模块:`valuation_runup_detector.py`

这是 v2 相比 v1 的**最重要技术增强**。v1 的因子模型可以告诉你"哪只更好",但不能告诉你"是否已经被定价"。这个模块专门解决后者。

### 3.1 模块输出

对每只标的,每日输出一个 `priced_in_score`,范围 -100(严重低估)到 +100(严重透支)。同时输出五个子指标:

```python
@dataclass
class PricedInReport:
    ticker: str
    as_of: date

    # 综合分数
    priced_in_score: float           # -100 to +100

    # 五个子指标
    srg_score: float                  # Story-Reality Gap (0-100,越高越透支)
    crowding_score: float             # 卖方共识拥挤度 (0-100)
    momentum_exhaustion: float        # 动量衰竭 (-100 to +100)
    insider_divergence: float         # 内部人行为背离 (-100 to +100)
    short_recovery: float             # 空头回补完成度 (0-100,越高越透支)

    # 定性标签
    quadrant: str                     # 'mispriced' / 'priced_in' / 'value_trap' / 'fair_value'
    confidence: str                   # 'high' / 'medium' / 'low'
```

### 3.2 五个子指标的具体计算

#### 3.2.1 故事-现实差(Story-Reality Gap, SRG)

**核心公式**:

```python
def compute_srg(ticker: str, as_of: date) -> float:
    """
    SRG > 50: 估值跑得比基本面修正快(透支)
    SRG < -50: 基本面在向好但估值未反应(错价)
    """
    # 1. 当前远期 P/E 在自身 5 年的分位数(0-100)
    fwd_pe_today = get_forward_pe(ticker, as_of)
    fwd_pe_5y = get_forward_pe_history(ticker, years=5)
    pe_percentile = scipy.stats.percentileofscore(fwd_pe_5y, fwd_pe_today)

    # 2. NTM EPS 一致预期 6 个月内的修正幅度(标准化)
    eps_now = get_consensus_eps_ntm(ticker, as_of)
    eps_6m_ago = get_consensus_eps_ntm(ticker, as_of - timedelta(days=180))
    eps_revision_pct = (eps_now - eps_6m_ago) / abs(eps_6m_ago) * 100
    # 把 EPS 修正幅度映射到 0-100(±20% 视为极端)
    eps_revision_score = clip((eps_revision_pct + 20) * 2.5, 0, 100)

    # 3. SRG = 估值分位 - 基本面修正分位
    # 估值跑赢基本面修正 → SRG 高 → 透支
    return pe_percentile - eps_revision_score
```

**判读参考**:
- VRT: 远期 P/E 几乎在 5Y 99% 分位,EPS 一致预期已经被反复上修(也很高),SRG 可能在 +10 到 +30 区间——已经定价但不是极端
- MU: 远期 P/E 在 5Y 20% 分位以下,EPS 一致预期 6 个月内被大幅上修(>50%),SRG 应在 -60 到 -80——典型严重错价
- 关键阈值: SRG > +50 视为透支,SRG < -40 视为错价

#### 3.2.2 卖方共识拥挤度

```python
def compute_crowding(ticker: str, as_of: date) -> float:
    """
    返回 0-100,越高越拥挤
    """
    # 1. 卖方覆盖分析师数量(标准化:>30 视为拥挤)
    n_analysts = get_analyst_count(ticker, as_of)
    coverage_score = min(n_analysts / 30 * 100, 100)

    # 2. 一致评级 (1=Strong Sell, 5=Strong Buy)
    consensus_rating = get_consensus_rating(ticker, as_of)
    # 4.5+ 一致评级是危险信号(没人在反对方)
    rating_score = max((consensus_rating - 4.0) * 200, 0)

    # 3. 现价 / 平均目标价 比例
    price_now = get_price(ticker, as_of)
    avg_target = get_avg_price_target(ticker, as_of)
    target_ratio = price_now / avg_target
    # 现价已超越目标价 = 拥挤
    target_score = max((target_ratio - 0.95) * 1000, 0)

    return min((coverage_score * 0.3 + rating_score * 0.4 + target_score * 0.3), 100)
```

**判读参考**:
- MRVL 当前: 28+ 分析师覆盖、Strong Buy、现价超越平均目标 24% → crowding 接近 90+,极度拥挤
- MU 当前: 类似数量分析师覆盖、Strong Buy,但目标价仍高于现价 → crowding 70 左右,密集但有空间
- ORCL 当前: 较少专门 AI 主题覆盖、目标价仍有空间 → crowding 40-50

#### 3.2.3 动量衰竭

```python
def compute_momentum_exhaustion(ticker: str, as_of: date) -> float:
    """
    返回 -100 到 +100
    +100: 动量极度过热,衰竭概率高
    -100: 严重超卖,反弹概率高
    """
    # 1. 距离 200 日 MA 的偏离度(以 200 日历史波动率单位标准化)
    price = get_price_series(ticker, as_of, lookback_days=400)
    ma200 = price.rolling(200).mean().iloc[-1]
    ma_deviation = (price.iloc[-1] - ma200) / ma200
    daily_vol = price.pct_change().rolling(200).std().iloc[-1]
    deviation_z = ma_deviation / (daily_vol * np.sqrt(200))

    # 2. 12-1 动量(过去 12 个月剔除最近 1 个月)Z-score
    returns_12_1 = price.iloc[-22] / price.iloc[-252] - 1
    # 与同行业 12-1 动量分布对比
    peer_returns = get_peer_momentum_distribution(ticker, as_of)
    momentum_z = (returns_12_1 - np.mean(peer_returns)) / np.std(peer_returns)

    # 3. RSI(14) - 50 偏移
    rsi = compute_rsi(price, 14).iloc[-1]
    rsi_signal = (rsi - 50) / 50  # -1 to +1

    # 综合,clip 到 -100 to +100
    score = (deviation_z * 30 + momentum_z * 40 + rsi_signal * 30)
    return clip(score, -100, 100)
```

#### 3.2.4 内部人行为背离

```python
def compute_insider_divergence(ticker: str, as_of: date) -> float:
    """
    内部人卖出 + 股价上涨 = 透支信号(+)
    内部人买入 + 股价下跌 = 错价信号(-)
    """
    # 1. 过去 6 个月内部人净交易(从 SEC Form 4 解析)
    insider_net_value = get_insider_net_trading(ticker,
                                                 start=as_of - timedelta(days=180),
                                                 end=as_of)
    # 标准化为占流通市值 ‰
    free_float_mcap = get_free_float_market_cap(ticker, as_of)
    insider_signal = insider_net_value / free_float_mcap * 1000  # ‰

    # 2. 同期股价表现
    price_return_6m = get_total_return(ticker, as_of, days=180)

    # 背离: 大幅上涨 + 内部人净卖 → 透支
    if price_return_6m > 0.30 and insider_signal < -0.5:
        return 80
    elif price_return_6m > 0.15 and insider_signal < -0.2:
        return 50
    elif price_return_6m < -0.20 and insider_signal > 0.3:
        return -80
    elif price_return_6m < -0.10 and insider_signal > 0.1:
        return -50
    else:
        return -insider_signal * 20  # 一般情况
```

#### 3.2.5 空头回补完成度

```python
def compute_short_recovery(ticker: str, as_of: date) -> float:
    """
    空头持续下降但股价已涨完 = 没有更多空头可以挤压 = 透支
    """
    # 1. 当前空头持仓占流通比 vs 12 个月平均
    si_now = get_short_interest_ratio(ticker, as_of)
    si_12m_avg = get_short_interest_avg(ticker, as_of, months=12)
    si_decline_ratio = 1 - (si_now / si_12m_avg)  # 0 to 1+

    # 2. 同期股价表现
    price_return_12m = get_total_return(ticker, as_of, days=365)

    # 高涨幅 + 空头大幅下降 = 透支
    if price_return_12m > 0.50 and si_decline_ratio > 0.4:
        return 90
    elif price_return_12m > 0.20 and si_decline_ratio > 0.3:
        return 60
    else:
        return si_decline_ratio * price_return_12m * 100
```

### 3.3 综合 priced_in_score

```python
def compute_priced_in_score(report_components: dict) -> float:
    """
    输出 -100 到 +100
    +100: 严重透支(避免追高)
    -100: 严重错价(关注买入机会)
    """
    weights = {
        'srg': 0.35,
        'crowding': 0.25,
        'momentum_exhaustion': 0.20,
        'insider_divergence': 0.10,
        'short_recovery': 0.10,
    }

    # SRG 已经是 -100 to +100 友好的双向信号,直接用
    # crowding 和 short_recovery 是 0-100 的单向(高=透支),平移 50 后用
    score = (
        report_components['srg_score'] * weights['srg']
        + (report_components['crowding_score'] - 50) * weights['crowding']
        + report_components['momentum_exhaustion'] * weights['momentum_exhaustion']
        + report_components['insider_divergence'] * weights['insider_divergence']
        + (report_components['short_recovery'] - 50) * weights['short_recovery']
    )

    return clip(score, -100, 100)
```

### 3.4 四象限定位逻辑

```python
def assign_quadrant(priced_in_score: float, financial_score: float) -> str:
    """
    financial_score 来自 v1 既有的财务因子模型(0-100,高=好)
    priced_in_score 来自本模块(-100 到 +100,高=透支)
    """
    if priced_in_score < -30 and financial_score >= 60:
        return 'mispriced'        # 错价 + 基本面好 → ★ 核心买入候选
    elif priced_in_score >= 30 and financial_score >= 60:
        return 'priced_in'        # 透支 + 基本面好 → 持有但不加仓
    elif priced_in_score < -30 and financial_score < 60:
        return 'value_trap'       # 错价 + 基本面差 → 警惕陷阱
    elif priced_in_score >= 30 and financial_score < 60:
        return 'avoid'            # 透支 + 基本面差 → 明确回避
    else:
        return 'fair_value'       # 中间区,无明确信号
```

### 3.5 集成到合成评分

修改 v1 的合成评分公式,**把 priced_in_score 作为乘数惩罚项**:

```python
def composite_score_v2(financial: float, moat: float, supply_chain: float,
                       catalyst: float, priced_in: float) -> float:
    """
    v1 的合成评分 × priced_in 调整因子
    """
    base = (
        financial * 0.35
        + moat * 0.25
        + supply_chain * 0.20
        + catalyst * 0.20
    )

    # priced_in 调整因子: -100 → 1.5x 加成,+100 → 0.5x 折扣
    priced_in_multiplier = 1.0 - (priced_in / 200)

    return base * priced_in_multiplier
```

**直接效果**: 即使 VRT 在 financial、moat、supply chain 维度都拿满分,只要它的 priced_in_score 是 +60+(透支),它的合成排名就会被显著压低,系统不会推荐"在情绪顶部追高"。这正是用户在对话中明确提出的需求。

---

## 4. 数据架构(沿用 v1 + 补充)

### 4.1 v1 数据架构完全保留

DuckDB 分析层、Point-in-time 原则、断点续传、validate.py 数据质量检查——这些都是经得起推敲的设计,v2 直接继承。详见 v1 第 3 节。

### 4.2 v2 新增数据需求

为了支持 priced_in_detector,新增以下数据源:

| 数据 | 来源 | 频率 | 备注 |
|---|---|---|---|
| 远期 P/E 历史 | yfinance + 自计算(price/eps_ntm_consensus) | 日 | 5 年历史 |
| 一致预期 EPS NTM | **付费数据** Tiingo Power 或 EOD Historical | 周 | 这是 v2 的关键数据升级点 |
| 卖方分析师数量、评级、目标价 | yfinance(`Ticker.recommendations`)+ Refinitiv 备选 | 周 | yfinance 数据较稀疏,优先付费替换 |
| 内部人交易 | SEC EDGAR Form 4(直接 XBRL 解析) | 实时 | 免费但需要解析逻辑 |
| 空头持仓 | NYSE/NASDAQ 短期持仓报告(月度) | 月 | 免费 |

**关键决策**: 一致预期数据从"建议升级"变为"必须升级"。priced_in_detector 没有可靠的一致预期数据就无法工作。Tiingo Power($30/月)是建议起点。

---

## 5. 模块拆分(在 v1 基础上修订)

```
ai_infra_alpha/
├── ai_infra_alpha/
│   ├── analytics/
│   │   ├── ratios.py
│   │   ├── valuation.py
│   │   ├── peer_compare.py
│   │   ├── factors.py
│   │   ├── trend.py
│   │   └── priced_in_detector.py        # ★ v2 新增
│   ├── data/
│   │   ├── ingest_estimates.py          # ★ v2 提升优先级
│   │   ├── ingest_insider.py            # ★ v2 新增(Form 4)
│   │   ├── ingest_short_interest.py     # ★ v2 新增
│   │   └── ...(其余沿用 v1)
│   ├── models/
│   │   ├── threat_detector.py
│   │   ├── catalyst_engine.py
│   │   ├── revenue_lstm.py
│   │   ├── peer_discovery.py
│   │   └── quadrant_classifier.py       # ★ v2 新增(基于 priced_in 输出)
│   └── reports/
│       ├── company_card.py
│       ├── peer_dashboard.py
│       ├── basket_summary.py
│       └── quadrant_map.py              # ★ v2 新增(可视化四象限)
└── ...其余沿用 v1
```

---

## 6. 实施路线图(调整后)

### Phase 1(Week 1)— 数据骨架

与 v1 一致,但 universe 改为 v2 的 18 只名单。

- [ ] `pyproject.toml`、目录结构、`config/universe_v2.yaml`
- [ ] `storage.py`(DuckDB schema)
- [ ] `ingest_prices.py`、`ingest_macro.py`、`ingest_edgar.py`
- [ ] **新增**:`ingest_insider.py`(Form 4 解析)、`ingest_short_interest.py`
- [ ] `validate.py`
- **里程碑**: 18 只标的的 5 年价格、季频财务、内部人交易、空头持仓全部在库

### Phase 2(Week 2)— 错价检测引擎(★ 关键阶段)

**这是 v2 最重要的工作量**,Claude Code 应优先把 priced_in_detector 跑通,因为它会重新定义后续所有报告的输出。

- [ ] `ingest_estimates.py`(Tiingo 或 yfinance,优先付费)
- [ ] `ratios.py`、`valuation.py`(沿用 v1)
- [ ] **★** `priced_in_detector.py` 全部 5 个子指标实现 + 单元测试
- [ ] `quadrant_classifier.py`
- [ ] `peer_compare.py`(沿用 v1)
- [ ] `factors.py` 升级为 v2 的合成评分公式(含 priced_in 乘数)
- [ ] notebook: 跑通 18 只标的的四象限分类
- **里程碑**: 给定任意标的,可输出 priced_in_score 和象限定位,且能可视化全 universe 的四象限地图

### Phase 3(Week 3)— NLP 与 LLM 层

与 v1 一致(filings_parser、sentiment_finbert、llm_summary、risk_extractor)。在 Colab A100 跑。

### Phase 4(Week 4)— 整合与报告

- [ ] `threat_detector.py`、`catalyst_engine.py`(沿用 v1)
- [ ] `revenue_lstm.py`(可选)
- [ ] `company_card.py`、`basket_summary.py`、**新增** `quadrant_map.py`
- [ ] 端到端 notebook
- **里程碑**: 每只标的可一键生成完整研报,含 priced_in 维度和象限定位

---

## 7. 报告输出层(v2 增强)

### 7.1 Company Card 单股研报新增章节

每份单股研报顶部加一个"定价错位状态"框:

```
┌─────────────────────────────────────────────────────────┐
│ 定价错位状态: MISPRICED ★                                │
│ priced_in_score: -68 (严重错价)                          │
│ ─────────────────────────────────────────────────────── │
│ SRG (故事-现实差):       -75  ▼ (估值在历史 20% 分位但    │
│                                  EPS 一致预期 6M +52%)   │
│ Crowding (卖方拥挤度):    62  ◆ (拥挤但目标价仍有空间)    │
│ Momentum Exhaustion:    -15  ◆ (中性)                    │
│ Insider Divergence:      30  ▲ (温和净买入)              │
│ Short Recovery:          45  ◆ (中性)                    │
│ ─────────────────────────────────────────────────────── │
│ 象限: 错价区 (低估值 + 一致上修 + 基本面优秀)             │
└─────────────────────────────────────────────────────────┘
```

### 7.2 全 universe 四象限地图(新增)

每周生成一张全 18 只标的的四象限散点图:

- X 轴: priced_in_score (-100 到 +100)
- Y 轴: financial_score (0 到 100)
- 点大小: 流动性(日均成交额)
- 点颜色: Tier 分类
- 标注: 每只股票的 ticker

理想状态下,Tier 1 的 MU/DELL/HPE 应该聚集在左上角(错价区),Tier 5 的 VRT/MRVL 应该聚集在右上角(透支区)。如果某只股票发生象限迁移(例如 MU 从错价区迁移到 fair value),系统自动产生 alert。

### 7.3 周度轮动信号

每周计算"Tier 5 vs Tier 1 的相对动量":

```
Rotation Signal = mean(Tier1 weekly return) - mean(Tier5 weekly return)
```

当这个数值开始持续为正(连续 4 周以上),意味着市场从"故事股模式"切换到"价值修复模式",Tier 1 加仓窗口打开。这是一个独立于绝对估值的市场情绪信号。

---

## 8. 技术栈与 A100 利用

完全沿用 v1 第 7 节。Phase 2 的 priced_in_detector 是 CPU 密集型(纯 pandas/numpy),不需要 GPU。Phase 3 的 NLP 仍是 A100 主要使用场景。

---

## 9. 验证与风险控制(v2 增强)

### 9.1 priced_in_detector 的回测验证

这个新模块必须经过历史回测验证:

- 选取 2022-2024 已知的几个明显事件:
  - 2022 Q3 NVDA Capex 见顶 → 系统应在事件前给 NVDA 高 priced_in_score
  - 2023 Q1 生成式 AI 启动 → 系统应在事件前给 NVDA、MSFT 低 priced_in_score
  - 2024 Q4 PLTR、SMCI 顶部 → 系统应在事件前给高 priced_in_score
- 系统输出与事后股价表现的相关性应显著 > 0(>0.3 即可视为有信号)

### 9.2 已知缺陷

1. **一致预期数据稀疏**: 中小盘股(AMKR、PNW)的卖方覆盖较少,SRG 计算的稳定性会下降。**对策**: 给小盘标的加上"低置信度"标签。
2. **Form 4 数据噪音**: 内部人卖出可能是计划好的 10b5-1 计划,不必然是看空信号。**对策**: 在 Form 4 解析时尝试识别 10b5-1 标志位。
3. **行业横向 momentum 比较的 peer 选择**: AMKR 的 peer 应该是 AMAT/LRCX 还是 IFNNY/STM?**对策**: 用本系统的 peer_groups 定义,与传统 GICS 分类有所不同。

### 9.3 v1 的所有验证要求继续适用

walk-forward、Point-in-time、anti-overfitting、文献综述 4.9 的方法学陷阱清单——v1 第 9 节的所有内容继续有效。

---

## 10. 给 Claude Code 的 v2 交接要点

### 10.1 优先级强调

- **Phase 2 的 priced_in_detector 是 v2 的灵魂**。如果时间紧张,可以延后 NLP 模块(Phase 3)和 LSTM 模块(Phase 4 可选项),但必须把 priced_in_detector 完整跑通。
- 一致预期数据(`ingest_estimates.py`)优先级提升到 Phase 1 末尾。这是 priced_in_detector 的强依赖。
- 内部人交易(`ingest_insider.py`)和空头持仓(`ingest_short_interest.py`)是 v2 新增,在 Phase 1 内完成。

### 10.2 v2 必读项

实施前必读:
1. 本计划书 v2 全文
2. v1 计划书(架构和工程纪律部分仍有效,但 universe 已被 v2 取代)
3. `config/universe_v2.yaml`(18 只标的)

### 10.3 不要做的事

继续遵守 v1 的"不要做"清单(无自动下单、无网页 dashboard、无硬编码密钥)。

**v2 额外强调**:
- **不要把 priced_in_detector 写成黑盒**。每个子指标的输出必须可独立查看、可单独测试、可解释。这是分析师工具,不是交易信号生成器。
- **不要因为某只股票被分到 "avoid" 象限就停止覆盖**。Tier 5 的 VRT、MRVL 即使象限是 "priced_in",也要每周更新数据,因为它们是市场情绪温度计,失去这个信号源则整个轮动检测失效。

---

## 11. 局限性声明

v2 比 v1 在错价检测维度更完整,但仍是研究增强工具,不是投资建议系统。具体限制:

1. priced_in_score 是基于历史模式的统计推断。它能识别"目前看起来像透支"或"看起来像错价"的状态,但无法预测市场什么时候认识到错价或透支。一个标的可以在错价区停留数月甚至数年。
2. 公共数据源对一致预期、内部人交易等信息的覆盖深度有限,系统输出的置信度因标的而异,小盘股的输出应被视为参考而非定论。
3. AI capex 持续性是整个 universe 的核心假设。如果该假设破裂(如生成式 AI 商业化大幅低于预期),即使 priced_in_score 显示 MU 错价,基本面 score 也会同步下行,系统会重新定位象限。这是设计上的鲁棒性,但不能完全消除主题层风险。
4. 任何投资决策需结合个人风险承受度和时间维度。建议正式部署资本前,以模拟仓位运行 6 个月以上,验证系统输出与实际市场行为的对齐度。

最终的投资决策应结合分析师本人的研究判断、风险偏好和持仓约束,并征询有执照的投资顾问意见。本框架不能替代以上任何一项。

---

**v2 文档结束。**
