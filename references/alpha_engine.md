# Alpha Engine · 进攻模块

> v6.0 核心文件。这是"抓 home run"的肌肉。三个扫描器 + 一个勇气锁。
> **设计原则**：扫描器写成"反问"而非"填空模板"——v5.2 alpha_discipline.md 被 gaming 回退的教训，不允许重蹈。

---

## Alpha 公式（操作化）

**Alpha = Edge × Size × Holding × Frequency**

散户在成长股上的失败几乎全在 **Size 和 Holding**，不在 Edge：
- AEHR：Edge 看到了（backlog +80%），Size 退缩 2% 试探 → 5x 只赚 10%
- AGX：Edge 看到了（超级周期），Holding 未开启（没进场）→ 0 收益

v6.0 Alpha Engine 专门**治 Size 和 Holding 的病**，不是教 Edge（Edge 靠思考 3 问 + 演绎链）。

---

## §1 Inflection Scanner · 拐点扫描器

**目的**：在共识认识到之前，找到基本面**加速**的早期信号。

不是"填空信号表"——是**反问清单**。每个反问必须有答案（或诚实的"没查到"），不能跳过。

### 反问 1：bookings 是不是在加速？

- 最近 2 季度 bookings YoY = ?
- 加速还是减速？（Q-1 = 20%，Q = 50% → 加速）
- 加速原因拆到"数量 × 单价 × 周期"了吗？
- 加速是真需求还是"一次性大单" / "泵价"？——找 ≥ 2 个独立证据
- **Gaming 防御**：填一个漂亮的数字但没问"加速原因"——自我识别 = 思考未到位

### 反问 2：毛利率是不是在扩张？

- 环比（QoQ）毛利率方向 = ?
- 扩张原因：规模经济 / 产品组合升级 / 议价权提升？
- ⚠️ 警惕"暂时性补贴 / 一次性税务优惠"导致的虚假扩张
- operating leverage 已经启动了吗？（增量 op margin > 现有 op margin）

### 反问 3：NRR / 客户集中度在改善吗？（SaaS / 软件）

- NRR > 120% 吗？如果 < 100% → 产品粘性存疑
- 前 10 大客户占比变化？降低 = 客户分散，健康；升高 = 集中风险
- 新客户签约节奏（每季度新 logo 数 + 平均单价）

### 反问 4：指引在被多次上调吗？

- 过去 4 个季度，管理层上调 / 下调 / 维持指引次数？
- 上调幅度是否逐季扩大？（每季 +5% → +10% → +20% = 管理层越来越信）
- 指引上调后 beat 幅度？（上调后仍 beat → 管理层保守，真实基本面更强）

### 反问 5：内部人行为 / 机构持仓？

- Form 4：最近 6 月内部人净买入 / 净卖出？
- 13F：上季度新进机构 / 增持机构 vs 减持？
- Short Interest 方向（上升 = 反方弹药，也可能是 squeeze 燃料）

### Inflection Scanner 输出格式

分析中显式输出：

```
🔥 Inflection Scanner

1. Bookings 加速：[答案 + 数据 trace / ⚠️ 没查到]
2. 毛利率扩张：[答案 + 数据 trace / ⚠️ 没查到]
3. NRR / 客户集中：[答案 + 数据 trace / ⚠️ 不适用]
4. 指引上调节奏：[答案 + 数据 trace / ⚠️ 没查到]
5. 内部人 / 机构：[答案 + 数据 trace / ⚠️ 没查到]

拐点强度评分（主观）：A / B / C
  A = ≥ 3 个反问给出明确加速信号，且 ≥ 1 个 A 级证据
  B = 2-3 个信号，证据 B 级
  C = ≤ 1 个信号或多数 "没查到"
```

---

## §2 Variant Identifier · 预期差识别

**目的**：量化"我的演绎 vs 市场共识"的 gap。gap 越大，alpha 越大。

### 反问 1：市场在定价什么增速？

- 当前 forward P/E × 同业历史关系 → 反推隐含的 forward EPS 增速
- 例：current price $130 / forward EPS $6 = forward P/E 22x
  - 若同业 "Rule of 40 成长股" 平均 forward P/E 20x → 市场定价 "正常成长"
  - 若同业 "超级周期成长股" 平均 forward P/E 30x → 市场定价 "低于超级周期预期"
- 卖方共识的 FY+1 / FY+2 EPS 估计 = 什么增速？

### 反问 2：我的 forward 演绎给出什么增速？

- 来自 [deduction_templates.md](deduction_templates.md) 句式 A-1 / B-1 的结果
- 必须能 trace 到 "前提 + 前提 → 必然结论"
- 不允许"感觉 +50%"——必须拆到原子层

### 反问 3：差值 ≥ 50% 吗？

```
我的演绎增速 X%
共识增速 Y%
差值 = (X - Y) / Y

差值 < 20% → 预期差小，仓位 ≤ 3%
差值 20-50% → 中等预期差，仓位 3-5%
差值 ≥ 50% → 大预期差，home run 种子，可考虑 ≥ 5%
差值 ≥ 100% → 极端预期差，必须 double-check 演绎（错概率高）
```

### 反问 4：预期差的来源是什么？

- **信息优势**：我看到了 filing 原文 / 现场调研 / 专家访谈，共识没看到
- **解读优势**：共识做了 linear 外推，我做了第一性演绎
- **行为优势**：共识因为 short-term 指引没到而 panic，我能拿住
- **时间优势**：共识只看 FY+1，我看 3 年
- **如果 4 个都说不出 → 预期差可能是幻觉**，降级处理

### Variant Identifier 输出格式

```
📊 Variant Identifier

共识定价的增速：[Y%，来源：卖方共识 / forward P/E 反推]
我的演绎增速：[X%，来源：deduction_templates.md 句式 X-1]
差值：[(X-Y)/Y = Z%]
预期差来源：[信息 / 解读 / 行为 / 时间，选 ≥ 1 个并解释]
预期差强度：[A/B/C]
  A = 差值 ≥ 50% + ≥ 2 个来源 + 演绎原子层清晰
  B = 差值 20-50% + ≥ 1 个来源
  C = 差值 < 20% 或来源说不清
```

---

## §3 Asymmetric Bet Calculator · 非对称押注

**目的**：衡量 upside/downside 的不对称度，只押非对称的赌注。

### 计算公式

```
P_success × upside_multiple − P_zero × 1.0 = 期望收益率

P_success：演绎成立的主观概率（基于演绎强度 + 证据等级）
upside_multiple：3 年达到合理估值的倍数（如 3x / 5x）
P_zero：归零概率（来自 axioms.md 归零检查）
```

### 判断规则

```
upside_multiple / max_drawdown ≥ 5:1 → 值得重仓
  （max_drawdown = 最坏情况下从入场价的回撤幅度，而非 P_zero）

P_success × upside > 3 × P_zero × 1.0 → 期望值正且有安全边际
  例：P_success 60% × 3x = 1.8；P_zero 5% × 1 = 0.05；比值 36:1 = 非常好

如果 P_zero > 10% → 即使 upside 10x，仓位 ≤ 5%（探索性）
  理由：全损概率 > 10% 时，大仓位 = 赌场逻辑，不是投资
```

### 输出格式

```
⚖️ Asymmetric Bet Calculator

P_success（演绎成立概率）：[X%]
Upside multiple（3 年 target / 当前价）：[Yx]
Max drawdown（最坏情况回撤）：[Z%]
P_zero（归零概率）：[W%]

Upside / Drawdown 比值：[Y / Z =  N:1]
期望收益率：X × (Y-1) − W × 1.0 = [数字]

结论：[值得重仓 / 标准仓 / 探索仓 / 拒绝]
```

---

## §4 Sizing Courage Lock · 仓位勇气硬锁

**目的**：v6.0 最重要的模块。AEHR $44 漏抓、AGX 5x 错过都输在这——**即使 edge 看到了，sizing 不到位，alpha 也落不下来**。

### 硬规则表格（违反 = 直接错，不允许"习惯性谨慎"的偷懒）

| 预期差强度 | 归零概率 | 空间（upside） | 首批仓位（硬规则）|
|---------|---------|-----------|--------------|
| A 级 | < 5% | ≥ 5x | **8-12%** |
| A 级 | < 10% | ≥ 3x | **5-8%** |
| B 级 | < 10% | ≥ 3x | **3-5%** |
| B 级 | 10-20% | ≥ 3x | **2-3%**（探索级）|
| C 级 | 任意 | 任意 | **不下注**（等信号清晰）|
| 任意 | > 20% | 任意 | **不下注**（归零风险过高）|

### 禁用清单

1. ❌ **2% 试探仓**：除非归零概率 > 20%，否则禁用
   - 理由：AEHR 教训 — 演绎强 + 归零低的情况下 2% = 放弃 Power Law
   - 例外：归零概率 20-30% 的探索型 ticker，可 2% 探索
2. ❌ **"等回调再买"**：如果 Inflection 已确认 + 预期差 A 级 + 归零低 → 当下买
   - AGX 教训：等回调 = 错过 5x
3. ❌ **"按技术面分批"**：Catalyst-driven，不是价格 anchor driven
   - 技术面（趋势线、均线）仅影响 ±20-30% 时机微调，不反转 sizing

### 加仓触发器（二次 inflection）

首批建仓后，以下任一出现 → 可加仓至目标仓位：
1. 下季度财报 bookings / 增速 / 毛利 再加速
2. 管理层指引再上调
3. 大客户签约 / 产品发布 / 监管批准
4. 股价 drawdown ≥ 30% 但演绎仍成立（抄底加仓）

### 输出格式

```
🎯 Sizing Courage Lock

预期差强度：[A/B/C]
归零概率：[X%]
Upside multiple：[Yx]

查表首批仓位：[N-M%]
我的判断：[具体 N%，理由]

加仓触发器（列出 2-3 个具体事件 + 日期）：
1. [事件 + 预计日期]
2. [事件 + 预计日期]

❌ 禁用确认：
- 没有使用 2% 试探（除非归零 > 20%）
- 没有"等回调"（catalyst-driven）
- 没有被 TTM 锚压制
```

---

## §5 Alpha Engine 总输出骨架

分析中必须有这个 section（紧跟 "📊 数据获取摘要" 之后）：

```
## 🔥 Alpha Engine 扫描

### Inflection Scanner
[5 个反问的答案]
拐点强度：[A/B/C]

### Variant Identifier
[共识 vs 我的演绎]
预期差强度：[A/B/C]
预期差来源：[...]

### Asymmetric Bet Calculator
[P_success × upside − P_zero]
比值 + 期望值

### Sizing Courage Lock
查表 + 首批仓位 + 加仓触发器
```

---

## 一句话

**Alpha Engine 把"看到 edge → 下对注"的链条，从软性建议变成硬规则**。散户成长股失败的 80% 在 Sizing 和 Holding，不在 Edge——v6.0 专治这两个病。Gaming 防御靠"反问而非填空"，AEHR/AGX 两个 case 作为真实 benchmark。
