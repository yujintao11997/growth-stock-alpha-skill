---
name: growth-stock-alpha-skill
version: 6.0.0
last_updated: 2026-04-20
description: 成长股专用 alpha skill。服务**已盈利成长股**（A 类：GAAP 盈利 + 毛利 ≥ 50% + 增速 ≥ 20%）和**未盈利成长股**（B 类：亏损但高增速 + 盈利路径明确）。架构 = Alpha Engine（进攻找拐点 + 预期差 + 仓位勇气）+ 三闸门（A/B 分类 + forward 演绎 + 成长股失败模式）+ Holding Discipline（拿住不卖飞）。**禁用 TTM 作主估值**是硬规则。TRIGGER：用户给成长股 ticker 要求"分析 / 估值 / 值多少 / 要不要重仓 / 长期看 / 找 alpha / 财报解读"+ 标的符合 A/B 分类。SKIP：价值股、周期股、困境反转（走通用 skill）、纯宏观、短线技术面。
---

# v6.0 · 成长股 Alpha Skill

## 宗旨

**成长股 Alpha = 对时间的正确贴现 × 对预期差的早期识别 × 对仓位的勇气**

- v5.1.1 通用 skill 是"不犯错 skill"——强在防错，弱在抓 alpha（AEHR $44 漏抓、AGX 5x 错过都是这个病）
- v6.0 成长股 skill 是"**敢下对的注 skill**"——架构从防御主导翻转为**进攻 + 防御分离但串联**

**砍掉所有价值股/周期股/反转的兼容性负担，专注成长股独有规律**：
- TTM 估值禁止作主锚（公理 1 硬规则）
- forward 模型主导（A 类 Rule of 40，B 类 TAM × 单位经济）
- 预期差 ≥ 50% + 归零 < 10% → 仓位勇气锁强制首批 ≥ 5%
- 永远启动 Premortem subagent（对抗 confirmation bias）

---

## 思考方式 3 问（v6.0 最高优先级）

**分析开头强制自问 3 个问题。回答不出来 → 说明思考没到位，不要急着写报告**。

### 问题 1：我在用第一性原理推导，还是在归纳外推？

- ❌ **外推**（AEHR 反例）：从 bookings $92M → 直接乘系数"$150M"
- ✅ **第一性**：ASP $1M/台 × $41M 订单 = 40 台 → 6 月发货周期 → annualized 80 台 → FY27 $150-180M
- **检验**：数字能拆到"数量 × 单价 × 周期"层吗？不能 → 是归纳

### 问题 2：这一步推理是演绎还是跳跃？

- ❌ **跳跃**（AGX 反例）：TTM P/E 52 → "贵，等 $100"（跳过 forward 推演）
- ✅ **演绎**：TTM EPS $2.37 × 52 = $124 只解释现价；backlog +75% → FY26 EPS $6-8 → forward P/E 18x → 不贵
- **检验**：能写成"前提 A + 前提 B → 必然结论 C"吗？写不成 → 是归纳不是演绎

### 问题 3：我主动联想到哪些替代解释 / 失败模式 / 隐藏依赖？

- ❌ **浅联想**：失败模式只想到"竞争加剧"
- ✅ **深联想**：
  - 替代解释：bookings 是泵价出货前奏而非真需求？
  - 失败模式：lead customer 自研 / 对手切入 / 整合失效 / 单位经济永远不 work
  - 隐藏依赖：ASP 假设 / 周期假设 / 客户 capex 周期假设
- **检验**：失败模式 ≥ 3 个 + 至少 1 个"隐藏依赖"（非明显风险）？不能 → 联想太浅

**这 3 问是认知闸门**——答不出就过不去。不是格式填空（会被 gaming），是**真检验点**。

---

## 七段骨架（进攻 + 防御串联）

```
ticker 进入
   ↓
① A/B 分类闸门          ── 分类错 → 工具全错（growth_taxonomy.md）
   │   A 类：GAAP 盈利 + 毛利 ≥ 50% + 增速 ≥ 20%
   │   B 类：亏损 OR 毛利未稳定 OR 盈利路径 ≥ 2 年
   │   伪成长：毛利 < 30% 且亏损 → 拒绝（不适用本 skill）
   ↓
② Alpha Engine 扫描     ── 进攻模块（alpha_engine.md）
   │   Inflection Scanner：bookings / 毛利 / NRR / 指引 / 客户集中
   │   Variant Identifier：共识增速 vs 我的演绎增速，差值 ≥ 50% = home run 种子
   │   Asymmetric Bet Calculator：upside / downside ≥ 5:1
   ↓
③ Forward 演绎链        ── 防御第一闸（deduction_templates.md）
   │   A 类句式：增速 × 增量 op margin → forward EPS → forward P/E
   │   B 类句式：TAM × 渗透 → peak revenue；单位经济 → mature FCF margin；runway
   │   **禁用 TTM 作主估值**（硬规则）
   ↓
④ Premortem subagent   ── 防御第二闸 · 永远启动（premortem_agent.md）
   │   独立拉数据 + 独立出反方 + 成长股特有失败模式
   │   失败模式 ≥ 3 个，≥ 1 个隐藏依赖
   ↓
📍 Stance 定稿：长期看好/中性/看空 + 核心理由 1-2 句
   ↓
⑤ Sizing Courage Lock  ── 仓位勇气硬锁（alpha_engine.md §4）
   │   预期差 ≥ 50% + 归零 < 10% + 空间 ≥ 3x → 首批 ≥ 5%
   │   禁用 2% 试探（除非归零 > 20%）
   ↓
⑥ Entry / Holding / Exit 规则  ── holding_discipline.md
   │   Entry：Catalyst-driven（财报 / 订单 / 产品发布），不是价格 anchor
   │   Holding：drawdown ≥ 30% 强制 re-run 三闸门
   │   Exit：增速 deceleration + forward P/E 同业 2σ 双触发（不按涨幅）
   ↓
⑦ Journal               ── 条件 + 证伪 + 时间窗口 + 主观倾向来源
```

### 两个结论强制分离

- 📍 **长期 stance**（3-5 年方向）：看好 / 中性 / 看空 + 1-2 句核心理由
- ⚡ **短期执行**（3-6 月行动）：首批入场 / 等 catalyst / 观望 + 具体触发事件

---

## 禁用清单（硬锁，不是建议）

**违反 = 直接错**，不允许例外：

1. ❌ **TTM P/E / TTM P/S 作主估值**（沿用 memory feedback_supercycle_forward_anchor v2）
   - 可作参考，**不得下调入场价 > 10%**
   - AGX 教训：TTM P/E 52 吓跑 forward 演绎 → 错过 5x

2. ❌ **"52 周高点 × 0.5" 作入场 anchor**
   - 成长股在超级周期中，52 周区间每 3 个月就过时
   - AGX 教训：等 $100（52 周高点 × 0.5）→ 股价从未回到，直接飞到 $189

3. ❌ **未盈利公司"历史平均倍数"**
   - B 类公司没有有效历史倍数，分母（收入/EPS）每年翻倍

4. ❌ **2% 试探仓**（沿用 memory feedback_position_sizing_courage）
   - 除非归零概率 > 20%
   - AEHR 教训：2% 试探 → 即使 5x 只赚 10% → 失去 Power Law

5. ❌ **bookings 线性外推**
   - 必须拆成 ASP × 数量 × 周期（第一性原理）
   - AEHR 教训：$92M 直接乘系数 ≠ 真演绎

6. ❌ **TAM × 渗透率 作仓位 > 5% 的主理由**（公理 3）
   - C 级证据不支撑重仓

7. ❌ **"基于训练数据" 讲故事 代替 拉数据**（沿用 CLAUDE.md 元规则）
   - 任何具体数字必须 trace 到 longbridge / WebSearch / filing

---

## 推理优先级（全 skill 最高规则）

**冲突时**：**公理演绎 > forward 模型 > Pattern / 技术面 / TTM**

- Pattern 只在 Premortem 作反方弹药（不做正方主推）
- 技术面（52 周、趋势线、RSI）仅影响**时机 + 仓位微调 ±20-30%**
- TTM 估值**禁止反转 forward 演绎主方向**

**AGX / AEHR 两次失败的共同根因**：TTM / 52 周 anchor 压制了公理 1 forward 演绎。v6.0 把这条升格为硬规则。

---

## 数据纪律（继承 v5.1，不变）

任何 ticker 进入 skill → 并行拉：
- `longbridge News / Filings / Topics`
- `WebSearch`（最近 90 天）
- 缺口时**主动请求用户补数据**（如 K 线截图）

输出第一段**强制** "📊 数据获取摘要" 格式——详见 [data_discipline.md](references/data_discipline.md)

---

## 问题链可见性（继承 v5.1，不变）

输出必须可见 ≥ 3 个"疑问 → 求证 → 新疑问"循环。暴露认知边界 = 对抗胆小 + 对抗流畅性——详见 [question_chain.md](references/question_chain.md)

---

## Premortem subagent（v6.0 永远启动）

不再按仓位分级——**任何成长股分析都启动**。理由：成长股故事脆弱 + 预期差大 → confirmation bias 代价更大。详见 [premortem_agent.md](references/premortem_agent.md)

---

## References 导航

| 文件 | 用途 | 激活时机 |
|------|------|------|
| [growth_taxonomy.md](references/growth_taxonomy.md) | **v6.0 核心**：A/B 分类闸门 | ① 分类闸门 |
| [alpha_engine.md](references/alpha_engine.md) | **v6.0 核心**：Inflection Scanner + Variant + Sizing Courage Lock | ② ⑤ |
| [deduction_templates.md](references/deduction_templates.md) | forward 演绎句式（A/B 类） | ③ 演绎链 |
| [failure_modes_library.md](references/failure_modes_library.md) | 成长股特有失败模式库（按类 × 按行业） | ④ Premortem |
| [holding_discipline.md](references/holding_discipline.md) | Entry / Holding / Exit 规则 + Catalyst Calendar | ⑥ |
| [supply_chain_alpha.md](references/supply_chain_alpha.md) | 从财报挖产业链 alpha（引用手册第 12 章） | ② Scanner 扩展 |
| [axioms.md](references/axioms.md) | 4 公理 + 归零检查（成长股版） | 隐式贯穿全程 |
| [data_discipline.md](references/data_discipline.md) | 数据纪律（继承） | ③ 前置 |
| [question_chain.md](references/question_chain.md) | 问题链可见性（继承） | 输出贯穿 |
| [premortem_agent.md](references/premortem_agent.md) | Subagent system prompt（继承 · v6.0 永远启动） | ④ |
| [CHANGELOG.md](references/CHANGELOG.md) | 版本历史 | — |

---

## 与通用 stock-fundamental-team-skill 的关系

- **独立并存**：通用 skill 服务价值 / 周期 / 反转 / 宏观；v6.0 专注成长股
- **TRIGGER 分流**：标的符合 A/B 分类 + 用户 "长期 / alpha / 重仓" 关键词 → v6.0 优先
- **冲突仲裁**：v6.0 TRIGGER 更精确 → 胜出
- **共享**：Trading Journal + Learning Loop 与通用 skill 共用（memory path 不变）

---

## 工程防御（继承，不变）

- `~/.claude/hooks/check-stock-analysis.sh` — 股票分析自动注入数据纪律提醒
- `~/.claude/hooks/audit-output.sh` — 输出前审计，含数字但没调数据工具 → 警告
- `~/.claude/CLAUDE.md` — 全局元规则（诚实 vs 流畅性）

---

## 一句话

**v6.0 = Alpha Engine（进攻）+ 三闸门（防御）+ Holding Discipline（拿住）+ 禁用清单（硬锁）**。

哲学：**alpha 来自"敢下对的注"，不是"不下错的注"**。避开所有错的代价是错过所有对的。
