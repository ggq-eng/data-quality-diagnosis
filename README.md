# data-quality-diagnosis

> 来源分类：**原创/AI打磨** ｜ 导出批次：published

数据质量诊断与清洗 Skill。适用于 CSV/Excel 数据集的缺失值检测、重复记录识别、异常值检测（IQR 方法）、互斥分类、质量评分与清洗修复。触发词：数据质量、数据清洗、缺失值、异常值、去重、脏数据、数据诊断、数据治理。本 skill 坚持"纯诊断、零注入"原则——只检测数据中真实存在的质量问题，不人为注入假问题。

## 安装

把本文件夹整体复制到 WorkBuddy 技能目录：

```bash
cp -r . ~/.workbuddy/skills/data-quality-diagnosis        # 用户级
# 或
cp -r . <项目>/.workbuddy/skills/data-quality-diagnosis   # 项目级
```

重启/刷新 WorkBuddy 后即可在对话中触发。

## 说明

- 本技能从本地 WorkBuddy 环境导出，**所有真实密钥已脱敏为占位符**，使用前请配置你自己的 API Key。
- 若来自技能市场（文件夹名以 `__skillhub` 结尾），版权归原作者，请遵守其许可证。
