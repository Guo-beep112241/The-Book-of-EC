1. cli = Command-Line Interface， 命令行界面、

    clt = Command-Line Tools, 命令行工具，基于cli的存在而存在。

    mcp = Model Context Protocol 模型上下文协议

2. 在macos中，terminal 本质是一个app，相当于前端，负责命令行的显示和输入。

    shell 相当于后端，负责解析和执行命令。

    shell 常见种类：bash（在linux/macos上默认）/zsh（macos新版）/ sh / fish / PowerShell / cmd.exe

    shell 功能： 1. 读命令（terminal中 传入 的那些）
                2. 解析命令 （将命令符拆成程序名+参数， 找到本地磁盘中可执行的文件）
                3. 启动子进程（原进程 fork()出 子进程，子进程 exec()， 把当前进程的内存内容整个替换成另一个可执行文件的代码和数据。 ）

    shell 中处理好的二进制文件，会传入kernel(内核), 在内核中指导硬件工作。