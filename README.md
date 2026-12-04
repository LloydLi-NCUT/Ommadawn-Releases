# Ommadawn

Ommadawn 是一个 Windows 桌面应用。可以直接运行本地模型，在同一对话里聊天、读图和生图。模型库可以搜索、下载模型，并按电脑配置推荐版本。不需要 LM Studio。

本地模型和工作流由你选，应用不额外过滤生成内容。云端模型仍遵循服务商自己的规则。

## 0.1.0 公开预览

从 [Releases](https://github.com/LloydLi-NCUT/Ommadawn-Releases/releases/tag/v0.1.0) 下载 Windows x64 ZIP，完整解压后运行 `Ommadawn.exe`。包内不含模型，程序暂未签名。本版不提供公网远程入口。

系统未安装 Visual C++ 运行库时，运行本地模型前需补装 [微软 Visual C++ 运行库（x64）](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。

遇到问题，可以在 GitHub Issues 留下版本、显卡和复现步骤。

## 模型库网络

部分网络下，Hugging Face 或 Civitai 的搜索结果和预览图可能加载失败，但官方文件直链仍可能可用。找聊天模型时可以试试切换到 ModelScope，也可以直接粘贴官方模型页或文件链接。中国大陆各运营商线路尚未逐一验证。
