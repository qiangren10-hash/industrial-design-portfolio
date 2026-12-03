# industrial-design-portfolio

工业设计 / 产品设计作品集的**评审诊断**与**从零搭建**指导 Skill。默认侧重求职大厂：落地性、工程细节、岗位匹配与成果数据；也可迁移到保研复试、留学、学科竞赛场景。

## 两种模式

- **评审模式**：读入已有 PPT/PDF/图片作品集，按清单核对流程完整性、调研证据、工程落地、迭代过程、实物证据、成果收尾等，输出整体判断 + 优点（带依据）+ 缺口补页清单。
- **搭建模式**：从定位选材、单项目 9 步叙事线、版面规范、证据清单到交付规格，输出项目规划与逐页大纲；确认后再生成成稿。

## 目录结构

```
industrial-design-portfolio/
├── SKILL.md                          # 主入口：模式判定 + 两条流程 + 产出规则
├── scripts/
│   └── extract_pptx.py               # 提取 .pptx 每页文本/图片数/媒体体积（纯标准库）
└── references/
    ├── review-checklist.md           # 评审维度、缺口诊断、大厂关注点、输出格式
    ├── portfolio-structure.md        # 选材、9 步叙事线、版面规范、证据清单、交付核对表
    └── schools-and-cases.md          # 国内外院校/平台链接、评审标准、案例拆解方法
```

## 脚本用法

```bash
python scripts/extract_pptx.py <file.pptx>            # 可读文本报告
python scripts/extract_pptx.py <file.pptx> --json     # 结构化 JSON
```

纯 Python 标准库实现，无需安装 python-pptx。

## 核心原则

- 默认先出文字诊断 / 规划 / 清单，不擅自生成文件或图片；
- 团队项目标明个人贡献；网图、AI 图不作为自有产出；
- 数据与结论需可追溯；PDF 网申通常 ≤20MB，前 6 页讲清核心论点。
