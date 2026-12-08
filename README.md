> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# 📈 Quant-Harness: A LangGraph-Based Multi-Agent Quantitative Research System

> **🔗 Live Demo**: [Click here to try it out](https://quant-harness-kdza2k6d9nr2alqf6geo6d.streamlit.app)
> *(Note: AI deep decisions require calls to an LLM API. We recommend entering a ticker on the left, then clicking "Convene the Investment Committee" to see it in action.)*

<p align="left">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Data%20Layer-003B57?logo=sqlite&logoColor=white">
</p>

## 📖 Overview

Quant-Harness is a **full-stack AI research assistant** built for individual investors.

Traditional quant systems "only read candlesticks and ignore policy" — this project tackles that gap by pairing large language models (LLMs) with a multi-agent architecture, while keeping conventional quant risk-control logic in the loop. The result is a complete pipeline that runs from **whole-market screening** all the way to **an intelligent investment committee decision**.

**Key design trade-off**: expensive LLM calls sit at the end of the funnel. Pure code narrows 5000+ tickers down to 15 first, and only then are they handed to the model — rather than asking the model to look at the entire market.

---

## 🏗️ Architecture: A Three-Stage Funnel

To balance LLM API costs against the compute needed for whole-market data processing, the system uses a three-stage funnel:

![Quant-Harness three-stage funnel architecture](docs/images/architecture.png)

### Data Flow by Stage

| Stage | Input | Processing | Output | LLM Calls |
|---|---|---|---|---|
| ① Screening | Whole-market snapshot, **5571** tickers | Hard filters → Top 300 by turnover → Top 100 by momentum | `candidates.json`, **100** tickers | ❌ None |
| ② Macro + Earnings | 100 candidates | 100 Caixin news items + earnings calendar → merged prompt | `target_pool.json`, **15** tickers | ✅ **1 call** |
| ③ Decision | 15 targets | 3 analysts in parallel → portfolio manager synthesis | Buy/Hold/Sell + position size | ✅ 2–4 calls per ticker |

### Responsibilities by Layer

| Layer | Module | Calls the LLM? | Output |
|---|---|---|---|
| ① Screening | `src/market_screener.py` | ❌ No cost | `config/candidates.json` (100 tickers) |
| ② Macro + Earnings | `src/news_agent.py` | ✅ **1 call** | `config/target_pool.json` (15 tickers) |
| ③ Decision | `quant_agent.py` | ✅ 2–4 calls per ticker | Buy/Hold/Sell + position sizing |
| Data layer | `src/data_center.py` | ❌ | `data/quant_data.db` |
| Frontend | `app.py` | — | Streamlit UI |

### Layer-by-Layer Detail

**1. Stage One (Screening) — `src/market_screener.py`**
- Scans all 5000+ stocks in the market, dropping ST names, Beijing Stock Exchange listings, and suspended tickers.
- Sorts by turnover (Top 300), then computes 20-day momentum and keeps the top 100 as the candidate pool.
- *Pure Pandas work, zero LLM cost, very fast.*

![Whole-market screening terminal output](docs/images/1-market-screening-terminal.png)

**2. Stage Two (Macro) — `src/news_agent.py`**
- Pulls in Caixin macro news (100 summaries) plus the scheduled earnings-disclosure calendar for all A-shares.
- **A single merged LLM call** (to keep token usage in check) applies a "macro sentiment + earnings landmine" double filter to the candidates, narrowing them to 15 target stocks.

![Macro news + earnings warning terminal log](docs/images/2-macro-earnings-filter.png)

**3. Stage Three (Decision) — `quant_agent.py`**
- Uses **LangGraph** to orchestrate a multi-agent investment committee:
  - 📊 **Fundamental Analyst**: looks up valuation metrics such as PE/PB/ROE.
  - 📉 **Technical Analyst**: computes momentum and position within the trading range.
  - 🛡 **Risk Manager**: checks the market's MA20 risk-off status.
  - 🏛 **Portfolio Manager**: synthesizes the three opinions, calls backtesting tools, and issues the final Buy/Hold/Sell decision.

![Investment committee decision report](docs/images/3-investment-committee-report.png)
![Agent workflow and backtest data](docs/images/4-agent-workflow-and-backtest.png)

---

## 📊 Core Metrics (Measured, Not Estimated)

| Metric | Measured Value | Notes |
|---|---|---|
| Whole-market tickers | **5571** | Single snapshot pull |
| After hard filters | **5017** | Removed 348 exchange + 199 ST + 7 suspended |
| Top by turnover | **300** | Enter momentum calculation |
| Top by momentum | **100** | Written to candidate pool |
| Screening duration | **~24 minutes** | 300 tickers × Tencent source at 3s + deliberate rate limiting |
| Target pool size | **15** | Stage-two output |
| **LLM call count** | **1** (stage two) | For comparison: without the funnel, each candidate would need its own call |
| Stage-two prompt size | **7123 characters ≈ 3561 tokens** | 100 news summaries + 15 tickers |
| Stage-two duration | **~8 seconds** | Includes data fetching and model response |

---

## 🚀 Engineering Highlights and War Stories

This is the most valuable part of the project — every issue below was **found by actually running things**, not imagined.

*   **Anti-hallucination guardrails for the LLM**: introduces the concept of an "information vacuum." If a stock has neither news support nor a recent earnings report, **both the prompt layer and the code layer constrain the model** — the prompt forbids treating "no data" as a positive signal, while the code-level `enforce_vacuum_neutral()` validates and **overrides** the model's output, forcing a "neutral" stance. Making things up is simply not allowed.
*   **Multi-source data failover**: testing showed that the Eastmoney API is consistently rate-limited (the K-line endpoint is completely unusable). The code implements a multi-level fallback: individual stock quotes automatically fall back to the Tencent source, ETFs to the Sina source, so the system stays available.
*   **Dynamic data with incremental maintenance**: a 5-year rolling window built on SQLite. The `--update` mode performs per-ticker incremental updates, and expired data is cleaned up automatically after each run to keep the database from bloating.
*   **Global timezone constraint**: forces `Asia/Shanghai` (Beijing time), fixing the date mix-ups and earnings-calculation errors that appear when deploying to cloud servers running in timezones like UTC.

### Deeper Issues Uncovered During Fixes

**1. ROE look-ahead bias: a bug that silently contaminates every backtest**
**问题**：`ROE` 的报告期末日 ≠ 数据可用日。A 股年报报告期是 `12-31`，但实际披露要到**次年 3~4 月**。原实现直接拿报告期末日当"可用日"，导致回测在 **1 月就"知道"了 12-31 的年报 ROE** —— 而那份财报当时根本还没公布。

**为什么危险**：程序不报错、数据看起来完整，只是**结论是错的**。这类静默错误比崩溃更可怕。

**修复**：新增 `roe_available_from()`，按 **A 股法定披露截止日**换算可用日，并把 `roe_available_from` 作为独立列持久化 —— 每一行都能自证"这个 ROE 在当时是否真的可得"。

| 报告期 | 法定可用日 | 滞后 |
|---|---|---|
| 03-31（一季报）| 当年 04-30 | 30 天 |
| 06-30（中报）| 当年 08-31 | 62 天 |
| 09-30（三季报）| 当年 10-31 | 31 天 |
| **12-31（年报）** | **次年 04-30** | **120 天** ← 主要偏差来源 |

**验证证据**（真实数据，全库 11880 行）：
```
[违反前视偏差的行数] = 0

交易日 2024-01-02  ROE=24.82  报告期=2023-09-30  可用日=2023-10-31
交易日 2024-04-29  ROE=24.82  报告期=2023-09-30  可用日=2023-10-31
交易日 2024-04-30  ROE=34.19  报告期=2023-12-31  可用日=2024-04-30  ← 切换点精确
```
修复前 2024-01-02 会取到**尚未公布**的 2023 年报 ROE（34.19），与真实可得的 24.82 **相差 9.37 个百分点**。

**2. `--update` 只覆盖硬编码标的，导致数据静默冻结**

**问题**：增量更新原先只迭代**硬编码的 5 只** `UNIVERSE`，而库里可能已通过 `--symbol` / `--pool` 累积了更多标的。那些标的**永远不会被更新，也没有任何提示**。

**实测症状**：库内 11 只标的，`--update` 只刷新 5 只，其余 6 只静默冻结在旧日期（表现为"某只 ETF 的价格一直停在过去某一天"）。

**修复**：新增 `known_symbols()`，`--update` 改为覆盖**库内全部标的**，与"数据库只保留最近 N 年"的滚动窗口语义保持一致。

**3. 逐标的基准 vs 全局基准：新标的数据静默缺失**

**问题**：原增量更新用**一个全局** `SELECT MAX(trade_date)` 当所有标的的起算点。后果：**新加入的标的在库里查不到，会错误沿用别的标的的最后日期**，于是只拉 4 天数据，而不是它需要的 5 年历史。

**修复**：逐标的判断缺口
```
该标的在库里有记录 → 从"它 + 1 天"开始    （真增量）
该标的在库里不存在 → 从"今天 − 5 年"开始  （新标的补齐）
```
这同时天然覆盖"被滚动清理掉的标的需重新补全"。

**4. 个股新闻接口的排查过程（本项目最硬核的一次排错）**

`stock_news_em`（东财个股新闻）不可用，且**两层原因都不是限流**：
1. akshare 自身 bug —— 用 `.str.replace(r"\u3000", ...)` 触发 pandas 3.0/pyarrow 的 `invalid escape sequence: \u`，**HTTP 请求成功，崩在返回前 2 行的清洗步骤**
2. 绕过该 bug 直连底层 JSONP 接口后，发现更根本的原因：**把 `param` 故意写成非法字符串，服务端返回与正常请求完全相同的响应** → 说明它已**完全忽略请求体**，属于**接口契约变更，修 bug 也救不回来**

**结论**：改为"宏观新闻 + 财报预警"组合，放弃逐只个股新闻，换取稳定数据源。

**5. Windows 环境下的三个真实坑**

| 坑 | 现象 | 处置 |
|---|---|---|
| 匿名管道被禁 | `subprocess` 用 `PIPE` 捕获输出会 `WinError 5` | 改用**文件重定向**到项目内 `.tmp/` |
| 子进程编码 | 中文输出按 GBK 编码，父进程按 UTF-8 读成乱码 | 子进程强制 `PYTHONIOENCODING=utf-8` |
| matplotlib 字体缓存 | 默认缓存目录不可写 | 降级到项目内 `.mplconfig/` |

---

## 💻 技术栈

- **AI 框架**：LangGraph, LangChain, DeepSeek API (LLM)
- **数据层**：SQLite, Pandas, Akshare (金融数据接口)
- **回测与指标**：Backtrader, NumPy
- **前端交互**：Streamlit
- **工程化**：Git, Streamlit Community Cloud

---

## 🛠️ 本地运行指南

```bash
# 1. 克隆仓库
git clone https://github.com/yrd-go/quant-harness.git
cd quant-harness

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置环境变量（新建 .env 文件，不要提交到 git）
echo "DEEPSEEK_API_KEY=你的Key" > .env

# 4. 初始化数据库（首次运行）
python src/data_center.py

# 5. 启动前端
streamlit run app.py
```

### Docker 部署（可选）

不想在宿主机装 Python / akshare / backtrader，可以用容器：

```bash
# 构建（Python 3.12-slim，自动装依赖、设时区、建运行时目录）
docker build -t quant-harness .

# 启动前端 → http://localhost:8501
docker run --rm -p 8501:8501 --env-file .env \
  -v ./data:/app/data -v ./logs:/app/logs -v ./config:/app/config \
  quant-harness

# 跑一次每日流水线（跑完退出，适合配宿主机定时任务）
docker run --rm --env-file .env \
  -v ./data:/app/data -v ./logs:/app/logs -v ./config:/app/config \
  quant-harness python run_daily.py
```

**用 `docker compose` 更省事**（volume / env / 端口写一次就固定）：

```bash
docker compose up -d            # 启动前端
docker compose logs -f          # 看日志
docker compose down             # 停止
docker compose run --rm daily   # 手动跑一次流水线
docker compose run --rm report  # 出纸面跟踪报告
```

**三个容器化的关键点**（都在文件里注释了）：

| 点 | 为什么 |
|---|---|
| `TZ=Asia/Shanghai` + 装 `tzdata` | 项目强依赖北京时间；容器默认 UTC 会让"今天"判断错一天 |
| `PYTHONUTF8=1` | 项目中文输出很多，C locale 下会变乱码（和 Windows 下同一个坑）|
| **`data/` `logs/` `config/` 必须挂载** | 不挂的话容器一删，五年历史数据和纸面账户全丢 —— 最容易踩的坑 |

> ⚠️ **本配置尚未实机验证**（开发机未安装 Docker）。首次 `docker build` 若失败，最可能的原因是 akshare / backtrader 在 Linux 上编译缺系统库，需在 Dockerfile 的 `apt-get install` 里补 `gcc`（或改用预编译 wheel）。

### 数据层三种模式

```bash
python src/data_center.py                    # 全量建库（DROP 重建）
python src/data_center.py --update           # 增量更新（覆盖库内全部标的）+ 滚动清理
python src/data_center.py --symbol 600418    # 只补齐指定标的（新标的自动补 5 年）
python src/data_center.py --pool             # 按 config/target_pool.json 补齐
python src/data_center.py --rebuild-fundamentals --update   # 基本面口径变更后回填历史行
```

### 选股流水线

```bash
python src/market_screener.py --amount-top 30 --momentum-top 15   # 第一层（先小规模试跑）
python src/news_agent.py --earnings-window 25                     # 第二层（放宽财报窗口看效果）
python quant_agent.py --symbol 600418 --years 3                   # 第三层（命令行单标的）
```

> **提示**：`--update` 在周末/节假日会打印"无新数据可更新, 属于非交易日"并 **exit 0** —— 这是设计行为，不是失败。

---

## 🔄 每日自动化（纸面跟踪）

纸面跟踪的全部价值在于**连续** —— 手动跑几天必然断，一断净值曲线就有洞、盈亏比统计就失真。所以用一条命令编排整条流水线：

```bash
python run_daily.py                    # 按"候选池年龄"自动决定是否重跑海选
python run_daily.py --force-screen     # 强制重跑全市场海选
python run_daily.py --skip-screen      # 强制跳过海选
python run_daily.py --dry-run          # 每一步都不写库/不写文件
```

### 刷新节奏：为什么目标池**不**每天全市场重扫

`run_daily.py` 的 5 个步骤：

| 步骤 | 频率 | 耗时 |
|---|---|---|
| ① 全市场海选 `market_screener` | **每周一次**（候选池超 7 天时自动触发）| 约 24 分钟 |
| ② 增量更新行情 `data_center --update` | 每交易日 | 约 1.5 分钟 |
| ③ 宏观+财报过滤 `news_agent` | 每交易日 | 约 15 秒 |
| ③b **按候选池补齐行情** `data_center --pool candidates.json` | 每交易日 | 首次约 30 分钟，之后约 3 分钟 |
| ④ 纸面跟踪 `paper_trading --daily` | 每交易日 | 秒级 |

**为什么必须有 ③b**：海选每次可能选出**全新一批**股票，而数据库里没有它们的行情。不补的话，纸面跟踪会因为"无当日价格"只能操作少数几只，**等权分散就落空了**。

> 这个坑实测踩过：15 只目标池里，数据库只有 3 只有行情 —— 生成的订单只有 2 笔。

**为什么用候选池（100 只）而不是目标池（15 只）**：候选池是每周海选的结果，覆盖它就等于覆盖整周可能进入目标池的股票。而且数据是复用的 —— 今天补过，明天只拉增量。

**为什么目标池不每天重扫**：

1. **三层漏斗用的是 20 日动量，一天之内排名几乎不变** —— 每天重跑 24 分钟基本是在重复昨天的结果
2. **频繁换仓会被最低 5 元手续费反复摩擦**：10 只持仓每天微调一次 = 50 元/天 ≈ 全年 1.2 万，占 10 万本金的 **12%**
3. **真实量化策略通常是定期调仓**（周频/月频），不是每天换股

### 挂到 Windows 任务计划（真正做到"不用管"）

```powershell
# 每个交易日 15:30 自动跑（周一到周五）
schtasks /create /tn "quant-harness daily" ^
  /tr "cmd /c cd /d C:\Users\Administrator\quant-harness && .venv-quant\Scripts\python.exe run_daily.py" ^
  /sc weekly /d MON,TUE,WED,THU,FRI /st 15:30 /f

# 查看 / 删除
schtasks /query /tn "quant-harness daily"
schtasks /delete /tn "quant-harness daily" /f
```

---

## 📈 纸面跟踪（Paper Trading）

**这是唯一能回答"这套策略到底行不行"的东西。** 三层漏斗 + 多智能体只能"给出建议"，纸面跟踪负责检验建议对不对。

### 工作流（严格对齐 A 股 T+1）

```
T 日收盘后   python paper_trading.py --daily
              -> 读目标池, 生成"明天开盘"要执行的订单

T+1 日收盘后 python paper_trading.py --daily
              -> 先用【T+1 开盘价】撮合昨日挂单(含手续费 + 滑点)
              -> 再按 T+1 收盘价 mark-to-market 记净值
              -> 最后根据最新目标池生成"T+2 开盘"的订单

随时         python paper_trading.py --report       # 绩效报告
             python paper_trading.py --capital-hint # 一手门槛测算
```

### 执行口径（与 `backtest.py` 一致，便于横向对比）

| 项 | 值 |
|---|---|
| 成交价 | **T+1 开盘价**（信号基于 T 日收盘，T+1 开盘是真实可成交价）|
| 手续费 | 0.03%，**最低 5 元** |
| 滑点 | 0.1%，买入向上 / 卖出向下（永远对自己不利）|
| 整手 | 买入按 100 股取整；清仓允许零股 |
| T+1 | 当日买入不可卖 |

### 让护栏真正影响仓位

`target_weights()` 里把前两层做的**防幻觉护栏变成了实际风控**：

```
decision == "cautioned"      -> 权重 0（财报雷区，不持有）
information_vacuum is True   -> 权重 0（信息真空期，无依据不建仓）
买不起一手                    -> 权重 0，且权重【重新分配】给买得起的
```

**如果这里不拦，那 news_agent 里的护栏就只是 UI 上的一个图标**，不产生任何实际风控效果。有专门的测试守住这条。

### 方案 A：一手门槛过滤 + 权重重分配

A 股最小交易单位 100 股，所以每只股票有个"一手门槛"。等权分配时每只预算 = 本金 / 只数，**低于一手成本就买不进来**。

处理方式对比（测例：目标池 15 只，本金 10 万）：

| | 旧做法 | **方案 A** |
|---|---|---|
| 目标权重 | 15 只（含 7 只买不起）| **8 只**（只留有买得起的）|
| 每只预算 | 6,667 元 | **12,500 元** |
| 实际投入 | 约 38,000 元 | **约 83,900 元** |
| 闲置现金 | 约 **62%** | 约 **16%** |

**同样 10 万本金，方案 A 把仓位从 38% 提到 84%。** 被排除标的的权重会**重新分配**给其余标的，而不是让资金闲置在账上。

> **注意**：排除是**有偏的** —— 被丢掉的系统性全是高价股，组合会偏向低价股。这是资金量不足时的必然代价，用 `--capital-hint` 可以看清"要装下全部需要多少本金"。实际投入仍可能低于总资产，因为 100 股整手取整会留下零头。

### ⚠️ 一手门槛：本金不足时买不起高价股

A 股最小交易单位是 100 股，所以每只股票有个"一手门槛"。等权分配时每只预算 = 本金 / 只数，**低于一手成本就买不进来**。

实测（2026-10-09 目标池 15 只）：

| 本金 | 能持有 | 每只预算 | 说明 |
|---|---|---|---|
| 10 万 | **10 只** | 6,667 元 | 5 只买不起（近岸蛋白一手 16,118 元）|
| 24.2 万 | 15 只 | 16,118 元 | **理论下限** = 最贵一手 × 只数 |
| 36.3 万 | 15 只 | 24,000 元 | **实操建议**（留 50% 余量）|

**被跳过的多是高价股 → 组合会系统性偏向低价股**，这是个隐性偏差。`--daily` 会自动警告，`--capital-hint` 可以提前测算。

---

## ✅ 测试

```bash
python tests/run_tests.py          # 全部 84 个用例
python tests/run_tests.py -q       # 只看汇总
python tests/run_tests.py vacuum   # 只跑名字含 vacuum 的
```

退出码 `0` = 全部通过，`1` = 有失败（可直接用于 CI）。

**零依赖**：不依赖 pytest（部署环境网络受限，PyPI 下载常超时），自带一个 30 行的迷你 runner。

### 覆盖范围

| 测试文件 | 覆盖什么 | 用例数 |
|---|---|---|
| `test_roe_available.py` | ROE 法定披露日映射（含年报 120 天滞后）| 8 |
| `test_fetch_start.py` | 逐标的基准（新标的回补 5 年 / 老标的 +1 天）| 6 |
| `test_roll_cleanup.py` | 滚动清理幂等性与 cutoff 边界 | 8 |
| `test_vacuum_neutral.py` | **信息真空期强制改写（注入测试）** | 12 |
| `test_paper_broker.py` | 手续费/滑点/整手/现金约束/撮合/估值/一手门槛/净值去重/方案A | 50 |

### 测试的有效性经过验证（变异测试）

一次就全过的测试很可能是"假测试"（断言太松、或压根没测到）。所以用**变异测试**验证保护力 —— 故意把源码改坏，看能否被抓到：

| 注入的缺陷 | 是否被抓 | 失败用例数 |
|---|---|---|
| 关掉信息真空期护栏 | ✅ 抓到 | 6 |
| 真空期判定放宽（把"有财报"也算真空）| ✅ 抓到 | 2 |
| ROE 年报改成"报告期当天可用"（即前视偏差）| ✅ 抓到 | 2 |
| 逐标的基准退化为全局基准（新标的只拉 1 天）| ✅ 抓到 | 3 |

**4/4 全部被抓到**，还原源码后测试全部恢复通过 —— 说明这些测试在真实退化时会失败，而不是永远绿灯。

`paper_broker` 也做了同样的验证，同样是 **4/4 全部被抓到**：

| 注入的缺陷 | 是否被抓 | 失败用例数 |
|---|---|---|
| 取消最低 5 元手续费（收益会虚高）| ✅ 抓到 | 2 |
| 滑点方向反了（买入变便宜）| ✅ 抓到 | 1 |
| 买入不按整手取整 | ✅ 抓到 | 1 |
| 目标权重不再排除 `cautioned`（护栏失效）| ✅ 抓到 | 2 |

---

## ⚠️ 已知局限

**主动列出，因为知道边界比假装没有边界更重要。**

### 1. ROE 累计期口径不齐（待修）

`stock_financial_abstract` 返回的 ROE 是**报告期累计值**：Q1 是 3 个月、中报是 6 个月、三季报是 9 个月、年报是 12 个月。实测还发现**年报 ROE 时有时无**，导致：

```
报告期 2024-03-31 -> ROE = 10.57   （3 个月）
报告期 2024-06-30 -> ROE = 17.63   （6 个月）
报告期 2024-09-30 -> ROE = 26.09   （9 个月）
报告期 2025-03-31 -> ROE = 10.92   （3 个月）
```

**两个后果**：
- 跨越 4-30 时 ROE 从 24.82 **跳降到** 10.57，看似"盈利能力恶化"，其实只是换了个报告期
- 横截面比较时，不同股票的 ROE 对应不同长度的累计期，`factor_score.py` 的 `quality_rank` 是在**拿 9 个月的 ROE 和 12 个月的 ROE 排名**

**计划修法**（三选一）：改用 TTM ROE / 年化各期 / 只在**同报告期**之间排名（`roe_report_period` 字段已具备）。

### 2. 组合经理的回测口径不含交易成本

`quant_agent.py` 的 `run_backtest` 工具是**单标的买入并持有**口径，代码内已如实标注"不含手续费/滑点, 未做任何择时或止损"。

对比：`src/backtest.py` 的**独立回测引擎做对了** —— 手续费万分之三、滑点千分之一，并显式传 `slip_open=True` 修掉了 backtrader"市价单滑点不作用于开盘价"的坑。**两套口径目前没有统一**。

**计划**：让 Agent 的回测工具复用 `backtest.py` 的成本口径，或同时给出含/不含成本两个版本。

### 3. 尚无滚动样本外验证

漏斗选出 15 只之后，**目前没有机制回答"这 15 只后来涨了吗"**。系统输出的是"分析"，不是"经过验证的策略"。

**计划**：对 T-1 日跑完整漏斗 → 记录选股 → 计算 T 到 T+20 实际收益 → 滚动重复 → 与沪深300基准对比。这是唯一能回答"三层漏斗到底有没有 alpha"的实验。

### 4. `UNIVERSE` 仍是硬编码兜底

`src/data_center.py` 的 `UNIVERSE` 硬编码 5 只作为兜底。虽然已支持 `--pool` / `--symbol` / 全库增量更新，但默认全量建库仍只建这 5 只。

### 5. 测试覆盖仍不完整

已有 84 个用例（见上文「✅ 测试」），并用变异测试验证了保护力。但覆盖的仍是**最容易静默出错**的那几处，以下尚未覆盖：

- 海选失败率口径（`1 - 成功/尝试`，**不是** `1 - 保留/尝试`）
- `news_agent` 的财报日历匹配（`match_earnings` 的窗口边界）
- `enforce_vacuum_neutral` 之外的第二层解析逻辑（`parse_llm_json` 的畸形输入）
- `backtest.py` 的资金曲线与指标计算（`compute_metrics`）

**已修复**：逐标的基准、滚动清理幂等性、ROE 披露日映射、信息真空期强制改写 —— 这 4 项均已固化为回归测试。

---

## 📁 项目结构

```
quant-harness/
├── app.py                    # Streamlit 前端（选股流水线 + 自动拉取 + 投委会）
├── quant_agent.py            # LangGraph 多智能体编排 + 4 个数据工具
├── paper_trading.py          # 纸面跟踪：--init / --daily / --report / --capital-hint
├── run_daily.py              # 每日流程编排（周频刷新目标池）
├── config.py                 # 统一配置（时区 / 滚动窗口 / 限速 / 路径）
├── run_sensitivity.py        # 参数敏感性批量跑批
├── src/
│   ├── data_center.py        # 数据层：全量 / 增量 / 补齐 三模式 + 滚动清理
│   ├── market_screener.py    # 第一层：全市场海选
│   ├── news_agent.py         # 第二层：宏观新闻 + 财报预警过滤
│   ├── paper_broker.py       # 撮合 / 记账 / 绩效 / 一手门槛（纯函数，可测试）
│   ├── backtest.py           # Backtrader 回测引擎（含手续费/滑点/止损/双均线）
│   ├── factor_score.py       # 多因子打分
│   ├── plot_heatmap.py       # 参数热力图
│   └── quant_demo.py         # 日线抓取与绘图示例
├── tests/                    # 零依赖测试套件（python tests/run_tests.py）
│   ├── run_tests.py          # 入口
│   ├── _runner.py            # 迷你测试框架（不依赖 pytest）
│   ├── test_vacuum_neutral.py   # 信息真空期强制改写（注入测试）★
│   ├── test_paper_broker.py     # 撮合/手续费/滑点/整手/一手门槛/方案A
│   ├── test_fetch_start.py      # 逐标的基准
│   ├── test_roll_cleanup.py     # 滚动清理幂等性
│   └── test_roe_available.py    # ROE 法定披露日映射
├── docs/images/              # README 用图（架构图 + 4 张运行实况截图）
├── config/                   # candidates.json / target_pool.json（脚本产物）
├── logs/                     # 各脚本独立日志
├── data/quant_data.db        # SQLite（滚动的最近 5 年）
└── data/paper_*.{json,csv}   # 纸面账户 / 挂单 / 净值 / 成交（运行时数据，不入 git）
```

> **路径注意**：`app.py`、`quant_agent.py`、`config.py`、`run_sensitivity.py` 在**项目根目录**；其余脚本在 **`src/`** 下。`config/` 是**数据目录**（放 JSON 产物），不是 Python 模块。

---

## 📄 License

个人学习与研究项目。本工具仅做决策辅助，**不构成任何投资建议**。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
