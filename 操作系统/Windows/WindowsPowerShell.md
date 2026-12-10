# WindowsPowerShell
PowerShell 是一种自动化解决方案，由命令行 shell、脚本语言和配置管理框架组成。

## 命令行 Shell
Windows PowerShell 平台基于 .NET Framework 构建，它的出现是为了取代老式的 Windows 命令行工具(cmd.exe)及批处理脚本工具。 它支持多操作系统平台支持，Linux、MacOS 这些跨平台支持的称为 **PowerShell**，而不是 **Windows Powershell**。

## 脚本语言
Powershell 脚本语言通过“谓词-名词”cmdlet、函数、工作流等构建自动化管理脚本，操作 .NET 对象。

## 配置管理框架
**PowerShell Desired State Configuration (DSC)（核心配置管理框架）** 集成在 PowerShell 中的配置管理框架，支持 **“使用代码管理企业基础结构”**（Infrastructure as Code 思路）。

**核心功能:**
1. 可重复部署：利用声明性配置和可重复脚本进行可重复部署。
2. 强制配置与偏移检测：强制实施配置设置，并识别配置偏离（偏移）标准要求的情况。
3. 推送 / 拉取部署模型：支持通过 **推送（Push）或拉取（Pull）** 两种模型来部署配置设置。

## Windows PowerShell 控制台
控制台使用 Windows 内置控制台主机应用程序。 这类似于传统 Windows 命令提示符 shell (cmd.exe) 提供的命令行终端。

## Windows PowerShell ISE
ISE 是一个 Windows Presentation Foundation (WPF) 应用程序，提供了丰富的编辑功能，包括 IntelliSense 代码提示和补全。有点类似于 PowerShell 的代码编辑器概念。

## Windows PowerShell 中的命令语法
Windows Powershell Cmdlet 常见的语法格式为：**动词-名词**，如 `Get-Command`。

## Windows PowerShell cmdlet 的参数
执行 Windows PowerShell Cmdlet 可以指定一个或多个参数，用 **(-)** 号开头，空格用于分隔要从参数名称传递的值。 如果传递的值包含空格，需要用引号将文本引起来。 某些参数接受多个值，这些值必须用逗号分隔（不含空格）。

## Tab 补全功能
Tab 自动补全是一项 PowerShell 功能，可提高查找和输入 cmdlet 和参数的速度和容易度。类似于 Linux 的 Tab 补全功能，输入需要补全的命令前几个字符，然后按下 Tab 键自动补全输入或按多次匹配需要被全的命令。

**提高精准度：** 使用 Tab 键补全，可以更快地输入命令，并降低代码出错的可能性。 某些 cmdlet 名称可能很长很复杂。 例如，在输入 `Get-DnsServerResponseRateLimitingExceptionList` 等名称时，可能会意外漏掉或颠倒字母。

**参数补全：** 输入短划线 (-)，然后可以多次按 Tab 键查看 cmdlet 的所有参数。

**通配符补全：** 使用 "`*-service`" 然后按下 Tab 键，可以匹配所有包含 `-service` 文本的 Cmdlet。

## 在 PowerShell 中显示“关于文件”内容
虽然 Windows PowerShell 中的很多帮助内容与命令有关，但也有很多帮助文件描述了 PowerShell 概念。 这些文件包括有关 PowerShell 脚本语言、运算符和其他详细信息的信息。 此信息并不具体涉及单个命令，而是涉及全局 shell 技术和功能。

- 查看主题完整列表：
```Powershell
Get-Help about*
```

- 查看特定主题：
```Powershell
Get-Help about_CommonParameters
```

- 单独窗口中打开主题：
```Powershell
Get-Help about_CommonParameters -ShowWindow
```

- 联机打开主题:
```PowerShell
Get-Help about_CommonParameters -Online
```

