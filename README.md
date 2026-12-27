<div align="center">
  <img src="images/bingxu.png" width="88" height="88" alt="并序图标">
  <h1>并序 · Bingxu</h1>
  <p><strong>AI 时代的个人项目管理软件</strong></p>
  <p>管理多个项目，拆解复杂工作，让资料、AI 会话和成果跟着任务走。</p>
  <p>
    <a href="https://bingxu.online/?utm_source=github"><strong>并序官网</strong></a>　·　
    <a href="https://bingxu.online/?utm_source=github#demo">在线体验</a>　·　
    <a href="https://github.com/zqsoren/bingxu/releases/latest">下载最新版</a>　·　
    <a href="https://github.com/zqsoren/bingxu/issues">反馈问题</a>
  </p>
</div>

## 下载并序

| 平台 | 系统要求 | 安装包 |
| --- | --- | --- |
| macOS | Apple 芯片（M 系列），macOS 13 或更高版本 | [下载 Mac 版 · DMG](https://github.com/zqsoren/bingxu/releases/download/v1.40.4/Bingxu-1.40.4-arm64.dmg) |
| Windows 预览版 | Intel 或 AMD 的 64 位电脑（x64） | [下载 Windows 版 · EXE](https://github.com/zqsoren/bingxu/releases/download/v1.40.4/Bingxu-1.40.4-Windows-x64-Setup.exe) |

当前版本 **1.40.4**。Mac 安装包采用本地临时签名，尚未通过 Apple 公证。Windows 预览版未签名，尚未在 Windows 真机上验证安装和运行。安装前请查看[安装说明](https://bingxu.online/?utm_source=github#install)及[文件校验值](https://github.com/zqsoren/bingxu/releases/tag/v1.40.4)。

从 1.36.0 起，并序会自动检查新版本。Windows 下载后由用户确认重启安装，Mac 下载后手动安装；也可以在「设置 → 软件更新」中检查。1.35.6 及更早版本需先手动升级一次。

![并序项目看板，按待办、进行中、已完成查看论文任务](images/board.png)

## 从今天的任务接着做

昨天写完初稿，今天要改第一章。打开「今天要做」，点进「修改初稿」，就能看到上次记下的修改要求。从项目资料库打开原稿，或创建一份副本继续改。需要和 AI 接着讨论时，Mac 版还可以从任务卡回到关联的聊天。

| 功能 | 你可以做什么 |
| --- | --- |
| 项目总览 | 查看每个项目的子任务状态、进行中的数量和最近完成的工作。 |
| 今天要做 | 汇总各项目进行中的子任务，勾选或拖动即可完成，原项目同步更新。 |
| 每日重置 | 可在「管理状态」指定默认待办。每天凌晨 2 点，进行中的主任务和子任务分别回到默认待办。 |
| 任务拆解 | 用任务树整理分组、任务和子任务，在工作说明里写下思路、要求和参考资料。 |
| 进度管理 | 切换项目看板、任务树和任务进展，按自己的流程设置状态、颜色和图标。 |
| AI 协作 | 生成任务简报。Mac 版可关联不同客户端的会话，子任务可跟随父任务，也可以独立关联。 |
| 成果与资料 | 从项目资料库按任务查找文件，把参考文件、网址和文字分组保存，添加备注后再搜索。 |

Mac 版可连接 Codex、TRAE CN、千问和 WorkBuddy。具体能力取决于客户端版本和授权，部分操作需要 macOS 辅助功能权限。Windows 预览版可复制简报，暂不支持自动关联和跳转 AI 会话。

## 数据与迁移

无需注册并序账号，项目资料保存在本机。看板、工作说明和成果可以离线使用。连接 AI 时，登录和联网要求由对应客户端决定。

换电脑时，在项目设置中生成项目迁移包，再到新电脑导入。迁移包可能包含项目文件和可读取的关联聊天记录，分享前请检查内容。导入后需要重新关联 AI 客户端与会话。

## 反馈问题

请在 [Issues](https://github.com/zqsoren/bingxu/issues/new) 中说明系统版本、并序版本、复现步骤和预期结果。反馈内容公开可见，请隐去个人路径、聊天正文和项目资料。

此仓库用于发布并序安装包、产品介绍和版本说明，暂未公开应用源码。
