# 内存与掉线诊断

[下载 Windows x64 程序](https://github.com/vvvvon666/memory-diagnostics/releases/latest/download/MemoryDiagnostics-Windows-x64.exe) · [查看版本和 SHA-256 校验值](https://github.com/vvvvon666/memory-diagnostics/releases/latest)

双击下载的 EXE，打开「内存总览」即可查看本机内存用量，以及占用内存最多的应用。这个单文件版本自带运行环境，启动时需要可写的 D 盘。

要查看自己的 Linux 主机，点「连接服务器」并填写自己的 SSH 连接信息。客户端连接监测也需要自行配置并启动。已有采集日志时，可在「日志诊断」中导入 JSONL 文件，生成可离线查看的 HTML 报告。

分享诊断报告前，请检查对端 IP、端口、来源文件名和日志中的自由文本。用 v2026.12.04 生成的报告可能保留嵌套凭据，请用修订版从原始日志重新导出。如旧版仍在托盘运行，请先从托盘退出旧版，再打开修订版。
