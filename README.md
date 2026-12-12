> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Crypto Card Compare / U 卡对比百科

[![GitHub Pages](https://img.shields.io/badge/部署-GitHub%20Pages-blue?logo=github)](https://91vrvd.github.io/ucards-compare/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/91vrvd/ucards-compare/pulls)

All common crypto spending cards in one table, so you can quickly compare cashback, fees, eligibility, and regional restrictions. Card details change, so double-check the issuer's official site before applying.

**English:** Compare crypto payment cards by cashback, fees, eligibility, KYC, and regional limits. Check the issuer's current terms before applying.

📡 **Live site**: [https://91vrvd.github.io/ucards-compare/](https://91vrvd.github.io/ucards-compare/)

---

## 📖 Background

In 2026, the crypto spending card (U card) market exploded—EtherFi, Plasma, Bitget, Bybit, Crypto.com, RedotPay, and others all launched U card products. But information is scattered across official sites, community posts, and Telegram groups, with inconsistent fee rates, cashback, and KYC policies. **There's no single place to compare them all.**

[@DRbitcoin36](https://x.com/DRbitcoin36/status/2073730077813342250) posted: "Compile the cashback rates, cost drag, whether Chinese applicants are eligible, promos, and U card yield rates all in one place."

This project is a response to that need.

---

## 🚀 Features

### 📊 Multi-dimensional comparison table
- **10 major U cards** compared side by side: EtherFi, Plasma, Bitget, Bybit, Crypto.com, RedotPay, Binance, OKX, Gate, Backpack
- Core dimensions: **cashback rate · fees/cost drag · mainland China availability · accepted ID · benefits · balance yield · issuing network · card type**
- Full table on desktop, stacked card layout on mobile

### 🇨🇳 In-depth mainland China availability labels
- **🟢 Directly usable**: officially supports mainland residents, but ID requirements may still apply (e.g., Bitget Wallet Card requires a Chinese passport and does not currently accept national ID cards)
- **🟡 Conditionally usable**: requires overseas proof of address / passport / invite code, etc. (e.g., Plasma One, Crypto.com)
- **🔴 Not usable**: explicitly restricted for mainland China users (e.g., Binance, OKX, Bybit)
- Each card notes: **accepted ID type** (national ID/passport), whether an overseas address is needed, whether an overseas phone number is needed, and whether there are IP restrictions

### 🔍 Smart filtering
- By mainland availability: directly usable / requires overseas address / not usable
- By feature: cashback / balance yield / no monthly fee / virtual card / physical card

### 📋 Card detail pages
Click any card for full details, organized into 6 sections:
1. 🇨🇳 **Mainland availability**: ID requirements, overseas address, phone number, IP restrictions, application requirements
2. 💰 **Cashback details**: tier system, cashback rate, cap, exclusions
3. 💸 **Fee breakdown**: card issuance fee, conversion fee, FX fee, ATM fee, inactivity fee, etc.
4. 🎁 **Promos & benefits**: airport lounge access, subscription reimbursement, referral rewards, mobile payment support
5. 📈 **Balance yield**: APY, demand/fixed-term, interest calculation method
6. 💳 **Top-up methods**: supported currencies, chain networks, fiat deposit

### 🎨 Design
- Dark Web3-style theme
- Gold accent + green/yellow/red status markers
- Responsive design, adapts to desktop/mobile

---

## 🛠 Tech stack

| Category | Technology |
|---|---|
| Framework | React 18 + TypeScript |
| Build tool | Vite 5 |
| Styling | Tail
1. **时效性风险**：U 卡市场变化极快，返现比例、KYC 政策、支持地区可能已变动。需要定期更新。
2. **大陆用户实测数据不足**：部分卡（如 Bitget Wallet Card）虽然官方列出大陆居民申请规则，但缺少中文社区的批量实测反馈；且 Bitget Wallet Card 与 Bitget 交易所 Card 口径不同，必须分开看。
3. **缺少更多小众 U 卡**：KAST、Tuyo、Coinbase One、Revolut 等尚未纳入。
4. **Fiat 法币入金路线未详细标注**：对于大陆用户，从 CNY 到 U 卡全链路（人民币→USDT→U 卡消费）的磨损未计算。
5. **缺少用户评价/评分**：目前只有客观数据，没有社区评分或使用体验维度。

### 功能层面
6. **无后端/数据库**：纯静态 JSON，更新数据需要修改 JSON 文件并重新部署。
7. **无搜索/排序**：表格暂不支持按返现/生息等维度排序。
8. **无多语言**：仅中文，英文用户无法使用。
9. **无暗黑/明亮模式切换**：固定深色主题。
10. **无 RSS/变更通知**：数据更新后用户无法自动获知。

### 体验层面
11. **移动端详情页体验可优化**：卡片堆叠布局信息密度高，长卡片滚动不便。
12. **缺少可视化图表**：返现/费用/生息等数据可以用雷达图或柱状图直观对比。
13. **无障碍（A11y）不完整**：屏幕阅读器支持、键盘导航等未测试。

---

## 🤝 参与贡献

欢迎提交 PR！以下是一些可以立即动手的改进方向：

### 🟢 简易（适合首次贡献）
- 更新某张卡的最新费率/政策数据（修改 `src/ucard_data.json`）
- 修正错别字、翻译、格式问题
- 新增一张小众 U 卡的数据

### 🟡 中等
- 添加表格排序功能（按返现/生息降序排列）
- 添加表格导出 CSV 功能
- 优化移动端详情页布局
- 添加英文翻译

### 🔴 进阶
- 接入后端 API，实现数据自动化更新
- 添加数据可视化（雷达图、柱状图对比）
- 添加用户评价/评分系统
- SEO 优化 + Open Graph 标签

### 贡献流程
```bash
1. Fork 本仓库
2. 创建特性分支：git checkout -b feature/your-feature
3. 提交更改：git commit -m 'feat: 添加某功能'
4. 推送分支：git push origin feature/your-feature
5. 提交 Pull Request
```

---

## 📄 许可证

MIT License — 详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

- 灵感来源：[@DRbitcoin36](https://x.com/DRbitcoin36) 的推文
- 数据研究：基于公开资料、官方文档和社区反馈交叉整理
- 网站构建：基于 Vite + React + Tailwind CSS

---

<p align="center">
  <sub>Open data for the crypto community · 2026</sub>
</p>


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
