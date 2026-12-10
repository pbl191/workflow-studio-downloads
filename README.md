# Workflow Studio

Workflow Studio 是 Windows 本地可视化工作流工作台。可以在画布上连接 GitHub、RSS、筛选和表格节点，在自己的电脑上执行流程、查看每一步的输入输出，并下载 CSV。

**[下载 Windows 试用包](https://github.com/pbl191/workflow-studio-downloads/releases/download/v1.0.0/Workflow-Studio-V1.0-Windows-Trial.zip)** · [查看 V1.0.0 发布说明](https://github.com/pbl191/workflow-studio-downloads/releases/tag/v1.0.0)

## 安装和启动

1. 安装 [Node.js](https://nodejs.org/) 22 或更高版本，保留安装程序附带的 npm。
2. 下载上方的 Windows 试用包，将它完整解压到自己的文档目录。
3. 打开解压后的 workflow-studio 文件夹，双击 `Start-Workflow-Studio.cmd`。首次启动需要联网安装依赖。
4. 浏览器会打开本机工作台。使用期间保留启动窗口。下次双击同一个文件即可恢复工作区。

## 用一个示例检查安装

在「模板中心」打开「GitHub 正式版本跟踪」，点击「使用此模板」创建副本，再点「运行流程」。从运行详情点击「导出 CSV」。默认示例包含 10 条发布记录，导出的文件应有 1 行表头和 8 条正式版本记录。此示例无需登录或输入 API Key。

## 数据和可选功能

工作流、连接和运行记录保存在解压目录内的 `.local` 文件夹。可通过「系统设置」备份工作区。定时任务需要工作台服务保持运行。Windows x64 用户可选择双击 `Start-Local-Model.cmd` 下载额外的本机 AI 模型，普通工作流可直接使用。

程序和使用说明随 Windows 试用包分发。下载时请选择文件名以 `Windows-Trial.zip` 结尾的附件。