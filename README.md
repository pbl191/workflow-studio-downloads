# Workflow Studio

**在 Windows 上，把每天重复的操作做成一张能运行的流程图。**

比如每天整理缺货清单。第一次设好「库存少于 5 件」，检查筛选结果，再导出 Excel。第二天只要换一批数据，点「运行流程」，就能得到新清单。你可以从模板开始、自己拖拽搭建，也可以先让 AI 拟一份方案。

**[下载 Windows x64 安装包](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Setup-x64.exe)**　·　[便携版 ZIP](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Windows-x64.zip)　·　[完整演示 MP4](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Demo-zh-CN.mp4)　·　[详细功能与操作指南](FEATURES.md)

**1.15.0 公开测试版**　内置示例可离线运行，无需账号或 API Key。程序未签名，请核对[版本说明](https://github.com/pbl191/workflow-studio-downloads/releases/tag/v1.15.0-rc.1)和[安装文件校验值](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/SHA256SUMS.txt)。若 Windows 阻止运行，请停止安装并保留安全防护。

[![操作预览，拖动画布节点、检查筛选条件并导出缺货清单。点击下载完整演示。](media/demo-preview.gif)](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Demo-zh-CN.mp4)

**[下载 1 分 50 秒完整演示](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Demo-zh-CN.mp4)**　1080p · 中文旁白与字幕 · 约 34 MB

| 进度 | 跟着视频做什么 |
| --- | --- |
| 00:04 | 从「快速上手」创建缺货清单，拖动节点看连线 |
| 00:21 | 运行筛选，导出 Excel，核对商品和库存 |
| 00:44 | 把库存条件从 5 改为 3，对比两次运行结果 |
| 00:58 | 在助手的基础模式下用本地规则生成 GitHub 工作流草稿，核对后再创建 |
| 01:21 | 新建自定义工具，用样例 JSON 预览字段映射 |

## 第一次使用，先做一份缺货清单

1. 双击安装包，选「安装并打开」。如果下载的是便携版，先完整解压，再双击 `Workflow Studio.exe`。
2. 打开「快速上手」→「试做缺货清单」，确认创建，点击「运行流程」。
3. 点击「导出 Excel」。铅笔有 4 件，橡皮有 0 件，都应出现在表里。尺子正好 5 件，不满足「少于 5 件」。
4. 点「库存低于 5 件」节点，把右侧「比较值」改为 `3`，同步修改节点名称，保存后再运行。这次只剩橡皮。点开上次运行，仍能看到原来的两条结果。

> [!IMPORTANT]
> CSV 和 JSON 输入只读取前 **100 条**记录。第 101 条及之后的数据不会参与筛选或导出。当前支持导出 Excel，读入表格时请粘贴带表头的 CSV。

## 你还可以做什么

| 想完成的任务 | 从哪里开始 | 你会得到什么 |
| --- | --- | --- |
| 整理紧急工单 | 模板中心 → CSV 工单筛选 | 从工单里挑出 P0，保留编号、事项和负责人 |
| 汇总订阅文章 | 模板中心 → 每日设计案例推荐 | 从 RSS / Atom 订阅源取数、按链接去重、按关键词筛选 |
| 跟踪软件更新 | 模板中心 → GitHub 正式版本跟踪 | 排除预发布版本，整理版本号、发布日期和链接 |
| 搭建自己的流程 | 新建工作流 → 空白工作流 | 连接输入、筛选、分支和输出节点，逐步测试 |
| 制作可复用的取数节点 | 工具与插件 → 新建自定义工具 | 配置公开 HTTPS GET 接口，映射 JSON 字段，真实测试通过后启用 |
| 根据文档里的规则筛选 | 知识库 → 导入文件 | 查找原文，选取规则，生成可核对的流程草稿 |
| 按时运行、排查错误 | 任务中心、运行记录 | 配置执行时间，查看每一步的输入、输出和失败原因 |

## 可以用自己的 AI 吗？

- **在工作台里聊**　打开「连接 AI 软件」→「模型 API」，配置 DeepSeek 等模型，保存并测试。然后进入「AI 助手」选择模型。
- **在常用的 AI 软件里聊**　通过「连接 AI 软件」接入 Codex、Claude Code 或 WorkBuddy，在对应客户端的新对话里发指令。WorkBuddy 桌面对话可用，部分命令行环境仍可能遇到认证问题。
- **暂时不接 AI**　用模板或空白画布搭建。视频里的助手演示使用「基础模式（无需 AI）」，只处理已支持的任务类型。

接好 AI 后，可以接着修改刚才的清单。

> 用 Workflow Studio 找到「缺货清单」。如果重名，先让我选。把条件改成库存小于 6 件，节点名称也一起更新。其他步骤不变。先给我看修改预览，等我确认后再保存，不要自动运行。

核对预览后确认保存，再在画布上运行。用内置数据时，尺子也会入选，共 3 种商品。外部 AI 可能收取费用，发送前请检查接收方和要分享的内容。

## 安装、升级和反馈

- Windows x64 需要 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。桌面包自带 Node.js。请选择本页顶部的 1.15.0 链接，GitHub 的 Latest 可能指向旧版。Source code 压缩包只含下载页资料。
- 安装版和便携版可能共用工作区。升级前请备份并退出旧版及其连接。知识库原件和笔记请单独保管，换电脑后重新配置凭据。定时任务需要本机服务运行。
- [查看完整指南](FEATURES.md) · [反馈问题](https://github.com/pbl191/workflow-studio-downloads/issues/new)。请附系统和软件版本、复现步骤、已遮盖隐私的截图。请勿公开密钥、工作区备份、私有文档或完整运行日志。
