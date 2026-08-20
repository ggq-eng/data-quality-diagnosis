# data-quality-diagnosis

> **分类**：原创 / AI 打磨 ｜ **文件数**：5 ｜ **仓库目录**：`data-quality-diagnosis`

## 📌 简介

数据质量诊断与清洗 Skill。适用于 CSV/Excel 数据集的缺失值检测、重复记录识别、异常值检测（IQR 方法）、互斥分类、质量评分与清洗修复。触发词：数据质量、数据清洗、缺失值、异常值、去重、脏数据、数据诊断、数据治理。本 skill 坚持"纯诊断、零注入"原则——只检测数据中真实存在的质量问题，不人为注入假问题。

## 🎯 适用场景

当您有以下需求时可使用本技能（触发词）：数据质量、数据清洗、缺失值、异常值、去重、脏数据、数据诊断、数据治理。本 skill 坚持"纯诊断、零注入"原则——只检测数据中真实存在的质量问题，不人为注入假问题。

## 📂 目录结构

```text
  - .gitignore
  - LICENSE
  - README.md
  - SKILL.md
  - **references/**
    - implementation-reference.js
```

## 🚀 安装方法

将本文件夹整体复制到 WorkBuddy 的技能目录即可启用：

```bash
# 用户级（推荐）
cp -r . ~/.workbuddy/skills/data-quality-diagnosis

# 或项目级
cp -r . <你的项目>/.workbuddy/skills/data-quality-diagnosis
```

复制完成后，**重启或刷新 WorkBuddy**，即可在对话中用自然语言触发该技能。

## ⚙️ 配置说明

本技能开箱即用，**无需额外配置**。若涉及外部 API 调用，请在使用时按需提供您自己的密钥（不要提交到公开仓库）。

## 📖 使用说明（完整规范）

> 以下为该技能的完整说明，涵盖核心能力、工作流程与关键规则，帮助您全面了解其运作方式。

## Overview

对 CSV / Excel 数据集执行三阶段质量诊断（缺失值 → 重复记录 → 异常值），生成互斥分类的质量报告，并提供智能清洗方案。核心原则：**纯诊断，零注入** — 只报告数据中真实存在的质量问题，不人为构造假问题。

## 适用场景

- 用户上传 Excel/CSV 文件并要求"检查数据质量"、"数据是否干净"
- 需要对数据集做缺失值、重复行、异常值的全量诊断
- 需要生成带图表的可视化质量报告（饼图/柱状图）
- 需要智能填补缺失值（如根据客户历史记录推断区域）
- 质量管理看板（Dashboard）的数据层实现

## 核心工作流

### Step 1: 数据加载与深拷贝

从数据源读取原始数据后，**必须深拷贝**以防止污染源数据：

```javascript
const data = RAW_DATA.map(d => ({...d}));
```

### Step 2: 缺失值检测

遍历所有行，针对目标字段（如 `region`）检查是否为 `null`：

```javascript
for(let i = 0; i < N; i++){
  if(data[i].region === null){
    data[i]._missingRegion = true;
  }
}
```

**关键原则**：只标记真实 null，不做缺失值注入。缺失数量即真实数据中的 null 行数。

### Step 3: 重复记录检测

基于组合键（如 `日期|客户|产品`）检测唯一性。使用 `Map` 做高效查找：

```javascript
const seen = new Map();
for(let i = 0; i < N; i++){
  const key = `${row.date}|${row.customer}|${row.prod}`;
  if(seen.has(key)){
    // 标记原始行 + 追加重复行到末尾
  } else {
    seen.set(key, i);
  }
}
```

**关键细节**：
- 首次碰到重复时，标记原始行（`_duplicate = true`）
- 后续重复行**追加**到数组末尾，仅保留 `_duplicate` 标记
- 追加行必须剥离可能继承的 `_missingRegion`、`_outlier` 等标记

### Step 4: 异常值检测（IQR 方法）

对数值字段（如 `revenue`/销售额）使用四分位距法：

```javascript
const sorted = data.filter(d=>d.revenue!=null).map(d=>d.revenue).sort((a,b)=>a-b);
const q1 = sorted[Math.floor(sorted.length * 0.25)];
const q3 = sorted[Math.floor(sorted.length * 0.75)];
const iqr = q3 - q1;
const lower = q1 - 1.5 * iqr;
const upper = q3 + 1.5 * iqr;
// 超出 [lower, upper] 范围的值标记为异常
```

**关键细节**：
- 已标记为缺失的行不应再标记为异常值（互斥）
- 异常值需保留原始值以备恢复：`row._origRevenue = row.revenue`

### Step 5: 互斥分类保障

每行最多归属一类质量问题，优先级：**缺失值 > 重复记录 > 异常值**。

```javascript
for(let i = 0; i < data.length; i++){
  const row = data[i];
  // 缺失和异常重叠 → 擦除异常
  if(row._missingRegion && row._outlier){
    delete row._outlier; delete row._origRevenue;
  }
  // 重复和任何其它重叠 → 擦除其它
  if(row._duplicate && (row._missingRegion||row._outlier)){
    delete row._missingRegion; delete row._outlier; delete row._origRevenue;
  }
}
```

**为什么需要互斥**：在可视化环形图中，每个扇区必须严格互斥，否则同一行数据会被多个扇区重复计数，导致总数虚高。

### Step 6: 统计计数

```javascript
function countIssues(data){
  const missing  = data.filter(d => d._missingRegion).length;
  const dups     = data.filter(d => d._duplicate).length;
  const outliers = data.filter(d => d._outlier).length;
  const total    = data.length;
  const clean    = total - dups;  // 去重后的干净行数
  const totalIssues = missing + dups + outliers; // 互斥后可安全相加
  return { missing, dups, outliers, total, clean, totalIssues, ... };
}
```

### Step 7: 智能清洗

**缺失值填补**：建立"客户 → 最常用区域"映射表，用客户历史记录推断：

```javascript
const custRegion = new Map();
for(const d of rawData){
  if(!d._missingRegion && d.region && d.customer){
    // 统计每个客户在各区域的频次
  }
}
// 取频次最高的区域作为填补值
```

**异常值修正**：用中位数或原始值替换：

```javascript
if(clean._outlier) clean.revenue = clean._origRevenue || clean.revenue;
```

**去重**：直接过滤掉 `_duplicate` 行。

### Step 8: 动态质量评分

从三个维度计算：

| 维度 | 计算公式 |
|------|----------|
| 完整性 | `(1 - 缺失行数 / 非重复行数) × 100` |
| 唯一性 | 重复为 0 则 100，否则 `(1 - 重复行数 / 总行数) × 100` |
| 准确性 | `(1 - 异常行数 / 非重复行数) × 100` |
| 综合评分 | 三维度平均分 |

**不要硬编码评分**（如"72分→98分"），必须基于实时数据动态计算。

## 典型案例

### 案例：185 行销售数据诊断

**输入**：`2026年Q2销售数据.xlsx`（185行，14字段，4行区域缺失）

**诊断流程**：
1. 扫描 region 字段 → 标记 4 行 `_missingRegion`
2. 日期+客户+产品组合键查重 → 标记 0 行 `_duplicate`
3. 对 revenue 做 IQR → 标记 3 行 `_outlier`
4. 互斥检查 → 无重叠行
5. 汇总：`totalIssues = 4 + 0 + 3 = 7`，综合评分 96/100

**清洗结果**：
- 缺失值：按客户历史记录推断区域填补（如"华为"的历史记录多在"华南"）
- 重复：无需处理
- 异常：恢复为原始值

## 可视化输出

建议使用 Chart.js 呈现：
- **环形图**：问题分布（正常/缺失/重复/异常四个扇区）
- **柱状图**：清洗前后三维度评分对比
- **明细表**：问题类型 × 行数 × 占比 × 严重程度 × 处理方式
- **摘要卡片**：总问题数、综合评分、清洗记录数

## 常见陷阱

| 陷阱 | 后果 | 正确做法 |
|------|------|----------|
| `{...data[src]}` 复制时继承标记 | 环形图扇区重叠、计数虚高 | 复制前 `delete` 掉标记字段 |
| 人为注入额外质量问题 | 报告结果偏离真实数据 | **零注入**，只检测真实问题 |
| 硬编码评分 | 数据变化后评分不更新 | 基于实时统计数据动态计算 |
| 离散异常值检测 (3σ) | 销售额非正态分布时误判 | 改用 IQR（分位数鲁棒） |
| 缺失值与异常值重叠 | 一行被计为两种问题 | 互斥保障，优先级 缺失 > 异常 |

## 资源说明

### references/
- `implementation-reference.js` — 完整的前端数据质量诊断实现（基于真实项目的 task-15.html）

### assets/
- 预留，可用于存放模板 HTML 文件或示例数据集

## 💡 命令示例

```bash
### Step 2: 缺失值检测

遍历所有行，针对目标字段（如 `region`）检查是否为 `null`：
```

```bash
**关键原则**：只标记真实 null，不做缺失值注入。缺失数量即真实数据中的 null 行数。

### Step 3: 重复记录检测

基于组合键（如 `日期|客户|产品`）检测唯一性。使用 `Map` 做高效查找：
```

```bash
**关键细节**：
- 首次碰到重复时，标记原始行（`_duplicate = true`）
- 后续重复行**追加**到数组末尾，仅保留 `_duplicate` 标记
- 追加行必须剥离可能继承的 `_missingRegion`、`_outlier` 等标记

### Step 4: 异常值检测（IQR 方法）

对数值字段（如 `revenue`/销售额）使用四分位距法：
```

```bash
**关键细节**：
- 已标记为缺失的行不应再标记为异常值（互斥）
- 异常值需保留原始值以备恢复：`row._origRevenue = row.revenue`

### Step 5: 互斥分类保障

每行最多归属一类质量问题，优先级：**缺失值 > 重复记录 > 异常值**。
```

```bash
**为什么需要互斥**：在可视化环形图中，每个扇区必须严格互斥，否则同一行数据会被多个扇区重复计数，导致总数虚高。

### Step 6: 统计计数
```

```bash
### Step 7: 智能清洗

**缺失值填补**：建立"客户 → 最常用区域"映射表，用客户历史记录推断：
```

```bash
**异常值修正**：用中位数或原始值替换：
```

## ⚠️ 注意事项

- 本技能从本地 WorkBuddy 环境导出，**所有真实密钥 / 凭据 / 个人数据均已脱敏为占位符**，重新使用前请配置您自己的 Key。
- 如为原创技能，可自由使用、修改与再分发；若对外分享请保留作者与来源信息。
- 技能提供的是自动化辅助能力，不替代专业判断；涉及交易、法律、医疗等高风险场景请谨慎并自担风险。

## 📄 许可证

MIT License —— 详见仓库内 `LICENSE` 文件。
