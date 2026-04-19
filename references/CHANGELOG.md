# CHANGELOG

## v6.0.0 · 2026-04-20 · Initial Release

### Motivation

从通用 stock-fundamental-team-skill v5.1.1 分离出成长股专用 skill。

**触发 case（两个真实失败）**：
- **AEHR $44 漏抓**：通用 skill 看到 edge（backlog +80%）但 sizing 退缩到 2% 试探 → 即使 5x 也只赚 10%
- **AGX 5x 错过**：TTM P/E 52 anchor 压制 forward 演绎 → 根本没进场

**根因**：通用 skill 要兼顾价值股/周期股/困境反转，对成长股的特殊规律（TTM 无意义、forward 主导、S 曲线、单位经济）不够狠。防御性规则叠到成长股场景 = 抓不到 home run。

**哲学转变**：v5.1.1 是"不犯错 skill"，v6.0 是"**敢下对的注 skill**"。

---

### 核心架构

**Alpha Engine（进攻）+ 三闸门（防御）+ Holding Discipline（拿住）**：

1. **A/B 分类闸门**（[growth_taxonomy.md](growth_taxonomy.md)）
   - A 类：GAAP 盈利 + 毛利 ≥ 50% + 增速 ≥ 20%
   - B 类：亏损或毛利未稳定，但有盈利路径（≤ 3 年）
   - 伪成长（毛利 < 30% 且亏损）→ 拒绝分析

2. **Alpha Engine**（[alpha_engine.md](alpha_engine.md)）
   - Inflection Scanner：5 个反问（bookings / 毛利 / NRR / 指引 / 内部人）
   - Variant Identifier：共识 vs 我的演绎，差值 ≥ 50% = home run 种子
   - Asymmetric Bet Calculator：upside / drawdown ≥ 5:1
   - **Sizing Courage Lock**：硬规则表格（违反 = 直接错）

3. **Forward 演绎链**（[deduction_templates.md](deduction_templates.md)）
   - A 类句式：增速 × 增量 op margin → forward EPS → forward P/E
   - B 类句式：TAM × 渗透 → peak revenue；单位经济 → mature FCF；runway
   - 禁用 TTM 作主估值

4. **Premortem subagent**（[premortem_agent.md](premortem_agent.md)）
   - v6.0 **永远启动**（不再按仓位分级）
   - 成长股故事脆弱 + confirmation bias 代价大

5. **Failure Modes Library**（[failure_modes_library.md](failure_modes_library.md)）
   - A 类必答 3 条（deceleration / 毛利下行 / ROIC 下降）
   - B 类必答 4 条（单位经济 / 资本市场 / S 曲线 / lead customer）
   - 隐藏依赖清单（≥ 1 个必挖）

6. **Holding Discipline**（[holding_discipline.md](holding_discipline.md)）
   - Catalyst-driven Entry
   - Drawdown ≥ 30% 强制 re-run
   - 止盈反定义（增速 deceleration + forward P/E > 同业 2σ 双触发）
   - 禁用"回本就卖 / 跌 10% 止损 / 财报避险 / 看均线卖"

7. **Supply Chain Alpha**（[supply_chain_alpha.md](supply_chain_alpha.md)）
   - 从龙头财报挖 5 方向（上下同衍替）产业链 alpha
   - 引用美股深度手册第 12 章

---

### 禁用清单（硬锁，非建议）

1. ❌ TTM P/E / P/S 作主估值（可参考，不得下调入场价 > 10%）
2. ❌ "52 周高点 × 0.5" 作入场 anchor
3. ❌ 未盈利公司"历史平均倍数"
4. ❌ 2% 试探仓（除非归零 > 20%）
5. ❌ bookings 线性外推（必须拆 ASP × 数量 × 周期）
6. ❌ TAM × 渗透率 作仓位 > 5% 的主理由
7. ❌ "基于训练数据"代替拉数据

---

### 继承自 v5.1.1

**4 个文件原样或微调继承**：
- `data_discipline.md`：数据纪律规则（通用）
- `question_chain.md`：问题链可见性硬格式锁（通用）
- `premortem_agent.md`：subagent system prompt（微调：v6.0 永远启动）
- `axioms.md`：4 公理（成长股版，公理 1 强制 forward-only）

**继承自 memory 的硬规则**：
- `feedback_supercycle_forward_anchor.md` v2：TTM 禁用为主锚
- `feedback_position_sizing_courage.md`：预期差强 + 归零低 → 首批 ≥ 5%
- AEHR / AGX counterfactual 作为 regression test benchmark

---

### v5.1.1 砍掉（不继承）的内容

- `pattern_library.md` — 通用 pattern，v6.0 溶进 failure_modes_library
- `mental_models.md` — 溶进 failure_modes_library
- `toolkit.md` — 凯利嵌入 alpha_engine，catalyst 嵌入 holding_discipline
- `report_template.md` — 砍，模板化是 gaming 温床
- `alpha_discipline.md` — 被 v5.2 回退的失败尝试（格式锁被 gaming）
  - v6.0 的 alpha_engine.md 吸取教训：**用反问而非填空**
- `trading_journal.md` — 留在原 skill，v6.0 共享
- `learning_loop.md` — 留在原 skill，v6.0 共享
- `premortem.md` — 合并进 premortem_agent.md（永远启动就不需要内嵌版）

---

### 验收标准（Regression Tests）

v6.0 必须在两个已知 counterfactual 上胜过 v5.1.1：

**AEHR 回测**（2024 早期，$17-44 区间）：
- ✅ A/B 分类：B 类向 A 类过渡
- ✅ Alpha Engine Inflection：识别 bookings 加速
- ✅ Sizing Courage Lock：建议首批 ≥ 5%（不是 2% 试探）
- ✅ 入场价：≤ $44

**AGX 回测**（2025-02，backlog +75%，TTM P/E 52）：
- ✅ 禁用清单触发：拦住 TTM 锚
- ✅ Forward 演绎：指向 FY26 EPS $6-8
- ✅ 建议"可入场"而非"观望等 $100"

任一不达标 → 架构需重新设计。

---

### 与通用 skill 的关系

- **独立并存**：通用 skill 服务价值 / 周期 / 反转 / 宏观
- **TRIGGER 分流**：标的符合 A/B 分类 + "长期/alpha/重仓" 关键词 → v6.0 优先
- **共享**：Trading Journal + Learning Loop + memory（path 不变）

---

### 一句话

**v6.0 = 从"防错 skill"转为"抓 alpha skill"——Alpha Engine 治进攻、三闸门治防御、Holding Discipline 治长期持有、禁用清单治 AGX/AEHR 两类硬伤。**
