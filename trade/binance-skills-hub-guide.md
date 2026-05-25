# Binance Skills Hub 用法整理

来源页面：
- https://www.binance.com/zh-CN/skills

更新时间：2026-05-25

一、这是什么
- Binance Skills Hub 不是普通用户交易首页。
- 它本质上是给 AI Agent / 开发者使用的 skills 市场。
- 作用是：把 Binance 和 Binance Web3 的各种能力封装成 skill，供 agent 通过自然语言调用。

页面主旨可以概括为：
- Crypto runs 24/7, so should your AI agent
- 提供面向 agent 的加密能力目录
- 覆盖 CEX、DEX、钱包、支付、链上查询、Meme、Smart Money 等场景
- skill 上架前会做安全审查

二、页面怎么用
1. 打开 Skills Hub 页面
   - https://www.binance.com/zh-CN/skills

2. 用搜索框找 skill
   - 页面支持按名称/描述搜索
   - 也支持排序（页面里看到的是 Alphabetical）

3. 点进 skill 详情
   - skill 详情页通常会告诉你：
     - 什么问题适合触发这个 skill
     - 底层用什么命令/CLI
     - 安装命令是什么
     - 有时还会提示要追加 --json

4. 安装 skill
   - 详情页通常会给出类似：
     - npx skills add https://github.com/binance/binance-skills-hub/tree/main/skills/...
   - 这表示把对应 skill 安装到支持 skills 的 agent 环境里

5. 在 agent 中调用
   - skill 装好后，可以直接用自然语言触发
   - 例如：
     - 查这个 token 是否 honeypot
     - 查这个地址的持仓
     - 看最近 smart money 在买什么
     - 用钱包 swap 某个 token

三、是否需要登录
分两层：

1. 浏览页面、看 skill 列表
- 一般不需要登录

2. 真正调用 skill
- 部分只读查询 skill 可能不需要账户权限
- 涉及交易、账户、支付、钱包签名等操作，往往需要：
  - 登录 Binance
  - API/账户授权
  - 连接 Web3 钱包

其中页面上明确能看到：
- binance：Requires auth

四、我在页面上看到的主要 skill

1. binance
- 类型：binance
- 描述：Use binance-cli for Binance Spot, Futures (USD-S), and Convert. Requires auth.
- 含义：
  - 现货
  - U 本位合约
  - Convert
- 备注：这是目前页面里最明确的合约相关 skill

2. binance-agentic-wallet
- 类型：binance-web3
- 用途：
  - connect/disconnect wallet
  - sign in / sign out
  - 查 wallet address / balance / tx-history
  - send token
  - market-order swap
  - limit order
  - prediction market
- 这是偏 Web3 钱包和链上交互，不是中心化合约主战场

3. query-token-info
- 类型：binance-web3
- 用途：
  - 按关键字、合约地址、链查询 token
  - 查元数据、社交链接
  - 查实时市场数据：价格、趋势、成交量、holders、liquidity 等

4. query-token-audit
- 类型：binance-web3
- 用途：
  - 查询 token 安全审计
  - 识别 scam / honeypot / 恶意合约
  - 适合排雷

5. query-address-info
- 类型：binance-web3
- 用途：
  - 查询链上地址的 token 持仓与仓位
  - 适合地址分析和钱包跟踪

6. crypto-market-rank
- 类型：binance-web3
- 用途：
  - 市场排行、热搜、热门 token
  - Smart Money inflow 排名
  - meme 排名
  - trader PnL 排行

7. meme-rush
- 类型：binance-web3
- 用途：
  - 新 meme token
  - launchpad token
  - 热点题材 / narrative

8. trading-signal
- 类型：binance-web3
- 用途：
  - Smart Money 信号订阅与查询

9. fiat
- 类型：binance
- 用途：
  - 法币支付能力、支持国家/币种/支付方式、价格

10. p2p
- 类型：binance
- 用途：
  - P2P/C2C 市场与订单相关
- 页面里还明确提示：
  - 不要用于 spot/futures prices、exchange trading、deposit/withdraw 等非 P2P 场景

11. payment-assistant
- 类型：binance
- 用途：
  - Binance Pay 收付款

12. onchain-pay-open-api
- 类型：binance
- 用途：
  - 用法币买 crypto 或把 Binance 账户里的币直接发到链上地址

13. square-post
- 类型：binance
- 用途：
  - 发 Binance Square 内容

14. binance-tokenized-securities-info
- 类型：binance-web3
- 用途：
  - Ondo 代币化美股信息
  - 不是普通 crypto token 查询工具

五、合约相关能力结论
- 有合约相关 skill。
- 当前从列表里最明确能确认的就是：
  - binance -> Spot + Futures (USD-S) + Convert
- 也就是说：
  - 它至少覆盖 Binance U 本位合约相关能力
- 但仅从技能列表页，暂时无法完全确认它细分支持哪些动作，例如：
  - 开多/开空
  - 改杠杆
  - 查持仓
  - 平仓
  - 止盈止损
  - 条件单
- 这些通常需要继续看 skill 详情页或其 GitHub 里的 SKILL.md / reference 文档。

六、如果是研究型工作流，优先值得看哪些 skill
按研究价值排序，优先级较高的是：

第一层：只读研究型
- query-token-audit
- query-address-info
- query-token-info
- crypto-market-rank
- trading-signal
- meme-rush

第二层：执行型
- binance
- binance-agentic-wallet

建议顺序：
1. 先装只读 skill 试水
2. 先做 token / address / signal / rank 查询
3. 最后再接入带权限和资金风险的执行型 skill

七、最实用的使用顺序
如果目标不是开发，而是先拿来用，建议：

1. 先确定目标场景
- 查币
- 查地址
- 查安全性
- 看 smart money
- 看 meme 热点
- 合约交易

2. 选对应 skill
- 查币 -> query-token-info
- 排雷 -> query-token-audit
- 查地址 -> query-address-info
- 看排行 -> crypto-market-rank
- 看热钱 -> trading-signal
- 看 meme -> meme-rush
- 合约 -> binance

3. 安装 skill
- 按详情页提供的 npx skills add ... 安装

4. 在 agent 环境里加载 skill
- 然后用自然语言触发

5. 有资金风险的动作最后再开
- 尤其是：
  - 现货/合约
  - 钱包签名
  - 支付
  - 链上转账

八、当前最重要的理解
- 这不是“打开网页直接下单”的用户前端
- 而是“给 AI Agent 增加 Binance / Web3 能力”的入口
- 最合理的使用路径是：
  - 先 research
  - 再 execution
  - 先只读
  - 再授权

九、如果后续要继续深挖的方向
1. 深挖 binance skill 详情
- 确认 Futures (USD-S) 具体支持哪些合约命令

2. 逐个拆解研究型 skill
- query-token-audit
- query-address-info
- query-token-info
- crypto-market-rank
- trading-signal
- meme-rush

3. 形成更适合个人交易体系的 skill 对照表
- 例如：
  - 钱包追踪用哪个
  - meme 排雷用哪个
  - 合约观察用哪个
  - Smart Money 跟踪用哪个
