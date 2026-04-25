# `priced_in_detector.py` 模块详细规范

**模块职责**: 对每只标的输出 `priced_in_score` (-100 到 +100) 和五个子指标,以及定性象限标签。这是 v2 版本的核心新增模块,直接交给 Claude Code 实施。

**所属阶段**: Phase 2 优先任务

---

## 1. 模块接口

### 1.1 主函数签名

```python
from dataclasses import dataclass
from datetime import date
from typing import Literal

@dataclass(frozen=True)
class PricedInReport:
    """单只股票在某个时点的定价错位状态报告"""
    ticker: str
    as_of: date

    # 综合分数
    priced_in_score: float   # -100 (错价) ~ +100 (透支)

    # 五个子指标(每个独立可解释)
    srg_score: float                  # -100 ~ +100
    crowding_score: float             # 0 ~ 100 (高=拥挤)
    momentum_exhaustion: float        # -100 ~ +100
    insider_divergence: float         # -100 ~ +100
    short_recovery: float             # 0 ~ 100 (高=空头回补完毕)

    # 定性
    quadrant: Literal['mispriced', 'priced_in', 'value_trap', 'avoid', 'fair_value']
    confidence: Literal['high', 'medium', 'low']

    # 解释信息(用于报告)
    evidence: dict[str, str]


def detect_priced_in(
    ticker: str,
    as_of: date,
    db: DuckDBConnection,
    *,
    financial_score: float | None = None,  # 可选,用于象限分类
) -> PricedInReport:
    """
    主入口函数。

    所有数据从 db 中查询(point-in-time),不直接调用外部 API。
    数据缺失时返回 confidence='low' 的报告而不是抛异常。
    """
    ...
```

### 1.2 批量函数

```python
def detect_priced_in_batch(
    tickers: list[str],
    as_of: date,
    db: DuckDBConnection,
    financial_scores: dict[str, float] | None = None,
) -> pd.DataFrame:
    """
    批量计算,返回 DataFrame
    columns: ticker, as_of, priced_in_score, srg_score, crowding_score,
             momentum_exhaustion, insider_divergence, short_recovery,
             quadrant, confidence
    """
    ...
```

### 1.3 历史回测函数

```python
def detect_priced_in_history(
    ticker: str,
    start: date,
    end: date,
    db: DuckDBConnection,
    freq: Literal['D', 'W', 'M'] = 'W',
) -> pd.DataFrame:
    """
    输出某只股票的 priced_in_score 历史时序,
    用于:
    1. 验证模块在已知事件上的表现
    2. 跟踪某只股票的象限迁移
    3. 在 quadrant_map 中可视化轨迹
    """
    ...
```

---

## 1.99 数据源策略(★ 2026-04-25 修订,覆盖本文件其它表述)

本模块**只使用免费数据源**:yfinance、SEC EDGAR、FRED、EIA、NYSE/NASDAQ。**不调用 Tiingo / FMP 或任何付费 API**。

由此带来的两处口径变化:

1. **SRG 的"基本面修正代理"** 由"NTM EPS 一致预期 6 个月修正"改为 **"过去 4 季度实际 EPS 同比变化"**(即 TTM_EPS(as_of) vs TTM_EPS(as_of − 365d),数据来自 SEC EDGAR XBRL,以 `filed_date` 作为可见时点)。详见 §2.1。
2. **SRG 的估值口径** 由"远期 P/E"改为 **"trailing P/E (= price / TTM EPS,point-in-time)"**。原因:历史远期 P/E 必须自构造(`price / consensus_eps_ntm`),没有一致预期源后无法构造历史序列。
3. **Sell-Side Crowding** 子指标(§2.2)中的 `consensus_rating`、`avg_target`、`n_analysts` 仅 yfinance **当前快照**可用,无历史。历史回归测试(PLTR/SMCI/NVDA)中这些字段对早于 as_of 的时点应返回 `None`,按 CLAUDE.md §3.2 走 `confidence='low'` + evidence 说明,**不要用快照值假装历史**。

凡涉及缺数,一律返回 `(score, evidence_dict)` 且在 evidence 中注明 `confidence: 'low'` 与 `note`。

---

## 2. 五个子指标的精确实现

### 2.1 子指标 1: Story-Reality Gap (SRG)

**核心思想**: 估值已经走多远 vs 公司**实际盈利**已经增长多少。估值分位跑赢盈利同比 → 透支;估值分位低于盈利同比 → 错价。

口径(2026-04-25 修订):
- 估值端:trailing P/E = `price(as_of) / TTM_EPS(as_of)`,与过去 5 年 trailing P/E 历史比较取百分位。
- 基本面端:`eps_yoy_pct = (TTM_EPS(as_of) − TTM_EPS(as_of − 365d)) / |TTM_EPS(as_of − 365d)|`。
- TTM EPS 必须 point-in-time:只汇总 `filed_date <= cutoff` 的最近 4 个季度。

```python
def compute_srg(ticker: str, as_of: date, db) -> tuple[float, dict]:
    """
    Returns
    -------
    score : float  in [-100, 100]
    evidence : dict  with explanatory fields (incl. confidence)
    """
    # ── 1. 当前 trailing P/E ──
    price_now = get_price(db, ticker, as_of)
    ttm_eps_now = get_ttm_eps(db, ticker, as_of)  # point-in-time, filed_date <= as_of

    if price_now is None or ttm_eps_now is None or ttm_eps_now <= 0:
        return 0.0, {
            'note': 'trailing P/E unavailable (negative or missing TTM EPS)',
            'confidence': 'low',
        }
    pe_ttm_today = price_now / ttm_eps_now

    # ── 2. 5 年 trailing P/E 历史(point-in-time,排除当日) ──
    # valuation_daily.pe_ttm 需在 ingest 阶段按 filed_date 滚动构造
    pe_history = query_db(db, """
        SELECT pe_ttm FROM valuation_daily
        WHERE ticker = ?
          AND date BETWEEN ? AND ?
          AND pe_ttm > 0 AND pe_ttm < 200  -- 剔除异常值
        ORDER BY date
    """, ticker, as_of - timedelta(days=365*5), as_of - timedelta(days=1))

    if len(pe_history) < 252:  # 至少需要 1 年数据
        return 0.0, {
            'note': f'insufficient PE history: {len(pe_history)} days',
            'confidence': 'low',
        }

    pe_percentile = stats.percentileofscore(pe_history, pe_ttm_today, kind='mean')

    # ── 3. 过去 4 季度实际 EPS 同比变化(替代一致预期修正) ──
    ttm_eps_yoy = get_ttm_eps(db, ticker, as_of - timedelta(days=365))
    confidence = 'high'

    if ttm_eps_yoy is None or abs(ttm_eps_yoy) < 1e-6:
        eps_yoy_pct = 0.0
        eps_growth_score = 50.0  # 中性
        confidence = 'low'
        note = 'TTM EPS YoY unavailable (missing or near-zero base)'
    else:
        eps_yoy_pct = (ttm_eps_now - ttm_eps_yoy) / abs(ttm_eps_yoy) * 100
        # 把 ±40% 同比映射到 0-100(中点 50 = 零增长)
        # 注:实际同比波动比一致预期 6M 修正更大,故区间放宽至 ±40%
        eps_growth_score = float(np.clip((eps_yoy_pct + 40) * 1.25, 0, 100))
        note = None

    # ── 4. SRG = 估值分位 - 盈利增长分位 ──
    # 估值跑得快于实际盈利 → SRG 高 → 透支
    srg_raw = pe_percentile - eps_growth_score  # -100 ~ +100
    score = float(np.clip(srg_raw, -100, 100))

    evidence = {
        'pe_ttm_today': round(pe_ttm_today, 2),
        'pe_5y_percentile': round(pe_percentile, 1),
        'ttm_eps_now': round(ttm_eps_now, 3),
        'ttm_eps_yoy': round(ttm_eps_yoy, 3) if ttm_eps_yoy is not None else None,
        'eps_yoy_pct': round(eps_yoy_pct, 1),
        'eps_growth_score': round(eps_growth_score, 1),
        'srg_raw': round(srg_raw, 1),
        'confidence': confidence,
    }
    if note:
        evidence['note'] = note

    return score, evidence
```

**与原 NTM 修正口径的差异**:
- 实际 EPS 同比反应慢 1–2 季度(财报披露滞后),信号不如一致预期修正灵敏,但不会被卖方一致性偏差污染。
- 周期股盈利同比波动大(MU、SMCI 一年可 ±100%),映射区间放宽至 ±40% 而非 ±20%。
- 盈利由负转正、或基数接近 0 时,YoY 比率失真,需要走 `confidence='low'` 分支。

**关键阈值**:
- SRG > +50: 强透支信号
- SRG > +20: 弱透支信号
- SRG < -40: 强错价信号
- SRG < -20: 弱错价信号
- SRG ∈ [-20, +20]: fair value 区间

**预期值核对** (Phase 2 跑通后核对):
- MU: 应在 -60 ~ -80 区间(估值低分位 + EPS 大幅上修)
- VRT: 应在 +5 ~ +25 区间(估值已在 5Y 高位但 EPS 也在上修)
- MRVL: 应在 +20 ~ +40 区间(估值高 + 修正放缓)

---

### 2.2 子指标 2: Sell-Side Crowding Score

**核心思想**: 当所有卖方都喊买、目标价被现价超越,意味着乐观假设已经变成共识——继续买只能赌"超预期",这是不对称损失。

> **★ 数据源限制(2026-04-25)**: 本指标依赖的 `n_analysts`、`consensus_rating`、`avg_target` 仅 yfinance 当前快照可用,**无历史**。
> - 当 `as_of` ≈ 今天 → 用快照值,正常计算。
> - 当 `as_of` 早于今天(回测、历史回归测试) → 这三个字段对历史时点应返回 `None`,函数走中性默认 + `confidence='low'`,evidence 注明 `'historical analyst data unavailable from free sources'`。
> - 不要用今天的快照值代替历史值——这是 point-in-time 违规(CLAUDE.md §3.1)。

```python
def compute_crowding(ticker: str, as_of: date, db) -> tuple[float, dict]:
    # ── 1. 卖方覆盖分析师数量 ──
    n_analysts = query_db(db, """
        SELECT n_analysts FROM estimates
        WHERE ticker = ? AND as_of <= ? AND metric = 'eps_fy1'
        ORDER BY as_of DESC LIMIT 1
    """, ticker, as_of)
    n_analysts = n_analysts or 0
    coverage_score = min(n_analysts / 30 * 100, 100)

    # ── 2. 一致评级(1=Strong Sell, 5=Strong Buy)──
    consensus_rating = get_consensus_rating(db, ticker, as_of)
    if consensus_rating is None:
        rating_score = 50  # 中性
    else:
        # 4.5+ 是危险信号(全员喊买)
        rating_score = float(np.clip((consensus_rating - 4.0) * 200, 0, 100))

    # ── 3. 现价 vs 平均目标价 ──
    price_now = get_price(db, ticker, as_of)
    avg_target = get_avg_price_target(db, ticker, as_of)

    if avg_target is None or avg_target <= 0:
        target_score = 50
    else:
        target_ratio = price_now / avg_target
        # 现价/目标价 = 0.7 → 目标价距离 30%(健康),score = 0
        # 现价/目标价 = 1.0 → 已到目标,score = 50
        # 现价/目标价 = 1.2 → 已超过 20%,score = 100(MRVL 当前情况)
        target_score = float(np.clip((target_ratio - 0.7) * 200, 0, 100))

    # ── 加权合成 ──
    score = (
        coverage_score * 0.30
        + rating_score * 0.40
        + target_score * 0.30
    )

    evidence = {
        'n_analysts': n_analysts,
        'consensus_rating': round(consensus_rating, 2) if consensus_rating else None,
        'price_now': round(price_now, 2),
        'avg_target': round(avg_target, 2) if avg_target else None,
        'target_ratio': round(target_ratio, 3) if avg_target else None,
        'coverage_score': round(coverage_score, 1),
        'rating_score': round(rating_score, 1),
        'target_score': round(target_score, 1),
    }

    return float(np.clip(score, 0, 100)), evidence
```

**关键阈值**:
- crowding > 75: 极度拥挤(MRVL 当前)
- crowding > 50: 拥挤(VRT 当前)
- crowding < 30: 不拥挤,有空间

---

### 2.3 子指标 3: Momentum Exhaustion

**核心思想**: 价格远超 200MA + 同行业相对动量 + RSI 超买,三者叠加 = 短期回调风险高。

```python
def compute_momentum_exhaustion(ticker: str, as_of: date, db) -> tuple[float, dict]:
    # ── 1. 距 200 日 MA 的偏离(以 200 日历史波动率单位标准化)──
    prices = query_db(db, """
        SELECT date, adj_close FROM prices_daily
        WHERE ticker = ?
          AND date BETWEEN ? AND ?
        ORDER BY date
    """, ticker, as_of - timedelta(days=400), as_of)

    if len(prices) < 200:
        return 0.0, {'note': 'insufficient price history'}

    prices_df = pd.DataFrame(prices)
    ma200 = prices_df['adj_close'].rolling(200).mean().iloc[-1]
    p_now = prices_df['adj_close'].iloc[-1]
    daily_returns = prices_df['adj_close'].pct_change().dropna()
    daily_vol = daily_returns.rolling(200).std().iloc[-1]

    if daily_vol == 0 or pd.isna(ma200):
        deviation_z = 0
    else:
        # 标准化:多少个标准差以外
        ma_deviation = (p_now - ma200) / ma200
        # 200 日累计波动率 ≈ daily_vol * sqrt(200)
        deviation_z = ma_deviation / (daily_vol * np.sqrt(200))

    # ── 2. 12-1 动量 z-score(过去 12 个月剔除最近 1 个月) ──
    if len(prices_df) >= 252:
        ret_12_1 = (prices_df['adj_close'].iloc[-22] /
                    prices_df['adj_close'].iloc[-252]) - 1
    else:
        ret_12_1 = 0

    # 同行业 12-1 动量分布
    peer_returns = get_peer_momentum_distribution(db, ticker, as_of)
    if len(peer_returns) >= 5 and np.std(peer_returns) > 0:
        momentum_z = (ret_12_1 - np.mean(peer_returns)) / np.std(peer_returns)
    else:
        momentum_z = 0

    # ── 3. RSI(14) ──
    rsi = compute_rsi(prices_df['adj_close'], period=14).iloc[-1]
    rsi_signal = (rsi - 50) / 50  # -1 ~ +1

    # ── 综合 ──
    # deviation_z 通常在 ±3 范围,momentum_z 通常在 ±3,rsi_signal 在 ±1
    score = (
        np.clip(deviation_z, -3, 3) * 30 / 3
        + np.clip(momentum_z, -3, 3) * 40 / 3
        + rsi_signal * 30
    )
    score = float(np.clip(score, -100, 100))

    evidence = {
        'price_now': round(p_now, 2),
        'ma200': round(ma200, 2),
        'pct_above_ma200': round((p_now / ma200 - 1) * 100, 1),
        'deviation_z': round(deviation_z, 2),
        'return_12_1': round(ret_12_1 * 100, 1),
        'momentum_z': round(momentum_z, 2),
        'rsi_14': round(rsi, 1),
    }

    return score, evidence
```

---

### 2.4 子指标 4: Insider Behavior Divergence

**核心思想**: 内部人卖出 + 股价大涨 = 内部人在逃顶(透支信号)。内部人买入 + 股价下跌 = 价值重估机会(错价信号)。

```python
def compute_insider_divergence(ticker: str, as_of: date, db) -> tuple[float, dict]:
    # ── 1. 过去 6 个月内部人净交易(从 SEC Form 4) ──
    insider_data = query_db(db, """
        SELECT
            SUM(CASE WHEN transaction_type = 'P' THEN total_value ELSE 0 END) AS bought,
            SUM(CASE WHEN transaction_type = 'S' THEN total_value ELSE 0 END) AS sold,
            SUM(CASE WHEN transaction_type = 'S' AND is_10b5_1 THEN total_value ELSE 0 END) AS sold_10b5_1
        FROM insider_transactions
        WHERE ticker = ?
          AND transaction_date BETWEEN ? AND ?
    """, ticker, as_of - timedelta(days=180), as_of)

    bought = insider_data.get('bought', 0) or 0
    sold = insider_data.get('sold', 0) or 0
    sold_10b5_1 = insider_data.get('sold_10b5_1', 0) or 0

    # 排除 10b5-1 计划的卖出(这是预先设定的,不必然反映看法)
    discretionary_sold = sold - sold_10b5_1
    insider_net = bought - discretionary_sold

    # 标准化为占流通市值 ‰
    free_float_mcap = get_free_float_market_cap(db, ticker, as_of)
    if free_float_mcap == 0:
        return 0.0, {'note': 'free float market cap unavailable'}

    insider_signal_pct_mille = insider_net / free_float_mcap * 1000  # ‰

    # ── 2. 同期股价表现(6 个月) ──
    price_return_6m = get_total_return(db, ticker, as_of, days=180)

    # ── 3. 背离逻辑 ──
    if price_return_6m is None:
        return 0.0, {'note': 'insufficient price history'}

    # 大幅上涨 + 内部人净卖 → 透支
    if price_return_6m > 0.30 and insider_signal_pct_mille < -0.5:
        score = 80
        signal = 'severe_distribution_at_top'
    elif price_return_6m > 0.15 and insider_signal_pct_mille < -0.2:
        score = 50
        signal = 'mild_distribution'
    # 大幅下跌 + 内部人买入 → 错价
    elif price_return_6m < -0.20 and insider_signal_pct_mille > 0.3:
        score = -80
        signal = 'strong_accumulation_at_bottom'
    elif price_return_6m < -0.10 and insider_signal_pct_mille > 0.1:
        score = -50
        signal = 'mild_accumulation'
    else:
        # 一般情况:线性映射
        score = float(np.clip(-insider_signal_pct_mille * 20, -50, 50))
        signal = 'neutral'

    evidence = {
        'insider_bought_usd': round(bought, 0),
        'insider_sold_total_usd': round(sold, 0),
        'insider_sold_10b5_1_usd': round(sold_10b5_1, 0),
        'insider_net_discretionary_usd': round(insider_net, 0),
        'insider_pct_mille_of_float': round(insider_signal_pct_mille, 3),
        'price_return_6m_pct': round(price_return_6m * 100, 1),
        'signal': signal,
    }

    return score, evidence
```

---

### 2.5 子指标 5: Short Recovery Score

**核心思想**: 空头持仓持续下降但股价已涨完 = 没有更多空头可以挤压 → 透支。

```python
def compute_short_recovery(ticker: str, as_of: date, db) -> tuple[float, dict]:
    # ── 1. 当前空头持仓比例 vs 12 个月平均 ──
    si_now = get_short_interest_ratio(db, ticker, as_of)
    si_12m_avg = get_short_interest_avg(db, ticker, as_of, months=12)

    if si_now is None or si_12m_avg is None or si_12m_avg == 0:
        return 50.0, {'note': 'short interest data unavailable'}

    si_decline_ratio = 1 - (si_now / si_12m_avg)  # > 0 表示当前 SI 低于均值

    # ── 2. 同期股价表现(12 个月) ──
    price_return_12m = get_total_return(db, ticker, as_of, days=365)
    if price_return_12m is None:
        price_return_12m = 0

    # ── 3. 高涨幅 + 空头大幅下降 = 透支 ──
    if price_return_12m > 0.50 and si_decline_ratio > 0.4:
        score = 90
        signal = 'short_squeeze_exhausted'
    elif price_return_12m > 0.20 and si_decline_ratio > 0.3:
        score = 60
        signal = 'most_shorts_covered'
    elif price_return_12m < -0.30 and si_decline_ratio < -0.3:
        # 空头在增加 + 股价在跌,可能是未来空头回补的潜在燃料
        score = 20
        signal = 'shorts_building'
    else:
        # 线性
        score = float(np.clip(50 + si_decline_ratio * price_return_12m * 100, 0, 100))
        signal = 'neutral'

    evidence = {
        'short_interest_now_pct': round(si_now * 100, 2),
        'short_interest_12m_avg_pct': round(si_12m_avg * 100, 2),
        'si_decline_ratio': round(si_decline_ratio, 2),
        'price_return_12m_pct': round(price_return_12m * 100, 1),
        'signal': signal,
    }

    return score, evidence
```

---

## 3. 综合 priced_in_score

```python
PRICED_IN_WEIGHTS = {
    'srg': 0.35,                       # 核心信号,权重最高
    'crowding': 0.25,
    'momentum_exhaustion': 0.20,
    'insider_divergence': 0.10,
    'short_recovery': 0.10,
}


def compute_priced_in_score(
    srg: float,
    crowding: float,
    momentum_exhaustion: float,
    insider_divergence: float,
    short_recovery: float,
) -> float:
    """
    Returns
    -------
    score : float in [-100, 100]
        +100: 严重透支
        -100: 严重错价
    """
    # SRG 已是 -100 ~ +100,直接用
    # crowding 和 short_recovery 是 0 ~ 100,需要平移到 -50 ~ +50
    score = (
        srg * PRICED_IN_WEIGHTS['srg']
        + (crowding - 50) * PRICED_IN_WEIGHTS['crowding']
        + momentum_exhaustion * PRICED_IN_WEIGHTS['momentum_exhaustion']
        + insider_divergence * PRICED_IN_WEIGHTS['insider_divergence']
        + (short_recovery - 50) * PRICED_IN_WEIGHTS['short_recovery']
    )

    return float(np.clip(score, -100, 100))
```

---

## 4. 象限分类

```python
def assign_quadrant(
    priced_in_score: float,
    financial_score: float,  # 来自 v1 的因子模型,0-100,高=好
) -> tuple[str, str]:
    """
    Returns
    -------
    quadrant : str
    rationale : str (用于报告)
    """
    if priced_in_score < -30 and financial_score >= 60:
        return 'mispriced', '错价 + 基本面好 → 核心买入候选'
    elif priced_in_score >= 30 and financial_score >= 60:
        return 'priced_in', '透支 + 基本面好 → 持有但不加仓'
    elif priced_in_score < -30 and financial_score < 60:
        return 'value_trap', '错价 + 基本面差 → 价值陷阱风险'
    elif priced_in_score >= 30 and financial_score < 60:
        return 'avoid', '透支 + 基本面差 → 明确回避'
    else:
        return 'fair_value', '中间区无明确信号'
```

---

## 5. 集成到 v1 的合成评分

修改 `factors.py` 的合成评分:

```python
# v1 的旧公式
composite_v1 = (
    0.25 * moat
    + 0.35 * financial
    + 0.20 * supply_chain
    + 0.20 * catalyst_risk
)

# v2 的新公式 - 加入 priced_in 乘数
def composite_score_v2(moat, financial, supply_chain, catalyst_risk, priced_in_score):
    base = (
        0.25 * moat
        + 0.35 * financial
        + 0.20 * supply_chain
        + 0.20 * catalyst_risk
    )
    # priced_in_score in [-100, 100]
    # 乘数: -100 → 1.5x; 0 → 1.0x; +100 → 0.5x
    multiplier = 1.0 - (priced_in_score / 200)
    return base * multiplier
```

**直接效果验证**:
- VRT(假设 base = 80,priced_in = +60): composite = 80 × 0.7 = 56
- MU(假设 base = 75,priced_in = -65): composite = 75 × 1.325 = 99.4

MU 综合排名应该高于 VRT,这正是用户要求的行为。

---

## 6. 单元测试要求

`tests/test_priced_in_detector.py` 至少包含:

1. **每个子指标的边界测试**(口径 2026-04-25):
   - SRG: trailing P/E 在 99% 分位 + TTM EPS YoY +80% → SRG 应接近 0(估值高但盈利也高速增长,故事追上现实)
   - SRG: trailing P/E 在 5% 分位 + TTM EPS YoY +80% → SRG 应接近 -95(估值低 + 盈利大涨,典型错价)
   - SRG: trailing P/E 在 90% 分位 + TTM EPS YoY −20% → SRG 应接近 +60(估值高 + 盈利下滑,透支)
   - Crowding: 30+ 分析师 + Strong Buy + 现价高于目标 20% → 接近 100(仅当快照可用时)
   - Momentum: 价格 5σ 高于 200MA + RSI > 80 → 接近 +90

2. **数据缺失的鲁棒性**:
   - 缺少 TTM EPS 或 EPS 由负转正 → SRG 返回 0 + `confidence='low'` + note,不抛异常
   - 价格历史 < 200 天 → momentum_exhaustion 返回中性值
   - 历史时点缺少分析师快照(yfinance 无历史)→ Crowding 走中性默认 + `confidence='low'`

3. **回归测试**(用历史数据):
   - PLTR 2024 Q4 顶部前应有 priced_in_score > +50
   - NVDA 2023 Q1 启动前应有 priced_in_score < -30
   - SMCI 2024 Q1 顶部前应有 priced_in_score > +50

4. **批量与单股一致性**:
   - `detect_priced_in_batch([t1, t2])` 的结果应与分别调用 `detect_priced_in(t1)` 和 `detect_priced_in(t2)` 完全一致

---

## 7. 工程纪律

1. **所有数据查询必须 point-in-time**。`as_of` 参数控制可见时点,任何使用未来数据的函数会破坏整个回测。
2. **永远不要静默吞下数据缺失**。返回 `confidence='low'` 加上 evidence 中的 `note` 字段,让分析师人工判断。
3. **每个子指标的输出 evidence 必须可读**。这是分析师工具,不是黑盒——任何输出值都必须能追溯到具体数据。
4. **不要在这个模块里调用外部 API**。所有数据从 db 查询。需要的数据如果不在 db,先在 ingest 层补数据。
5. **数值稳定性**: 所有除法前检查除数,所有 percentile 函数使用 `kind='mean'`,所有 clip 显式给出范围。

---

## 8. 与 quadrant_classifier.py 的关系

`quadrant_classifier.py` 是这个模块的下游消费者。它接收 `PricedInReport` + `FinancialScore`,产出周度报告:

- 哪些标的发生了象限迁移(MU 从 'mispriced' → 'fair_value'?)
- 哪些标的 priced_in_score 上升最快(早期透支信号)
- 哪些标的 priced_in_score 下降最快(错价机会出现)

但 `quadrant_classifier.py` 是 Phase 4 的工作,Phase 2 只需要 priced_in_detector 跑通。

---

**规范文档结束。**
