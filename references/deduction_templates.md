# Forward 演绎句式库

> 演绎 ≠ 归纳。演绎必须写成 "前提 A + 前提 B → 必然结论 C"。写不成 = 是归纳，是跳跃。
> 本文件提供 A/B 类的标准句式——不是模板填空，是**检验思考是否到位的尺子**。

---

## 演绎 vs 归纳（v6.0 核心区分）

| 归纳/外推（❌） | 演绎（✅） |
|---------|--------|
| "Bookings +80% → 明年收入 +80%" | "Bookings $41M ÷ ASP $1M = 40 台 × 6 月周期 → 年化 80 台 × $1M = $80M" |
| "AI 主题下成长股值 10x P/S" | "TAM $100B × 5% 份额 = $5B 收入 × 25% FCF margin = $1.25B FCF × 20x = $25B 市值" |
| "TTM P/E 52 太贵" | "TTM EPS $2.37 × 52 = 现价；但 FY26 EPS $6-8 × 18x forward = FY26 公允 $108-144" |

**核心**：演绎必须能拆到"数量 × 单价 × 周期"或"TAM × 渗透 × 单位经济"的可验证原子层。拆不到 → 不是演绎。

---

## A 类句式（已盈利成长股）

### 句式 A-1：增量 operating leverage → forward EPS

```
前提 1：TTM 收入 = $X B，TTM op margin = Y%
前提 2：未来 3 年收入 CAGR 演绎 = Z%（来自 bookings / 指引 / 产能扩张）
前提 3：增量 op margin = W%（增量收入中转化为 op income 的比例）
          └── 来源：历史 4-8 季度增量拟合 or 管理层 target

→ 3 年后 op income = X × (1+Z)³ × avg op margin'
→ 3 年后 EPS = op income × (1 - tax) / 股数（含稀释）
→ 目标 forward P/E（按同业或历史区间）
→ 3 年合理市值
```

### 句式 A-2：Rule of 40 的时间延展

```
前提 1：当前 Rule of 40 = 增速 % + FCF margin % = N
前提 2：增速路径（3 年）：今年 Z%，3 年后 Z'%
前提 3：FCF margin 路径（3 年）：今年 F%，3 年后 F'%（由 op leverage 推）

→ Rule of 40 的持续性如何？
→ 如果 3 年后 Rule of 40 仍 ≥ 40 → forward P/E 溢价 15-20%
→ 如果 3 年后 Rule of 40 < 30 → forward P/E 压缩 30-40%（增长 deceleration）
```

### 句式 A-3：PEG cross-check

```
前提 1：forward P/E = A
前提 2：forward EPS 增速 = B%
→ PEG = A / B
→ PEG < 1.0 = 便宜；1.0-1.5 = 合理；> 1.5 = 贵（需高增长持续性撑）
```

### A 类真实 case：AGX 2025-03

```
前提 1：TTM EPS = $2.37（FY25 Q3 accumulative）
前提 2：Backlog +75% YoY（filing 原文 A 级）
前提 3：EPC 订单转收入周期 12-18 个月 → FY26 收入锁定度 ~60%
前提 4：增量 op margin 18%（过去 2 年拟合，EPC 行业典型）

→ FY26 收入 ≈ FY25 × (1+0.4) = $0.7B × 1.4 = $0.98B（保守）
→ FY26 op income ≈ $0.98B × 13% avg op margin = $127M
→ FY26 EPS ≈ $6-8（股本 ~13M 股）
→ 目标 forward P/E：AI infra 同业 18-22x
→ FY26 公允价 = $6-8 × 20 = $120-160

→ 2025-03 价格 $130 对应 forward P/E ~18x → **不贵**
→ TTM P/E 52 只是看历史，forward 才看未来
```

**AGX 错判根因**：用 TTM P/E 52 推断"贵"，跳过了 forward 演绎——**句式 A-1 都没写完**，就是跳跃。

---

## B 类句式（未盈利成长股）

### 句式 B-1：TAM × 渗透 × 单位经济 → mature state 估值

```
前提 1：TAM = $X B（来自行业报告 / 管理层 IR）⚠️ C 级证据
前提 2：可及市场 = TAM × P_accessible（排除地理 / 监管限制）
前提 3：成熟期市场份额 = S%（类比同业领导者 / 技术壁垒推）
前提 4：成熟期毛利率 = G%（单位经济演绎，不是管理层"target"）
前提 5：成熟期 FCF margin = F%（= G% − 持续性 opex 强度）

→ 成熟期年收入 = TAM × P_accessible × S%
→ 成熟期 FCF = 收入 × F%
→ 成熟期 EV = FCF × 20-25x（成熟成长股倍数）
→ 折回现值 = EV / (1 + r)^n，r = 10-15%，n = 到达成熟的年数
```

### 句式 B-2：Bookings → 收入锁定度 → runway 生存

```
前提 1：当前 bookings = $X M（backlog + 新签订单）
前提 2：ASP = $Y M/单位，订单规模 = X/Y 单位
前提 3：发货周期 = Z 月 → 未来 Z 月可实现收入 = 订单数 × Y
前提 4：Bookings YoY 增速 = W%（加速 / 减速 / 持平）

→ 未来 Z 月收入能见度 = bookings × realization rate
→ 对应毛利 = 收入 × gross margin
→ 对应 OpEx 烧钱 = 当前季度烧钱 × 4
→ 未来 4 季度现金净变化 = 毛利 − OpEx ± 营运资金
→ 结合当前现金 = runway 年数
→ 是否撑到 FCF 正拐点？
```

### 句式 B-3：单位经济（SaaS）

```
前提 1：CAC（客户获取成本）= $A
前提 2：ARPU × gross margin = $B/年（每客户年毛利贡献）
前提 3：客户 churn rate = C%/年 → 平均 lifetime = 1/C 年
前提 4：LTV = B × lifetime = $D
前提 5：NRR = E%（> 100% 意味着现有客户年度扩张）

→ LTV/CAC = D/A
    < 3 → 单位经济差，归零风险高
    3-5 → 健康
    > 5 → 优秀
→ CAC payback = A / B × 12 个月
    < 18 月 → 健康
    > 30 月 → 烧钱模式不可持续
→ NRR > 120% + LTV/CAC > 5 + churn < 10% → Power Law 候选
```

### B 类真实 case：AEHR 2024 早期

```
前提 1：bookings $41M → ASP $1M/系统 → 41 台订单
前提 2：发货周期 6 月 → 未来 2 季度收入 ~$40M
前提 3：FY24 收入 ~$65M → FY26 演绎 = bookings 复利
        假设 FY25 bookings +50%（AI burn-in 渗透）= $92M bookings
        FY26 收入 ≈ $92M（实现率）+ 新增订单 → $120-180M
前提 4：毛利率 45%（半导体测试设备行业）→ FY26 毛利 ~$60-80M
前提 5：OpEx ~$30M/年 → FY26 op income ~$30-50M
前提 6：股本 ~30M 股 → FY26 EPS $1-1.7
前提 7：同业成熟期 forward P/E 20-25x

→ FY26 公允价 $20-42
→ 2024-01 价格 $17 时 → forward upside 2-3x
→ 2024 早期 bookings 进一步确认 AI supercycle → FY27 演绎 $40+
→ 2024-01 $17 入场 → 潜在 2-3x，价格飞过 $44 后仍 1.5x upside
```

**AEHR 漏抓根因**：前提 1 拆到"数量 × 单价"是演绎，但通用 skill 只做了"bookings +80%"就停了 → **句式 B-2 写了一半**。Sizing 也没跟上演绎——2% 试探 vs. 演绎强度不匹配。

---

## 检验清单（输出前 self-check）

- [ ] 演绎写成 "前提 A + B → 必然 C" 了吗？
- [ ] 前提是 A 级（filing）/ B 级（管理层）/ C 级（估算）？复合取最弱
- [ ] 数字拆到原子层了吗（数量 × 单价 × 周期 或 TAM × 渗透 × 单位经济）？
- [ ] TTM 作为主锚了吗？如果是 → **违反禁用清单 #1**
- [ ] 结论的仓位建议 与 演绎强度 匹配吗？

---

## 一句话

**演绎不是填空，是把判断拆到原子层的手艺**。AGX 死在 A-1 没写完；AEHR 死在 B-2 只写一半。写完一整条演绎链 = 思考到位；写不完 = 承认不懂、继续查。
