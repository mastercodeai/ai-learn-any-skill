# ai-learn-any-skill

> 让 AI 帮你学会任何知识/技能的 5 步闭环系统

基于学习科学的经典方法论，把「想学」到「学会再用」的全流程自动化。

## 核心框架

```
计划 → 输入 → 加工 → 输出 → 复习
SMART   SQ3R   费曼   MVP    KISS
```

| 步骤 | 方法论 | 做什么 |
|------|--------|--------|
| **1. 计划与目标** | SMART + 元认知 + 艾宾浩斯 | 为什么要学？定目标、排计划、嵌入复习节点 |
| **2. 输入与理解** | SQ3R 阅读法 | 调查→提问→阅读→复述→复习，30 分钟抓住核心框架 |
| **3. 加工与内化** | 项目式学习 + 费曼检验 | 做一个小项目 + 用大白话解释 = 真正学会 |
| **4. 输出与应用** | 实战进阶 + MVP 验证 | 贴近真实场景的进阶任务，做成可展示的作品 |
| **5. 复习与反思** | KISS 复盘法 | Keep-Improve-Start-Stop，下一轮更高效 |

## 使用方式

### 安装

```bash
# Claude Code
npx skills add mastercodeai/ai-learn-any-skill

# 或手动安装
git clone https://github.com/mastercodeai/ai-learn-any-skill.git
cp -r ai-learn-any-skill ~/.claude/skills/  # 或 ~/.codex/skills/
```

### 调用

```
/ai-learn-any-skill 帮我学 Python
/ai-learn-any-skill 我想从零学英语口语
/ai-learn-any-skill 制定一个 3 个月的 React 学习计划
/ai-learn-any-skill 这个东西我学不会怎么办
```

## 学习科学参考

| 方法论 | 来源 | 核心原理 |
|--------|------|---------|
| SMART 目标 | George Doran (1981) | 目标必须具体、可衡量、可实现、相关、有时限 |
| SQ3R 阅读法 | Francis Robinson (1946) | 调查→提问→阅读→复述→复习，提升阅读理解 30%+ |
| 费曼学习法 | Richard Feynman | 用大白话解释 = 真正理解；说不清 = 没学会 |
| 艾宾浩斯遗忘曲线 | Hermann Ebbinghaus (1885) | 1天忘 70%，需在 1/2/4/7/15/30 天复习 |
| KISS 复盘法 | 美国海军 | Keep-Improve-Start-Stop 四维复盘 |
| 项目式学习 | John Dewey (1938) | 做中学 > 听中学；真实任务 > 理论练习 |
| 认知负荷理论 | John Sweller (1988) | 工作记忆有限，每次只学一个核心概念 |

## 适合谁用

- 想学新技能但不知道从哪开始的人
- 学了很多但用不上的人
- 学了就忘、需要科学复习方法的人
- 想把知识变成可展示作品的人

## License

MIT
