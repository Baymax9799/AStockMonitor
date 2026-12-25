# A 股自选股实时监测台

盘中盯自选股用：一张总表，每行给出**分时位置、量比、主散比、主力净额、较昨日变化、承接与共识、题材高度、动态撑压线**，点开看分时图和判断依据。填代码或名称就能加进监测表。

## ⬇️ 下载安装包

| 下载方式 | 链接 |
|---|---|
| **短链**（推荐，国内可用） | **https://astock-license.pages.dev/dl** |
| GitHub 原始地址 | [AStockMonitor.zip](https://github.com/Baymax9799/AStockMonitor/releases/latest/download/AStockMonitor.zip) |

> 短链 `astock-license.pages.dev/dl` **永久固定**，始终指向最新版本，宣传时可直接贴出，无需随版本更改。
> 它会自动跳到国内可用的加速下载（GitHub 直连在部分网络会断流）；想走 GitHub 原地址就在后面加 `?src=github`。
> 下载后解压即用，程序更新不会覆盖你的自选股与设置。
> 历史版本可在 [Releases](https://github.com/Baymax9799/AStockMonitor/releases) 查看。

### 程序内更新失败？手动覆盖即可

个别网络环境下，程序点「检查更新」可能提示 **下载失败**（比如
`ChunkedEncodingError`、`所有下载地址都失败`）。这时手动覆盖一次就行：

1. 用上面的**短链**下载 `AStockMonitor.zip`（别用 GitHub 原始地址，国内容易断流）。
2. **完全退出**监测台（右下角托盘图标也要退出）。
3. 把 zip **解压到你当前的安装目录**，覆盖同名文件：
   一般是 `%LOCALAPPDATA%\AStockMonitor`（在资源管理器地址栏粘贴即可打开）。
4. 弹出「是否替换」时选 **全部替换**，然后重新打开程序。

**你的自选股、持股标记、设置、授权状态都会保留**，不需要重新添加或激活：
发布包里只有程序和依赖，**不含 `data` 目录**；而你的数据都存在安装目录的 `data\` 里，
解压覆盖只会更新程序文件，不会动这个目录。

> 小提示：不确定安装在哪？右键桌面「A股监测台」快捷方式 →「打开文件所在的位置」，
> 那个文件夹就是安装目录。

![桌面窗口](docs/screenshot-desktop.png)

## 环境要求

- Windows 10/11（64 位），需要系统自带的 **WebView2 Runtime**（Win11 默认自带；Win10 没有的话装一次 Edge 即可）。
- Python 3.10 及以上（本项目在 3.12 上开发与打包）。
- 首次安装依赖：
  ```powershell
  python -m pip install -r requirements.txt
  ```

## 跑起来

### 方式一：桌面程序（推荐，双击启动）
运行 `tools\install_app.ps1` 后桌面会出现快捷方式 **「A股监测台」**，双击即开原生窗口（Edge WebView2 内核，没有浏览器地址栏）。程序本体装在
`%LOCALAPPDATA%\AStockMonitor\AStockMonitor.exe`，图标是自绘的蜡烛图。

```powershell
# 重新打包 + 安装（会保留 data 里的自选股）
powershell -ExecutionPolicy Bypass -File tools\install_app.ps1
# 只打包不改安装
powershell -ExecutionPolicy Bypass -File tools\build_exe.ps1
# 开发时直接开窗口
python desktop.py
```

> ⚠️ **程序必须放在纯英文路径下运行。** .NET Framework 加载 WebView2 的托管程序集时，路径含中文会报
> `Failed to resolve Python.Runtime.Loader.Initialize`，窗口起不来（源码目录在中文路径下没关系，那只是开发时用）。
> 这就是安装脚本固定装到 `%LOCALAPPDATA%\AStockMonitor` 的原因。

### 方式二：浏览器
```powershell
cd a-stock-monitor
python run.py                 # 自动打开本次会话地址（127.0.0.1:8765）
python run.py --port 9000     # 换端口
python run.py --no-browser    # 不自动开浏览器（会打印带本次会话口令的地址）
```
浏览器版同样要求激活或在试用期内，顶栏会显示剩余天数；本地服务只接受本次启动生成的会话令牌，
直接把 `http://127.0.0.1:8765` 复制到别的浏览器会看到「请从桌面程序打开」，不会暴露行情与授权接口。

自选股存在 `data/watchlist.json`（就是代码数组，可以直接手改，改完刷新页面即可）。

界面分两块：上面是自选股总表（现价、涨跌幅、量比、主散比、主力净额/净占比、**资金信号**、较昨日、承接与共识、题材高度、最近支撑/压力），
点任意一行展开详情——**分时 / 日K / 周K / 月K 四个标签页**：
- 分时：价格线按昨收上下分色、均价线、昨收虚线、**撑压水平线**、量柱、十字线；
- K 线：蜡烛图 + MA5/10/20/60/**MA250 年线** + 成交量柱 + **撑压水平线** + 十字线；
- 右侧：指标卡、四档资金分解（真实逐笔）、承接与共识的判断依据、日线参考位。

![深色主题](docs/screenshot-dark.png)
![浅色主题](docs/screenshot-light.png)
![详情](docs/screenshot-detail.png)

## 指标口径（重要，不要按字面想当然）

### 资金信号（一眼看结论）
总表「资金信号」列把 主散比 + 主力净占比 + 涨跌 组合成一句判断，颜色沿用红涨绿跌：

| 条件 | 信号 | 含义 |
|---|---|---|
| 大单买、卖都重、净额打平 | 对倒换手 | 双向对倒，净额方向不可信 |
| 主散比 ≥80% 且净占比 ≤−2% 且股价 ≤+0.3% | **对倒/出货** | 买盘几乎全是大单，资金却在流出——典型对倒出货 |
| 净占比 ≥ +10% | **强力扫货** | 主力强力买入 |
| 净占比 ≤ −10% | 大力出货 | 主力大力卖出 |
| 净占比 ≥ +5% / ≤ −5% | 积极买入 / 资金流出 | 持续流入 / 流出 |
| 资金进、股价跌 | 逆势吸筹 | 逆势承接 |
| 资金出、股价涨 | 拉高派发 | 警惕诱多 |
| 主散比 ≤30% | 散户主导 | 大单基本没参与 |
| 其余 | 小幅流入 / 小幅流出 / 资金中性 | 方向不强 |

悬停该格能看到具体数值说明。规则在 `astock/metrics.py: flow_note()`。

### 窗口：无边框 + 自绘标题栏
桌面版是 `frameless=True`，标题栏由页面画（`#appTitlebar`，颜色取 `--surface/--line/--text-2`），所以**页面和窗口永远同色**，
切主题时只是一次 CSS 变量重算，没有延迟。

窗口能力靠 `desktop.py` 里的 ctypes 补齐：

| 能力 | 实现 |
|---|---|
| 拖动 | 标题栏 pointerdown → `bridge.drag_start/drag_move`，Python 侧 `GetCursorPos` + `SetWindowPos`（避开 DPI 换算） |
| 最小化 / 最大化·还原 / 关闭 | `bridge.win_min/win_max/win_close`（`ShowWindow` / `WM_CLOSE`） |
| **边缘拖拽缩放** | 加 `WS_THICKFRAME`，并把 `WndProc` 子类化接管 `WM_NCHITTEST`：边缘 6px 返回 `HTLEFT/HTRIGHT/HTTOP/HTBOTTOM` 及四角，中间返回 `HTCLIENT`；最大化时跳过 |

实测命中码：左 10、右 11、上 12、下 15、左上 13、右下 17、中心 1，鼠标移到边缘会显示对应缩放箭头。

### 主题：深色 / 浅色
顶栏按钮或快捷键 **T** 切换；选择记在 localStorage，并写给服务端 `data/prefs.json`（浏览器、桌面各记各的）。
桌面版的标题栏是页面的一部分，切换主题就是改 `<html data-theme>`，同一帧变色，不经过任何系统调用——这也是换掉原生标题栏的原因。

### 主力资金：easy_tdx 真实逐笔，四档按成交额分
`easy-tdx-rust` 直连通达信，拿到的是**每一笔成交**（不是 3 秒聚合包），一天几千笔、一次全量约 0.1–0.5 秒。
按成交额分档（东财口径）：超大 ≥100 万、大 20–100 万、中 4–20 万、小 <4 万。
主力 = 超大 + 大，散户 = 中 + 小。

- **主力净额** = 主力主动买 − 主力主动卖；**主力净占比** = 主力净额 ÷ 当日成交额。
- **主散比** = 主力买入额 ÷（主力买入 + 散户买入）×100%。越高说明「买盘越由大单主导」。
  它**不是**「主力净额 ÷ 散户净额」——那两个数在四档口径下互为镜像，相除恒等于 −1，没有信息量。
- **主力买/卖比** = 主力主动买 ÷ 主力主动卖，围绕 1 波动，看攻守转换。
- **对倒嫌疑**：主力买、主力卖都超过成交额 20%、净占比却几乎打平（|净占比| < 2%）→ 大单在双向对倒/换手，
  这时资金四象限的净额方向很可能失真，程序会把分数打折并标出来。
- **量能倍数自动校准**：通达信逐笔的 `vol` 单位不统一（股票是手 ×100，ETF/LOF 实测 ×10），
  用「当日成交额 ÷ Σ(价×量)」反推倍数，茅台实测对账 63.74 亿与腾讯分毫不差。

### 今日 vs 昨日：同一口径
昨日那一份同样是**逐笔重算**（`get_history_transaction_data`），阈值、倍数、算法完全一致，
所以「较昨日」的净占比差（pp）是可以直接比的。不像混用东财/新浪那样口径不同。
盘中是半天、昨日是全天，所以看**净占比**的差，不要看绝对额的差。

### 量价状态（详情页与辅助口径）
量比 1.2 / 0.8 分放量/平量/缩量，涨跌幅 ±0.3% 分上涨/平盘/下跌 → 放量上涨（买盘主动）、放量下跌（警惕出货）、缩量上涨（惜售/跟风不足）、缩量下跌（多为洗盘）等。

### 资金四象限
主力净占比 × 涨跌 → 资金流入·上涨（吸筹拉升）、资金流入·下跌（逆势承接）、资金流出·上涨（拉高派发）、资金流出·下跌（出逃）。
**现在恒有值**（靠真实逐笔），不再依赖东财 push2。`wash:true` 时说明对倒嫌疑，别把箭头当结论。

### 动态撑压线
把「今日均价（VWAP）、今开/今高/今低、昨收/昨高/昨低、MA5/10/20/60/**年线 MA250**、20 日高/低、布林上轨/中轨/下轨、60 日筹码峰、**主力成本 / 20 日 / 60 日主力成本**」全部作为候选价位，按与现价的距离分成支撑（下方）和压力（上方），各取最近 4 个。`near` 表示距现价 0.5% 以内。均价线和今日高低会随盘中变化，所以是「动态」的。分时图和 K 线图上都会把这些价位画成水平线。

### K 线
日 / 周 / 月 K 走通达信（带成交额），带 **MA5 / MA10 / MA20 / MA60 / MA250** 五条均线；MA250 就是年线。
K 线上同样叠撑压线。

### 昨日主力与主力成本（东财 datacenter）
`RPT_DMSK_TS_STOCKNEW` 报表（T-1 收盘后更新）给的是**东财主力口径**（超大单 + 大单）的净额，以及主力成本、20/60 日主力成本、机构参与度。它走 `datacenter-web`，**不受 push2 风控影响**，所以 push2 挂了还能显示：「昨日主力 +6.21 亿 · 主力成本 1505.36」。ETF 没有这份数据，属正常。

### 承接与共识
主表只显示一个组合标签，每只股票一个，红强绿弱：

| 标签 | 颜色 | 含义（鼠标指向可看） | 操作建议 |
|---|---|---|---|
| 有承接·转一致 | 红 | 当前偏强/资金一致做多，可持有/关注；不保证持续上涨 | 持有 / 关注 |
| 有承接·仍分歧 | 黄 | 有承接但资金未统一，震荡观察 | 观察 |
| 弱承接·仍分歧 | 灰 | 承接一般、方向不明，观望 | 观望 |
| 无承接·一致弱 | 绿 | 走弱/一致偏空，减仓/止损 | 减仓 / 止损 |
| 资金分歧·看防守 | 灰/警示 | 异动或口径冲突，只守防守，不猜方向 | 看防守 |

**承接（价格有没有被接住）**：现价 ≥ VWAP → 有承接；回踩 VWAP/今日低点/防守位后快速收回（长下影、收回 VWAP、跌幅收窄）且买卖比 ≥1 或净流出不扩大 → 有承接；略低于 VWAP 但未跌破今日低点/防守位、缩量或跌幅收窄 → 弱承接；放量跌破 VWAP 且反抽不过、跌破今日低点/防守位、或买卖比 <0.8 且净流出扩大 + 跌幅扩大 → 无承接。

**共识（主力与散户从分歧转一致）**：净占比 >0、买卖比 >1 且价格走强/放量站上 VWAP，或较昨日净额明显改善 + 主散比高 → 转一致；买卖比接近 1 或净占比接近 0、较昨日变化不大 → 仍分歧；主力净流出、买卖比 <1、主散比偏低/散户接盘、较昨日恶化、价格走弱 → 一致弱。大跌/跌停却大净流入（或大涨却大净流出）、对倒嫌疑、逐笔与东财口径冲突 → 资金分歧·看防守。

标签用连续确认，不因单次 Tick 翻转：「无承接·一致弱」的硬止损，或跌破 VWAP / 今日低点 / 防守位的降级会立即生效；其他变化要在 15 秒以上的滚动窗口里连续确认两次才切换，期间先显示上一个已确认标签，并在判断依据里写「连续确认中」。量比 <0.8 时不会出现“放量”字样。

点击任意一行，右侧「判断依据」会显示：现价与 VWAP、今日低点/防守位、量比、主散比、买卖比、净占比、较昨日净额、承接形态（长下影/收回VWAP/破位）和口径是否冲突（`support_consensus.details` + `reasons`）。它是规则引擎，不是预测模型。

## 数据源与稳定性

| 数据 | 源 | 可靠性 | 刷新 |
|---|---|---|---|
| 实时价、涨跌幅、量比、换手、市值 | 腾讯 `qt.gtimg.cn` | 高，不封 IP，~50 ms/批 | 3 秒 |
| 分时（1 分钟线） | 腾讯 K 线 | 高 | 12 秒 |
| 日线 + 均线/布林/筹码峰 | 腾讯 K 线 | 高 | 5 分钟 |
| **今日/昨日真实逐笔 + 四档** | **easy_tdx（通达信 TCP）** | 高，0.1–0.5 秒/只 | **5 分钟** |
| 日/周/月 K 线（含成交额） | easy_tdx（通达信） | 高，0.02 秒 | 1 分钟 |
| 昨日资金流基准（兜底） | 新浪 MoneyFlow | 高 | 30 分钟 |
| 昨日主力成本 / 机构参与度 | 东财 datacenter | 高（不受 push2 风控） | 30 分钟 |
| 今日分钟级四档（备用） | 东财 push2 | **低，会被风控** | 45 秒，失败退避 180 秒 |

> easy_tdx 的连接是 TCP，首次 `from_best_host()` 要测速约 5 秒；断了会自动重连，连不上就退回腾讯 3 秒分笔（标「估算」）。

所有请求都绕过系统代理（本机 IE 代理指向 127.0.0.1:10808，走它会从 50 ms 变成 9 秒甚至直接断连）；确实要走代理时设 `ASTOCK_USE_SYSTEM_PROXY=1`。

## 授权服务地址

客户端默认连 `https://astock-license.pages.dev`（Cloudflare Pages 代理入口，国内可直连），
它把请求转发给出平方 Worker `astock-license.1010846753.workers.dev`。
`*.workers.dev` 的 SNI 在国内会被阻断（实测换 IP、换端口、换 SNI fronting 都无效），所以不再让客户端直连它。

需要改地址时不用重新打包：在 `data/license_server.txt` 写一行地址（或设环境变量 `ASTOCK_LICENSE_SERVER`），
优先级：环境变量 > data/license_server.txt > 默认 Pages。

## 更新与发布

### 客户端行为
- 启动约 4 秒后**静默检查**一次；发现新版本就弹窗（显示版本号、更新说明、大小），可以「稍后」关掉，不更新也能继续用；
- 标题栏左侧有 `v1.0.3` 版本号和 ⟳ 按钮，随时手动检查；有新版时按钮右上角亮红点；
- 点「立即更新」才下载：下载 → sha256 校验 → 关闭程序 → robocopy 覆盖程序文件（**跳过 data，自选股和设置保留**）→ 自动重启；
- 关掉的版本会记在 localStorage，同一个版本不再重复弹窗。


### 镜像源（给国内用户加速）
客户端支持**多源按顺序回退**，一个卡住/被墙就自动换下一个：

```
更新源（清单）：DEFAULT_FEEDS 里按顺序列，单个源连接 6 秒、读 12 秒超时，失败换下一个
  1) raw.githubusercontent.com/<OWNER>/<REPO>/main/update.json     主源
  2) cdn.jsdelivr.net/gh/<OWNER>/<REPO>@main/update.json           GitHub 的 CDN 镜像，国内通常更快
  3) gh-proxy.com/https://raw.githubusercontent.com/<OWNER>/<REPO>/main/update.json  国内 GitHub 反代
  4) 自己的对象存储 / 服务器
安装包（zip）：清单里可以给多个地址，主地址失败或 sha256 不符就换下一个
  "package": "https://github.com/.../releases/latest/download/AStockMonitor.zip",
  "package_mirrors": [
    "https://gitee.com/<OWNER>/<REPO>/releases/download/v1.0.3/AStockMonitor.zip",
    "https://你的桶.oss-cn-hangzhou.aliyuncs.com/astock/AStockMonitor.zip"
  ]
```

- 只有 **sha256 对得上**的包才会被采用，镜像被篡改/下到半截都会被拒；
- 用哪个源、试过哪些，`/api/update/check` 会返回 `feed` / `fallback` / `tried`，排查时直接看；
- 发布时一条命令就能写进镜像地址：

```powershell
powershell -ExecutionPolicy Bypass -File tools\publish_update.ps1 `
    -Version 1.0.3 -GitHub OWNER/REPO `
    -PackageMirrors "https://gitee.com/OWNER/REPO/releases/download/v1.0.3/AStockMonitor.zip,https://你的桶.oss-cn-hangzhou.aliyuncs.com/astock/AStockMonitor.zip"
```

> 注意：`package_mirrors` 里的地址是**完整 URL**，每版都要改成对应的版本（不像 `latest/download` 是固定的）。

### 发布者：发一版
```powershell
# 1. 改代码、测试
# 2. 一条命令打包 + 生成更新包和清单
powershell -ExecutionPolicy Bypass -File tools\publish_update.ps1 `
    -Version 1.0.3 `
    -BaseUrl https://你的地址/astock `
    -Notes "修复了什么、加了什么"
```
产物在 `dist\release\`：
- `AStockMonitor-1.0.3.zip`（约 90 MB）
- `update.json`（版本、说明、包的地址、sha256、大小）

把这两个文件传到 `BaseUrl` 那个目录，客户端下一次检查就会提示 v1.0.3。**其他人装的是同一套程序，只要更新源相同，他们也会同时收到这版。**

### 需要什么「服务器」？

**不需要后端服务，只要一个能放两个静态文件的 HTTPS 地址。** 客户端只会 `GET update.json` 和 `GET xxx.zip`。

| 方案 | 成本 | 适合 | 备注 |
|---|---|---|---|
| **对象存储**（阿里云 OSS / 腾讯 COS / 七牛） | 几元/月 | 面向国内用户 | 最省心：开静态站点、传两个文件、拿到 HTTPS 域名；国内速度快 |
| **自己的 Nginx / 虚拟主机** | 已有就用 | 有现成站点 | 建个 `/astock/` 目录扔两个文件即可，注意 `update.json` 别被缓存（`Cache-Control: no-cache`） |
| **GitHub Releases** | 免费 | 开源分发 | zip 放 Release 资产；`update.json` 放仓库 raw 或一起放 Release（需固定 URL），国内访问可能不稳定 |
| **局域网共享** | 免费 | 只给内网同事 | `feed_url` 直接写 `\\NAS\astock\update.json`，无需 HTTPS |

> 建议用 HTTPS + 静态托管：`sha256` 已经在 `update.json` 里，客户端校验不过会直接拒绝更新，避免下到半截的包。

### 让新用户自带更新源
把 `update.json` 的地址写进 `astock/version.py` 的 `DEFAULT_FEED`，再打一次包分发 —— 新用户装完就自动检查。
老用户也可以手动建 `data\update.json`（格式见 `data\update.example.json`，或设环境变量 `ASTOCK_UPDATE_FEED`）。

## 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/snapshot` | 全部自选股 + 市场状态 + 各项数据年龄 |
| GET | `/api/stock/{code}` | 单只详情（含 241 点分时序列、日线上下文） |
| GET | `/api/kline/{code}?period=day\|week\|month` | K 线 150 根 + MA5/10/20/60/250 + 撑压线 |
| GET | `/api/search?q=茅台` | 代码/名称联想（腾讯 smartbox） |
| POST | `/api/watchlist` | body `{"query":"600519"}` 或 `{"query":"茅台"}` |
| POST | `/api/theme` | body `{"theme":"light"\|"dark"}`，桌面壳据此切窗口标题栏 |
| DELETE | `/api/watchlist/{code}` | 删除自选 |

## 目录

```
a-stock-monitor\
├─ desktop.py               桌面版入口（原生窗口 + 内置服务）
├─ run.py                   浏览器版入口
├─ astock\
│  ├─ paths.py              源码/打包两种布局下的路径解析
│  ├─ datafeed.py           ← 由 tools/build_datafeed.py 生成，勿手改
│  ├─ feeds.py              easy_tdx 逐笔/K线 + 腾讯/新浪/东财封装 + TTL 缓存
│  ├─ metrics.py            分时/撑压/四象限/意图（纯函数）
│  ├─ engine.py             自选股清单 + 后台轮询 + 快照 + K线
│  └─ server.py             HTTP 服务
├─ static\                  前端（index.html / app.js / style.css）
├─ assets\                  图标（app.ico / app.png）
├─ tools\
│  ├─ build_datafeed.py     从 SKILL.md 重新生成 datafeed.py
│  ├─ engine_probe.py       引擎命令行自检
│  ├─ make_icon.py          生成图标
│  ├─ build_exe.ps1         PyInstaller 打包
│  └─ install_app.ps1       打包 + 安装到 LOCALAPPDATA + 建桌面快捷方式
├─ data\                    watchlist.json、样例快照
├─ smoke_test.py            行情接口自检
└─ README.md
```

## 已知不足

- 自选股不预置、删空就空着（重启也不会再塞回来），空列表有引导和示例按钮。
- `主散比` 在主力和散户买入额都极小的小票上会跳到极端值（如 11%），看趋势别看绝对值。
- 月 K 的 MA250 需要 250 个月数据，上市不足 20 年的票这条线是空的（日/周 K 正常）。
- 东财 push2 那一路仍是"有就用、没有就算"，只作分钟级四档的补充；主判定不依赖它。
- 逐笔按 5 分钟刷新，盘中最新一笔最多滞后 5 分钟。
