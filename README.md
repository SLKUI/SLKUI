<img width="800" height="800" alt="阿魁元流-统一头像-黑白" src="https://github.com/user-attachments/assets/25f91925-7e1d-4dcc-8193-e5d766c33d38" />
<h1 align="center">元流 · yuanliu</h1>

<p align="center"><em>把一句话需求，做成能上线的业务系统</em></p>

<p align="center">
  <a href="https://github.com/SLKUI/business-system-team"><img src="https://img.shields.io/badge/项目-业务系统构建专家团-2ea44f" alt="项目"></a>
  <a href="https://github.com/SLKUI/business-system-team/releases"><img src="https://img.shields.io/github/v/release/SLKUI/business-system-team?color=blue&label=release" alt="Release"></a>
  <a href="https://github.com/SLKUI/business-system-team/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-WorkBuddy%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20dsh%20%7C%20豆包-purple" alt="Platform">
</p>

---

## 在做的事

**[阿魁元流](https://www.akuiyuanliu.com)** —— 一个精品内容网站，包括 元学习 AI AGI 实用工具 方法论 解决方案 元流圈。分享元学习、AI 工具与开发、一人公司创业的实战方法与优质资源。

**[业务系统构建专家团](https://github.com/SLKUI/business-system-team)** —— 一个组织化的 AI 专家团。9 位常驻角色（交付总监、需求分析师、交互设计师、架构设计师、主线工程师、端侧实现工程师、代码评审官、质量交付官、交付打包官）加 11 张按需角色卡，按门禁式流程把一个想法推到可上线交付。

它不追求"生成得快"，追求**做完就是你想要的、且真的能跑**。

## 它守的三条

| 纪律 | 含义 |
|------|------|
| **不猜需求** | 需求没冻结不进入执行，"做完说不是我要的"是最大的浪费 |
| **不虚报** | 没有运行环境就降级为"设计 + 骨架"，禁止编造测试输出 |
| **交付完整** | 可运行产物 + 源码 + 文档 + 报告，逐项打勾才算完 |

## 一行装上

```bash
# Claude Code
git clone https://github.com/SLKUI/business-system-team.git && claude --plugin-dir ./business-system-team
```

WorkBuddy / 豆包工作从 [Releases](https://github.com/SLKUI/business-system-team/releases) 下 zip 直接导入；Codex 与 DeepSeek Harness 的装法见仓库 README。

## 关注的方向

- **多 Agent 编排的成本控制** —— 什么时候该建团、什么时候一个问题直接答，比"能不能并行"更重要
- **Agent Skills 的可移植性** —— 同一份角色定义，怎么同时喂给 WorkBuddy、Claude Code、Codex、DeepSeek Harness 和豆包
- **元认知自评** —— 让 Agent 主动报置信度与能力边界，而不是把"没验证"说成"已完成"

## 一点说明

这里的东西大多在真实运行里磨出来的：专家团自带一次完整实测（E2E 60 + 独立 QA 52 + 前端 E2E 17 = 129 条断言，可复跑），也包括那次评审在测试全绿后仍抓出的两个 B1。**能复现的证据比漂亮的声明值钱。**

---

<p align="center"><sub>MIT · 欢迎 fork 与二次分发</sub></p>


## About Akui Yuanliu (English)

I am Akui Yuanliu, founder of Yuanliu, founded in December 2026. I share meta-learning, AI tools, and the real practice of running a one-person company — helping people who pursue excellence amplify themselves with meta-learning plus AI.

My method is a six-step meta-learning loop: define the problem, learn the fundamentals, build a model, amplify with AI, build the thing, then judge and reconcile. AI accompanies learning; it does not replace it.

Open-source works: Balance (衡) and Deck Director Pro, free and open source here on GitHub. Website: https://akuiyuanliu.com

(Disclosure: this section was drafted with AI assistance; the facts and views are my own.)


### Latest writing: AI Runs Faster Every Day — Why Are You Learning Slower?

AI has driven the price of merely *knowing* close to zero, yet many of us are learning more slowly than ever: tutorials pile up, notes multiply, and very little actually gets built. My latest essay argues the bottleneck is no longer access to knowledge but the old learning method — collecting and consuming first, applying someday. The alternative is work-first learning: define a small, real deliverable before you start, let the task pull only the knowledge it needs, and close the loop with feedback from something that actually runs. What compounds in the AI era is not stored facts but five abilities: framing problems, judging quality, modelling, deciding, and shipping. You can test it today in fifteen minutes — pick one thing to finish this week, spend ten minutes building its smallest version, and five minutes writing down what the attempt taught you. Full essay: https://akuiyuanliu.com/article-ai-faster-why-learn-slower

(Disclosure: this summary was drafted with AI assistance; the facts and views are my own.)
