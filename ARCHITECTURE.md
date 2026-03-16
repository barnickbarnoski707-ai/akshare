# AKShare 项目架构解析与开发指南（以股票板块为例）

## 一、项目概述
[AKShare](https://github.com/akfamily/akshare) 是一个基于 Python 的开源财经数据接口库。它提供了一站式的金融产品数据接口，涵盖股票、期货、期权、基金、外汇、宏观经济等众多领域。其核心理念是“**获取基于可信任数据源发布的原始数据**”，满足金融数据科学家和量化投研爱好者的需求。

不同于传统通过本地数据库存储并提供查询的系统，AKShare 的核心机制在于**实时爬取**、**数据清洗**与**数据返回（DataFrame 格式）**。

---

## 二、整体目录架构概览
AKShare 按金融品种和数据类别对代码进行了模块化拆分。根目录下的 `akshare` 包内包含了各个核心业务目录：

```text
akshare/
├── stock/              # 股票基础数据：实时行情、历史行情、代码转换、板块信息等
├── stock_feature/      # 股票特色数据：龙虎榜、热度榜、概念题材、融资融券、股东持股等
├── stock_fundamental/  # 股票基本面数据：财务报表、盈利预测、机构调研、IPO 数据等
├── futures/            # 期货及衍生品：国内/国际期货行情、基差、持仓排名等
├── fund/               # 基金：公募、私募、ETF、基金经理、评级等
├── bond/               # 债券：国债、可转债、地方债、收益率曲线等
├── option/             # 期权：金融期权、商品期权等
├── economic/           # 宏观经济数据：中国及全球经济指标
├── nlp/                # 另类数据：自然语言处理、舆情监控、新闻等
├── utils/              # 公共工具类：HTTP 请求封装、环境参数解析、加解密等
├── __init__.py         # 核心入口文件：在此将所有的内部函数对外统一导出
└── cons.py             # 核心常量文件：存放 URL、请求头(Headers)、固定参数等
```

---

## 三、股票板块（Stock）深度解析
股票模块是 AKShare 最庞大和最核心的模块，为了避免文件过度臃肿，作者巧妙地将股票板块拆分为了三个子目录：

### 1. 基础数据目录：`akshare/stock/`
主要负责股票最基础的交易数据和元数据。常见文件及功能如：
*   **`stock_zh_a_sina.py`**：基于新浪财经的 A 股基础行情数据（包含现价 `stock_zh_a_spot`、日线、分钟线）。
*   **`stock_hist_em.py`**：基于东方财富的个股历史行情、现价以及盘前盘后行情接口。
*   **`stock_info.py` / `stock_info_em.py`**：获取 A 股全市场股票代码表、退市名单、曾用名等基础元数据。
*   **`stock_hk_sina.py` / `stock_us_sina.py`**：处理港股和美股的基础行情数据。
*   **`stock_board_industry_em.py`**：东方财富行业板块数据、板块成份股及行业资金流向。

### 2. 特色数据目录：`akshare/stock_feature/`
主要负责各种能够为量化因子和策略提供支撑的“特色另类”指标。常见文件及功能如：
*   **`stock_lhb_em.py` / `stock_lhb_sina.py`**：获取每日的**龙虎榜**数据、机构买卖席位明细。
*   **`stock_margin_sse.py` / `stock_margin_szse.py`**：获取沪深两市的**融资融券**交易明细、账户统计等。
*   **`stock_hsgt_em.py`**：**沪深港通（北向/南向资金）** 的资金流向、个股持仓统计。
*   **`stock_hot_rank_em.py`**：获取股票市场的**个股人气榜（热度排行）**。
*   **`stock_pankou_em.py`**：处理盘口异动、盘中封单、短线异动提示。
*   **`stock_cyq_em.py`**：处理筹码分布数据。

### 3. 基本面数据目录：`akshare/stock_fundamental/`
主要包含与公司经营状况、宏观财务指标强相关的非高频数据。常见文件及功能如：
*   **`stock_finance_sina.py` / `stock_finance_ths.py`**：新浪和同花顺的**主要财务指标**（EPS、ROE、净利润率等摘要）。
*   **`stock_report_em.py`**：东方财富详尽的**三大财务报表**（资产负债表、利润表、现金流量表）。
*   **`stock_profit_forecast_em.py`**：各家机构券商对于个股的**盈利预测数据**。
*   **`stock_jgdy_em.py`**：**机构调研**明细及机构关注度统计。
*   **`stock_ipo_ths.py` / `stock_new_cninfo.py`**：首发企业申报、IPO 上市数据、新股配售、打新中签率等。

---

## 四、底层核心机制解析

### 1. API 的生命周期
一个标准的 AKShare 接口（例如 `stock_zh_a_spot_em()`）的执行流程如下：
1.  **拼接 URL**：在代码内部声明爬虫目标的 URL（部分常量在 `cons.py` 中预设）。
2.  **构造 Request 参数**：封装 payload、headers。由于部分平台有反爬虫机制，通常需要指定 `User-Agent`，甚至随机化延迟。
3.  **发送网络请求并容错**：通过 `akshare/utils/request.py` 或 `requests` 包发送请求。
4.  **数据清洗**：拿到 Response (JSON格式 或 HTML 解析器如 BeautifulSoup4 解析的表格结构)。
5.  **格式化并抛出**：清洗掉冗余字段，重命名列名（如“f14”改为“股票名称”），最终转化为 `pandas.DataFrame` 格式返回。

### 2. 网络请求与容错机制 (`akshare/utils/request.py`)
在金融数据抓取中，网络超时和防反爬机制是痛点。AKShare 封装了高级的 `request_with_retry` 函数，其核心设计模式包括：

```python
def request_with_retry(
    url: str,
    params: Dict = None,
    timeout: int = 15,
    max_retries: int = 3,
    base_delay: float = 1.0,
    random_delay_range: Tuple[float, float] = (0.5, 1.5),
) -> requests.Response:
```
*   **连接池隔离**：每次请求都创建独立的 `requests.Session()`，并通过 `HTTPAdapter(pool_connections=1, pool_maxsize=1)` 强行禁用连接复用，避免连接被服务器异常 Keep-Alive 挂起。
*   **指数退避算法 (Exponential Backoff)**：若发生超时或异常，下一次重试的等待时间会呈指数倍数上升（`base_delay * (2**attempt)`）。
*   **随机抖动 (Jitter)**：在基础等待时间上叠加一个随机区间（`random.uniform(*random_delay_range)`），以防在大批量高并发抓取时产生雪崩效应。

### 3. 命名约定与统一导出 (`__init__.py`)
为了给用户提供最扁平化的调用体验，所有的内部分层最终都在根目录的 `akshare/__init__.py` 中统一暴露出来。
*   **命名规范**：模块前缀_市场分类_产品分类_数据源（例如：`stock_zh_a_spot_em` 表示 `股票_中国A股_实时行情_东方财富`，`stock_hk_daily` 表示 `股票_港股_日线行情`）。

---

## 五、开发者指南：如何为股票板块新增一个接口

如果开发者需要新增一个数据源（假设从某网站拉取 A股股息率），标准的开发流程如下：

1.  **文件归类**：评估股息率属于特色数据还是基本面数据。通常可以放在 `stock_fundamental/stock_dividend_cninfo.py` 等文件中。
2.  **网络抓包**：使用浏览器 F12 分析网络请求，找出数据的原始真实 JSON API 地址，确定必须的查询参数（如 `page`, `size`, `code`）。
3.  **实现函数逻辑**：
    ```python
    import pandas as pd
    from akshare.utils.request import request_with_retry

    def stock_dividend_yield_new() -> pd.DataFrame:
        url = "https://api.example.com/data/dividend"
        params = {"type": "A", "page": 1}
        # 使用工具类带重试请求
        r = request_with_retry(url, params=params)
        data_json = r.json()

        # 提取目标数组并转换为 DataFrame
        temp_df = pd.DataFrame(data_json['data']['list'])

        # 必须重命名列为易读的中文
        temp_df.rename(columns={
            "symbol": "股票代码",
            "name": "股票名称",
            "div_yield": "股息率",
        }, inplace=True)

        # 类型转换，清洗空值等
        temp_df['股息率'] = pd.to_numeric(temp_df['股息率'], errors="coerce")
        return temp_df
    ```
4.  **在入口暴露**：修改 `akshare/__init__.py`，在文件的导入区域增加 `from akshare.stock_fundamental.stock_dividend_cninfo import stock_dividend_yield_new`。
5.  **编写文档及测试用例**：在官方文档补齐接口说明（包含输入参数和输出数据字典的表格），并在 `tests/` 目录下编写简单的 `pytest` 脚本验证其联通性。