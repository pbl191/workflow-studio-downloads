# Workflow Studio

在 Windows 电脑上画出工作流，逐步检查数据，再把结果导出为 Excel 或 CSV。你可以从模板开始，也可以请 AI 先拟一份方案，确认后再保存到画布。

**[下载 Windows x64 安装包（1.15.0 测试版）](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Setup-x64.exe)** · [便携包](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/Workflow-Studio-1.15.0-Windows-x64.zip) · [版本说明与校验值](https://github.com/pbl191/workflow-studio-downloads/releases/tag/v1.15.0-rc.1)

> **下载前请看**
>
> 这是未签名的测试版。Windows 可能提示“未知发布者”或阻止运行。请核对下载来源与 [SHA-256 校验值](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.15.0-rc.1/SHA256SUMS.txt)。如遇系统拦截，请停止安装并保留安全防护。
>
> 当前 CSV 和 JSON 输入最多读取前 **100 条**记录。超过 100 条的数据会漏掉后面的记录，请先用小样本试跑。

![缺货清单示例，在画布上从三条库存记录筛出两条](workflow.png)

## 第一次打开

1. 使用 Windows x64、.NET Framework 4.8 和 Microsoft Edge WebView2 运行时。桌面包已包含 Node.js。
2. 双击上方的安装包，点「安装并打开」。也可以完整解压便携包，再双击 `Workflow Studio.exe`。选一种即可。
3. 在首页打开「快速上手」，点「试做缺货清单」，确认创建后点「运行流程」。示例使用本机数据，无需登录或 API Key。
4. 检查「库存低于 5 件」的结果。应看到铅笔 4 件、橡皮 0 件。点「导出 Excel」，打开文件核对这两行。试着将阈值改成 3，再运行，结果应只剩橡皮。

GitHub 可能将旧的 1.0 试用包标记为 Latest。请使用本页顶部的 **1.15.0** 链接。GitHub 自动生成的 Source code 压缩包只含下载页资料。

## 还能做什么

- 用内置 GitHub 示例、公开 RSS、HTTP 接口或粘贴的 CSV、JSON 作为输入，连接筛选、去重、字段映射和判断节点。
- 在运行记录里查看当时的节点设置、输入输出和错误。定时任务需要本机服务运行。
- 导入资料建立本地知识库，查找原文，选取相关内容辅助生成方案。
- 使用自己的模型 API，或按「连接 AI 软件」中的说明连接 Codex、Claude Code、WorkBuddy 等客户端。需单独安装、登录或授权。WorkBuddy 桌面对话已验证，部分命令行环境仍有登录问题。接入外部 AI 可能发送选定内容并产生费用。

## 数据和升级

安装版和便携版可能打开同一个本机工作区。升级前保存工作并备份，正常退出旧版和仍连接旧版的客户端。请单独保存知识库原件与笔记，跨电脑迁移后重新配置凭据。避免同时用两个版本修改同一份工作区。

如遇问题，请记录 Windows 版本、工作台版本、操作步骤和已遮盖隐私的报错。请勿公开 API Key、工作区备份、私有文档或完整运行日志。
