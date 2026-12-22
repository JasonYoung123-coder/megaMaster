<div align="center">

# megaMaster

### 让不同公司的 AI，像接力赛一样合作。

一个窗口管住 **Claude Code、Codex、Codely、WorkBuddy、豆包**。<br>
一键把任务交给另一个 AI：背景不丢、规矩不破，交回来时只说新变化。

🆕 **v0.2.18**：**按住说话，直接操作电脑**：在任何程序里说「打开记事本，写一行今天的日期」就去做，能打开开始菜单里的程序，还能在画图里画画；要紧的步骤先问你（预览，默认关闭）。

**v0.2.13**：接入其他 AI 的令牌失效时会**主动提醒**，点一下就能**全部重新接入**。

**v0.2.12**：新增**多 Agent 协作**：一个主 AI 拆分任务，几个 AI 在各自的副本里同时干，审查后合并，方案和合并都要你点头；**额度用完自动换人**接着做；改动可以**逐行写意见**发回去返工。

**v0.2.11**：新增**语音输入**：按住热键说话，豆包流式识别，边说边出字；**桌面操作**预览：设置执行前要不要问你，审批小窗只认你亲手点的「允许」。

**v0.2.10**：**MEGA 模式**有音效了：击落敌机、连击、警报、过关都有声音；舞台上一键静音。

**v0.2.9**：历史对话也能开 **MEGA 模式**；对话输入框改成 Enter 发送、Shift+Enter 换行。

**v0.2.8**：便携版也能在应用里一键更新了：后台下载、校验，自动替换并重启，对话和设置原样保留。

**v0.2.7**：新增 **MEGA 模式**，一键把对话窗口变成弹幕射击游戏：工具调用是敌机、思考是弹幕、回答是一颗颗射出去的字，一轮结束还有 STAGE CLEAR 结算和评级

[![下载](https://img.shields.io/github/v/release/JasonYoung123-coder/megaMaster?label=%E4%B8%8B%E8%BD%BD&style=for-the-badge&color=f3c969&labelColor=0b0b0d)](https://github.com/JasonYoung123-coder/megaMaster/releases/latest)
[![下载次数](https://img.shields.io/github/downloads/JasonYoung123-coder/megaMaster/total?label=%E4%B8%8B%E8%BD%BD%E6%AC%A1%E6%95%B0&style=for-the-badge&color=10a37f&labelColor=0b0b0d)](https://github.com/JasonYoung123-coder/megaMaster/releases)
[![Stars](https://img.shields.io/github/stars/JasonYoung123-coder/megaMaster?label=%E7%82%B9%E6%98%9F&style=for-the-badge&color=7a5cff&labelColor=0b0b0d)](https://github.com/JasonYoung123-coder/megaMaster/stargazers)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-2f6bff?style=for-the-badge&labelColor=0b0b0d)

<img src="docs/assets/relay.svg" alt="Claude Code、Codex、Codely、WorkBuddy、豆包轮流接力" width="100%">

**[⬇ 下载 Windows 版](https://github.com/JasonYoung123-coder/megaMaster/releases/latest)** &nbsp;·&nbsp; **[✨ 看功能介绍页](https://jasonyoung123-coder.github.io/megaMaster/)** &nbsp;·&nbsp; **[★ 点个星](https://github.com/JasonYoung123-coder/megaMaster/stargazers)**

</div>

---

## 你是不是也遇到过？

- Claude Code 写到一半，**额度用完了**，换个 AI 又得把前因后果从头讲一遍。
- 新的 AI 接手后，**把之前定好的规矩全忘了**，又走回了早就否掉的老路。
- 上周跟哪个 AI 聊过那个方案？**翻遍好几个软件也找不到**。

**megaMaster 就是为此而生的。**

## ✨ 神奇功能

### 🏃 一键接力，一句话交出去
在对话里点「交给…」，或者直接打 `@codex 接着把测试补完`。目标、做到哪、定下来的规矩、改过的文件，**自动整理好一起交过去**，新的 AI 接手就能干活。

### ✅ 接手前先「签字画押」
定好的决策、不能碰的红线、已经否掉的方案都有编号。新 AI 第一句先确认会遵守哪些，**漏了一条都能看出来**，一键提醒它补上。

### ↩️ 交回来，只说新变化
把活交回原来的 AI 时，不再从头讲一遍，只告诉它**你走之后发生了什么**。省时间，也省额度。

### 🧾 改了什么，一清二楚
每次交接都会自动记下代码到底改了哪些地方，**不靠 AI 自己转述**。不会被一句「我已经改好了」糊弄过去。

### 🪟 一个窗口，管住所有 AI
本机各家 AI 的历史对话**自动收进来**，点开就能接着聊，还能**按项目分组**；在外面用过的新对话，也会实时同步进来。

### 🔎 所有聊天记录，一起搜
输入几个字，**跨所有 AI 一起找**；记不清原话，按意思也能搜到。

### 🎁 每日积分，自动领
WorkBuddy、豆包、Codely 的每日签到积分，**megaMaster 每天替你领**。

### 🧪 让 AI 在「试验田」里动手
让 AI 在**独立的副本**里改代码，看过改动、满意了再一键合并回来，主目录纹丝不动。

### 🔌 不在 megaMaster 里也能接上
直接打开 Claude Code、Codex、Codely，它们也能**读到这项任务的背景和清单**。豆包没开？用到时 megaMaster 会自己把它打开。

### 🎙️ 按住说话，电脑替你动手（预览）
在任何程序里按住热键说一句话，它就**自己打开程序、点击、打字**，付款、删除这类操作**一定先让你亲手确认**。默认关闭；开启后，执行任务时会把屏幕截图发给你选的模型服务。由开源的 [Rusky](https://github.com/JasonYoung123-coder/Rusky) 负责执行。

### 🛡️ 隐私守得住
所有记录**只存在你自己的电脑上**，还会加密。交给别家 AI 之前，密钥、口令、手机号、身份证号**自动打码**。

## 🚀 三步上手

| | |
|---|---|
| **1. 照常和 AI 干活** | 在 megaMaster 里和任意一家 AI 聊天、写代码，或打开以前的对话接着聊。 |
| **2. 点「交给…」** | 选下一位 AI，写一句接下来要做什么。交接内容自动整理好，还能先预览、改两笔。 |
| **3. 新 AI 确认后开工** | 它先说清会遵守哪几条，再接着干。做完了，一键交回给原来的 AI。 |

## ⬇ 下载

| 版本 | 说明 |
|---|---|
| **[安装版](https://github.com/JasonYoung123-coder/megaMaster/releases/latest/download/megaMaster-Setup-0.2.18.exe)** | 双击安装，不需要管理员权限。推荐大多数人用。 |
| **[便携版](https://github.com/JasonYoung123-coder/megaMaster/releases/latest/download/megaMaster-0.2.18-win-x64-portable.zip)** | 解压即用，放 U 盘里也能带走。以后可以在应用里一键更新。 |

支持 Windows 10 / 11（64 位）。首次运行时 Windows 可能提示「未知发布者」，点「更多信息 → 仍要运行」即可。

想用哪家 AI，电脑上装好对应的软件就行（Claude Code、Codex、Codely（Tuanjie Cowork）、WorkBuddy、豆包桌面版），megaMaster 会自动找到它们。

## ⭐ 觉得好用？

**点个星**，让更多人知道 megaMaster，也给我们继续做下去的动力。

[![Star History](https://api.star-history.com/svg?repos=JasonYoung123-coder/megaMaster&type=Date&theme=dark)](https://star-history.com/#JasonYoung123-coder/megaMaster&Date)

---

<sub>Claude Code、Codex、Codely（Tuanjie Cowork）、WorkBuddy、豆包分别是各自公司的产品，megaMaster 与它们没有隶属关系。</sub>
