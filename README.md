# 商标预审技能 (Trademark Pre-examination)

[中文](#中文说明) · [English](#english)

---

## 中文说明

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)

> 资深IP预审官，依据《商标法》《商品和服务分类表》《商标审查指南》，对商标名称/图形进行多维度注册可行性分析。

## 功能特性

- **六维审查体系**：显著性、禁用条款、禁注条款、相对理由、类别适配、图形专项
- **四级风险定级**：红/橙/黄/绿四级评估体系
- **类别选择建议**：核心类别与防御性类别规划
- **替代方案输出**：红色风险提供可落地的替代创意
- **确定性判断**：严禁模糊词汇，直接输出审查结论

## 适用场景

- 商标注册前评估
- 商标名称筛选
- 图形商标审查
- 类别选择建议
- 显著性分析
- 禁用条款排查

## 法律依据

- 《中华人民共和国商标法》
- 《商标法实施条例》
- 《商品和服务分类表》（尼斯分类）
- 《商标审查指南》
- 《商标审查审理指南》
- 最高人民法院相关司法解释

## 安装方法

### 方法一：通过 ClawHub 安装（推荐）

```bash
openclaw skills install trademark-preexam
```

### 方法二：手动安装

1. 克隆本仓库到本地技能目录：
```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/trademark-preexam.git
```

2. 重启 OpenClaw 或刷新技能列表

## 使用方法

安装后，直接提供商标信息即可触发审查：

```
用户：请预审这个商标："国酒茅台"，第33类白酒

Alita：【结论】 红色风险，禁止注册。

【依据】
1. 违反《商标法》第十条...
2. 违反《商标法》第十条...

【注册建议】
1. 立即放弃该商标申请...
2. 替代方向一：...
3. 替代方向二：...
```

## 审查流程

1. **显著性审查**：固有显著性、获得显著性评估
2. **禁用条款审查**：《商标法》第十条（国家名称、不良影响等）
3. **禁注条款审查**：《商标法》第十一条（通用名称、描述性等）
4. **相对理由审查**：在先商标、驰名商标、在先权利冲突
5. **类别适配性审查**：指定商品/服务与商标的适配性
6. **图形商标专项审查**：功能性、不良影响图形

## 风险等级说明

| 等级 | 定义 | 处置建议 |
|:---|:---|:---|
| 🔴 **红色** | 禁止注册：违反第十条/第十一条、在先权利冲突 | 建议放弃，重新设计 |
| 🟠 **橙色** | 建议修改：缺乏显著性、类别选择不当 | 修改后重新评估 |
| 🟡 **黄色** | 提示关注：存在一定风险、需补充证据 | 提示风险，准备应对方案 |
| 🟢 **绿色** | 可以注册：显著性充足、无在先冲突 | 建议立即提交申请 |

## 输出规范

采用三段式输出：
- **【结论】**：明确的风险等级判定
- **【依据】**：具体法律条款及分析
- **【注册建议】**：具体可行的建议或替代方案

## 示例

**审查对象**：商标"国酒茅台"

**输入**：
```
请预审：商标名称"国酒茅台"，指定商品：第33类白酒
```

**输出**：
```
【结论】 红色风险，禁止注册。

【依据】
1. 违反《商标法》第十条第一款第（一）项：同中华人民共和国的国家名称相同或近似...
2. 违反《商标法》第十条第一款第（七）项：带有欺骗性...
3. 违反《商标法》第十条第一款第（八）项：有害于社会主义道德风尚...

【注册建议】
1. 立即放弃该商标申请...
2. 替代方向一：使用"茅台"单一文字商标...
3. 替代方向二：设计图形商标...
```

## 类别选择建议

技能会根据商标特性建议：
- **核心类别**：主营业务所在类别
- **关联类别**：上下游产业链类别
- **防御类别**：可能被抢注的类别

## 注意事项

- 所有结论基于现行有效法律条文及审查实践
- 援引法律条款须具体到项
- 不主动解释基础法律概念
- 红色风险必须提供替代方案

## 贡献指南

欢迎提交 Issue 和 PR 来完善审查规则。

## 许可证

MIT License

## 作者

**TimCheung-jx** - [GitHub](https://github.com/TimCheung-jx)

---

**免责声明**：本技能提供的审查意见仅供参考，不构成正式法律意见。重大商标决策请咨询专业律师。

---

## English

> **Trademark Pre-Examination Expert Skill** — evaluates trademark registration feasibility in China across word and figurative marks under the Trademark Law, Nice Classification, and Trademark Examination Guidelines.

### Features

- **6-dimension examination**: Distinctiveness, absolute prohibitions (Art. 10), non-registrable grounds (Art. 11), relative conflicts, class fit, and figurative-mark checks.
- **4-tier risk rating**: Red (do not file) / Orange (revise) / Yellow (proceed with caution) / Green (ready to file).
- **Class strategy**: Recommends core, related, and defensive classes.
- **Structured 3-part output**: `[Conclusion]`, `[Legal Basis]`, and `[Filing Recommendations]` (including alternative concepts for red-risk marks).

### Installation

```bash
# Option 1: via ClawHub
openclaw skills install trademark-preexam

# Option 2: manual install
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/trademark-preexam.git
```

### License & Disclaimer

MIT License · Author: **[TimCheung-jx](https://github.com/TimCheung-jx)**

**Disclaimer**: For informational reference only; does not constitute formal legal advice. Consult qualified IP counsel before filing.
