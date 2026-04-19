# Supply Chain Alpha · 产业链挖掘

> **Alpha Engine 的扩展模块**。成长股的 home run 很多不在主角，在配角——从一家龙头的财报 / 指引，挖出整条产业链的二级 / 三级受益者。
> 核心资源：`/Users/shadowell/Documents/Claude/Projects/us-stock/美股市场深度手册.md` 第 12 章（详细 playbook + 案例）。本文是 skill 级激活指引。

---

## 为什么这是散户的 alpha 来源

**机构做不到，散户能做到的 4 个优势之一**（见 SKILL.md）：

- 大基金研究部门分工细：半导体组看 NVDA，不看 COHR / FN / LITE
- 散户单枪匹马 → 可以从 NVDA 指引倒推光模块，再倒推薄膜铌酸锂
- 时间错位：TSM 月报 → fabless → IC design → 材料设备，信号 cascade 有 3-6 个月延迟
- **信号已公开，但需要"主动联想 + 演绎"才能 trade**——这正是 v6.0 skill 的强项

---

## 核心原则（来自手册 12.0）

1. **Capex = Revenue**：上游的 capex 就是下游的 revenue（NVDA capex → TSM 先进制程 revenue）
2. **Inventory = 订单压力**：库存上升 / 下降 = 对上游订单的直接信号
3. **双向推理**：龙头好 → 上游好 / 龙头的客户好 → 龙头好 / 龙头的竞争对手好 → 龙头警讯
4. **时间差是 alpha**：信号顺链传导有 1-6 月延迟，早入场者吃最大涨幅

---

## 产业链 5 方向地图（挖掘起点）

给定一家龙头公司，必须扫描的 5 个方向：

### 1. 上游（Upstream）— 供应商

- 原材料（芯片 → 晶圆 / 化工品 / 稀土）
- 设备（晶圆厂 → 光刻机 / 沉积设备 / 测试设备）
- 零部件（电动车 → 电池 / 电机 / 电控）

**反问**：这家龙头的 capex / COGS 里，主要花在谁身上？那家供应商是否上市？

### 2. 下游（Downstream）— 客户

- 客户的客户 = 终端需求
- 客户的 capex 计划 = 龙头未来 revenue
- 客户的库存 = 龙头未来订单

**反问**：这家龙头的前 5 大客户是谁？他们自己的业绩 / 指引如何？

### 3. 同行（Peers）— 竞争对手

- 同行的增速 / 毛利率 / 份额变化
- 同行的 capex 与龙头是否同步？（同步 = 行业向好；背离 = 需要解释）

### 4. 衍生（Derivatives）— 生态受益

- 基础设施：AI → 数据中心 → 电力 → 电网 → 输变电设备
- 平台效应：iPhone → App 开发者 / 支付 / 广告
- 生态工具：EV → 充电桩 / 二手车 / 保险

### 5. 替代（Substitutes）— 反方弹药

- 技术替代：Intel → AMD → NVDA → ASIC (AVGO/Marvell)
- 业务模式替代：传统零售 → 电商 → Shopify DTC → 社交电商
- 注意：替代有时间维度，5 年替代不等于 1 年替代

---

## 三种信号类型（来自手册 12.2）

### 1. 管理层显性信号（最直接）

- 电话会议中点名客户 / 供应商
- 订单公告 / 大合同公告
- 投资者日披露 supply chain dependency

### 2. 财报数据隐性信号

- 应收账款集中度（10-K 披露前 3 客户占比）
- 存货周转率变化 → 对上游订单信号
- Capex 方向（扩哪个产线 / 扩哪个地区）

### 3. 行业内相对信号

- 行业 peer 的同步或背离
- 同一供应商 给多家龙头供货，哪家拿得多？（share gain）

---

## 时间序列表（来自手册 12.3 · 关键 Alpha 时差）

| 信号源 | 滞后时间 | 受影响标的 |
|------|------|---------|
| TSM 月度收入 | 1-3 个月 | fabless IC 设计公司（NVDA / AMD / AVGO / QCOM）|
| FDX / UPS 季报 | 2-4 个月 | 零售 / 电商 / 物流 |
| MSFT Azure 增速 | 1-2 季度 | NVDA 数据中心 / Arista / 光模块（COHR / FN / LITE）|
| NVDA 指引 | 1-2 季度 | HBM（Micron / SK Hynix）/ CoWoS 封装 / 光模块 |
| AAPL 供应商列表更新 | 1 季度 | 立讯 / GoerTek / Luxshare / 玻璃盖板 |
| Hyperscaler capex | 2-3 季度 | 光模块 / 电力 / 水冷 / EPC 承包商（AGX）|

**Alpha 关键**：信号公开后，市场定价有 3-12 个月窗口——早行动 = 拿最大涨幅。

---

## 6 个经典案例（手册 12.4 精选 2 个到 skill，其余看手册原文）

### 案例 1：AI 算力链 · NVDA 为中心

```
NVDA 数据中心收入爆炸
   ↓ 上游
HBM 需求 → Micron / SK Hynix / Samsung
CoWoS 封装 → TSM 先进封装
光模块 → COHR / FN / LITE（400G → 800G → 1.6T 迭代）
薄膜铌酸锂 → Lumentum / Coherent（TFLN 技术路线）
   ↓ 衍生
数据中心电力 → Vertiv / Eaton
EPC 承包商 → AGX / 同行
冷却 → Sola、Johnson Controls
电网输变电 → Eaton / Hubbell / GE Vernova
```

### 案例 2：苹果产业链 · 结构性变迁

```
iPhone 销量周期 → 立讯 / Luxshare / Foxconn
Vision Pro / AR → Microlens / TSMC 封装
M 系列芯片 → TSMC N3
汽车（如果做）→ 电池 / 驱动 / 域控（仍 TBD）
```

---

## 5 个陷阱（手册 12.7）

1. **直接外推陷阱**：龙头增长 20% ≠ 上游所有人都增长 20%（share 分配）
2. **时间差陷阱**：立即买 vs 等传导完成——错过 3 个月容易错过 50% 涨幅
3. **链条过长陷阱**：从 NVDA → 光模块 → 薄膜铌酸锂 → 某个材料公司——越下游越稀释
4. **互补 vs 替代混淆**：5G 手机 → 天线供应商（互补 + 利好）vs 光纤 →（5G 替代部分 = 利空）
5. **集中度风险**：单一龙头 >40% 收入占比 → 龙头砍单就是归零（AEHR 的 TSM 就是这个）

---

## Alpha 挖掘 Playbook（6 步，手册 12.6）

```
Step 1：确定起点龙头（A 级信号标的）
Step 2：5 方向扫描（上/下/同/衍生/替代）
Step 3：信号类型识别（显性/隐性/相对）
Step 4：每个潜在受益标的跑 A/B 分类 + forward 演绎（走 SKILL.md 主流程）
Step 5：计算 alpha 时差（买入时点）
Step 6：按演绎强度 sizing（Alpha Engine §4 勇气锁）
```

---

## 本 skill 如何激活此模块

当分析触发 Inflection Scanner（alpha_engine.md §1）找到强加速信号 → 必须问：

> "这家的加速，意味着它的上游 / 下游 / 衍生 / 同行会发生什么？"

这是 ② Alpha Engine Scanner 的扩展问题。答案可能指向更好的 alpha 标的（龙头已 priced in，但配角还没 priced in）。

---

## 一句话

**产业链 alpha 是散户的 structural edge——机构研究分工 + 时间差 + 公开但需联想的信号**。从一家龙头财报挖 5 方向、3 类信号、按时差下手。具体 playbook 见手册第 12 章。
