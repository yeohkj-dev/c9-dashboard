# 交接说明（给接手的 Claude）

> 用户以后可能只会说「去看 https://github.com/yeohkj-dev/c9-dashboard」。**先读完这份文件再动手。**
> 这个项目完全跑在 GitHub 上，不依赖任何 Claude 账号，也不依赖用户的电脑。

## 1. 这是什么

手机用的美股市场仪表板（Market Dashboard），风格参考用户提供的截图，理念来自用户上过的「C9 / 平凡师奶 图表技术分析课程」（Weinstein 四阶段、Minervini VCP、只做 Stage 2 强势股）。

- 网站：https://yeohkj-dev.github.io/c9-dashboard/
- 仓库：https://github.com/yeohkj-dev/c9-dashboard （Public，免费版 Pages 只能用于公开 repo）
- 用户本地副本：`D:\AI\Claude AI\c9 training\dashboard`（可能不存在于新电脑；需要时 `git clone`）

页面内容：

| 区块 | 内容 |
|---|---|
| Indexes | SPY / QQQ / IWM 价格、涨跌，盘前 ☀ / 盘后 ☾ 涨跌幅 |
| Market Breadth | S&P 1500 的 52 周新高 vs 新低、上涨 vs 下跌家数、Stage 1–4 分布、股价在 50 / 200 天线上的比例 |
| Theme Tracker | 31 个主题 ETF，Today / 1W / 1M / YTD 排序 |
| Stage 2 新高股 | Stage 2 且创 52 周新高的股票，按今日涨幅取前 20，点击开 TradingView |

## 2. 怎么运作

```
GitHub Actions (update.yml, 定时)
  → pip install -r requirements.txt
  → python update_data.py   # 从 Yahoo Finance 抓数据，写 site/data.json
  → upload-pages-artifact(site/) → deploy-pages
用户手机打开网站 → index.html 读取 data.json 渲染
```

- `site/data.json` **不进 git**（在 .gitignore），每次都在 Actions 里重新生成，直接部署到 Pages。
- Pages 的 Source 必须是 **GitHub Actions**（Settings → Pages）。

## 3. 文件

| 文件 | 用途 |
|---|---|
| `update_data.py` | 抓数据并计算。`THEMES` = 主题→ETF 对照；`INDEXES`；Stage 规则常量 `MA_LEN / SLOPE_DAYS / FLAT_PCT` |
| `tickers.csv` | 市场宽度股票池：S&P 500 + 400 + 600（约 1,500 只，2026-10-27 从 Wikipedia 抓取）。成分股会变，偶尔要重抓。`exchange` 栏（NYSE / NASDAQ / AMEX / CBOE，2026-11-18 从 nasdaqtrader.com 的 nasdaqlisted.txt + otherlisted.txt 补上）用于 TradingView 链接；重抓成分股时也要补这栏 |
| `requirements.txt` | `yfinance>=1.7`（旧版会被 Yahoo 拦截，报 rate limited）、pandas |
| `site/index.html` | 单页网页（纯 HTML/CSS/JS，无框架），深色，手机优先 |
| `site/manifest.json`、`site/icon-*.png` | 「添加到主屏幕」用 |
| `.github/workflows/update.yml` | 定时更新 + 部署 |
| `.github/workflows/keepalive.yml` | 每月 1 号空 commit，防止 GitHub 因 60 天无活动停用定时任务。改动这个文件并 push 也会跑一次（方便测试，用户手机上找不到 Run workflow 按钮）。它用 GITHUB_TOKEN 推送，不会再触发 update.yml |
| `README.md` | 给用户看的简短说明 |

## 4. 更新时间（update.yml，UTC，周一至五）

| cron (UTC) | 马来西亚时间 | 用途 |
|---|---|---|
| `0 12 * * 1-5` | 20:00 | 开盘前 |
| `15 14-20 * * 1-5` | 22:15 – 04:15 每小时 | 交易时段 |
| `30 21 * * 1-5` | 05:30 | 收盘后 |
| push 到 main | 立即 | 改代码后马上部署 |
| workflow_dispatch | 手动 | Actions 页面的 Run workflow |

GitHub 的定时任务常延迟 5–40 分钟，属正常。`site/index.html` 里的 `RUNS_UTC` 要和这里的 cron 保持一致（用来显示「下次自动更新」）。

## 5. 关键规则

**Stage**（`stage_of()`，2026-11-18 改为 C9 课程第二堂的 Stage 2 标准；旧规则太宽松，38% 都算 Stage 2，用户反映不准）：
- Stage 2：股价 > MA50、MA150、MA200；MA50 > MA150 > MA200；MA200 比 20 天前高；最近 20 天都在 MA200 之上
- Stage 4：股价 < MA150，且 MA150 比 20 天前跌超 1%
- 其余：MA150 > MA200（之前是升势）→ Stage 3；否则 → Stage 1（筑底 / 刚回升）

**新高/新低（Market Breadth 计数）**：当天 High ≥ 过去 252 天最高 / 当天 Low ≤ 过去 252 天最低（标准盘中定义）。

**Stage 2 新高股名单**：Stage 2 + **收盘价**高于过去 252 天所有收盘价 + 收盘离当日高位 ≤ `MAX_SHADOW_PCT`（3%）。原本用盘中高位，冲高回落的股票（例如 DIS 收盘跌 1.5%）也会入选，用户反映不准；2026-11-18 已改，并与 Finviz 逐只核对过。

**容错**：`download()` 失败会重试最多 4 次；某一区块仍失败时，从线上 `data.json` 沿用上次数据，并写入 `stale` 字段，页面会显示「××沿用上次数据」。三个区块全失败才让这次运行失败（线上保持旧版）。

## 6. 用户偏好（跟用户沟通时）

- 用中文沟通；成品输出给本地 HTML 文件。
- 改网页外观前，先本地预览给用户看，用户同意再 push（push 会直接上线）。
- 用户不是工程师：GitHub 网页上的操作要给具体点击路径。
- 用户用浏览器登录 GitHub 推送（Git Credential Manager），电脑没有 `gh` CLI。

## 7. 怎么检查是否正常

不需要登录（公开 repo）：

```bash
# 最近的运行结果
curl -s "https://api.github.com/repos/yeohkj-dev/c9-dashboard/actions/runs?per_page=10"
# 线上数据时间、是否有沿用旧数据
curl -s "https://yeohkj-dev.github.io/c9-dashboard/data.json"
# 失败的运行：看哪一步失败（完整 log 需要登录）
curl -s "https://api.github.com/repos/yeohkj-dev/c9-dashboard/actions/runs/<RUN_ID>/jobs"
```

本地测试：

```bash
pip install -r requirements.txt
python update_data.py
python -m http.server 8765 --directory site
```

## 8. 踩过的坑

- yfinance 0.2.x 会被 Yahoo 拦截 → 已改用 ≥1.7。
- 2026-10 曾有约 2/5 的运行因 Yahoo 偶发返回空数据而失败 → 加了重试 + 沿用上次数据，之后 60 次运行全部成功。
- 原本 push 不会触发部署，改了网页要等下一次定时任务才上线 → 已加 `push` 触发。
- 浏览器 / Pages 有缓存（最多约 10 分钟）；手机看到旧画面时下拉重新载入。
- 用户的 3 张参考截图（`*.jpg`）在 .gitignore，不要上传。
- TradingView 链接必须带交易所前缀：只写 `ENR` 会打开德国的 Siemens Energy（XETR:ENR），用户因此以为涨幅数据错了。现在用 `NYSE:ENR`；没有交易所的股票改链到 Finviz（只有美股）。数据本身经 StockAnalysis / Finviz 核对无误。
- GitHub 的 Node 20 弃用警告：actions 已升到 checkout@v5、setup-python@v6、upload-pages-artifact@v4。

## 9. 修改记录

- 2026-10-27：建立。指数、宽度、Stage、主题、Stage 2 新高股；GitHub Actions + Pages。
- 2026-10-28：标题改为 MARKET DASHBOARD；刷新按钮提示 + 下次更新时间；下载重试与沿用上次数据；push 触发部署。
- 2026-11-06：加 keepalive.yml；加这份交接说明。keepalive 改为「自身文件改动时也运行」，用来测试。
- 2026-11-18：Stage 规则改用 C9 Stage 2 标准（Stage 2 由 38% 降到约 20%）；Stage 2 新高股改为收盘新高 + 上影 ≤3%；TradingView 链接加交易所前缀。

## 10. 可能的后续（用户尚未要求）

- 马股（Bursa）版本。
- 扩大股票池到全美股（截图约 5,600 只）。
- Telegram 推送（用户另一个项目 jlaw-daily-report 已有做法，可参考）。

### 接力定时器（2026-12-02 加入）
GitHub 自己的定时触发（cron）2026-11-27 起常晚 5–13 小时、有时完全不触发，但「Run workflow」都是马上跑。所以 `.github/workflows/relay.yml` 一直接力：每一棒跑约 5 小时 40 分，每分钟看 `.github/relay.py` 的 `SCHEDULE`，到时间、而且那个工作流还没跑过，就用内建的 GITHUB_TOKEN 按它的 Run workflow（带 `source=timer`，工作流把它当成排程，不会像手动那样强制发送）；结束前按自己的 Run workflow 交棒。原本的 cron 保留当后备；relay.yml 的 cron（每 4 小时）只在接力断掉时重新起跑。不用外部服务、不用个人 token（用户不要 cron-job.org）。改排程时间要改 `SCHEDULE`（时区写在每一行，美股相关的用美东）。本机看会做什么：`python .github/relay.py --dry-run`。Actions 页面「接力定时器」应该一直有一个在跑；如果没有，按它的 Run workflow 重新起跑。
