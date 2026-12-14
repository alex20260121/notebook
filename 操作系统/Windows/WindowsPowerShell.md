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

##  Windows PowerShell 中 Get-Command 和 Get-Help
Cmdlet 太多，无法记住所有命令，可以借助 `Get-Command` 和 `Get-Help` 来查看帮助信息。

### 模块
模块是一组相关的 PowerShell 功能，Cmdlet 被捆绑在一起形成一个单元。这些模块可以被加载。模块是 Cmdlet 的容器。

- 列出当前所有可用模块：
```Powershell
Get-Module -ListAvailable
```

### 自动加载
在 Windows PowerShell 版本 3.0 及更新版本中，如果运行属于该模块的 cmdlet，模块会自动加载。默认模块加载路径存储在 `$env:PSModulePath` 环境变量中。

## 在 PowerShell 中查找 cmdlet
`Get-Command` 和 `Get-Help` 一样可以检索一个或多个命令，也可以使用通配符匹配筛选结果， `Get-Command` 检索单个命令或多个命令的相关信息，例如名称、类别、版本，甚至它所属的模块。Get-Help 检索命令的相关帮助内容。

- 通配符匹配：
```Powershell
Get-Command -Name Get-*even*
```

### 使用模块发现 cmdlet
使用 `Get-Module` 命令时，会显示所引用模块包含的部分 `cmdlet` 列表。例如 **NetAdapter** 这个模块包含哪些 `Cmdlet`，用 `-Module` 参数来限制输出结果:
```Powershell
 Get-Command -Module NetAdapter
```

### 使用 Get-Help 查找 cmdlet
 使用 Get-Help 而不是 Get-Command 的一个优点是，如果 Get-Help 找不到匹配的命令名称，它会使用查询字符串执行全文搜索。 如果运行 Get-Command *beep* 命令，则不会获得任何结果。 如果运行 Get-Help *beep* 命令，它将返回多个结果。

> [!NOTE]
> 还可以参考你知道与正在搜索的 cmdlet 相关的 cmdlet 相关链接部分。 帮助主题的此部分包括相关的 cmdlet。

### PowerShell 库
PowerShell 库是 PowerShell 相关内容的中央存储库，包括脚本和模块。 PowerShell 库使用 PowerShell 模块，PowerShellGet。 此模块是 Windows PowerShell 5.0 及更高版本的一部分。

`PowerShellGet` 包含用于从联机库中查找和安装模块、脚本和命令的 cmdlet。 例如，`Find-Command cmdlet` 搜索命令、函数和别名。 它的工作方式类似于 `Get-Command cmdlet`，包括对通配符的支持。

可以将 `Find-Command cmdlet` 的结果传递到 `PowerShellGet` 模块也包含的 `Install-Module cmdlet`。 `Install-Module` 将安装包含你发现的 cmdlet 的模块。

### PowerShell 别名(Alias)
PowerShell 不仅包含旧批处理和 Linux 命令的别名。 它还提供其他别名（例如 Get-ChildItem 的别名为 gci），可用于将完整命令替换为其缩写表示法，并最大限度地减少所需的键入量。通过使用 `Get-Alias cmdlet`，可以发现别名、别名定义及其运行的命令。

- 不带参数的 Get-Alias 返回所有已定义的别名。  
- 可以使用 -Name 参数（一个位置参数，也接受通配符）来查找特定别名的定义。  
  ```Powershell
  Get-Alias -Name ls
  ```
- 通过特定命令(Cmdlet)检索该 `Cmdlet` 别名。
  ```Powershell
  Get‑Alias -definition Remove-Item
  ```

#### 定义别名
可以使用 `New-Alias cmdlet` 创建自定义别名，并将其映射到任何现有 cmdlet。自定义别名不会在 Windows PowerShell 会话之间保存。 每次打开 Windows PowerShell 时，都可以使用 Windows PowerShell 配置文件重新创建别名。

- 新建别名（如果已存在会报错）：
```Powrshell
New-Alias -Name k -Value kubectl
```

- 创建或覆盖已有别名：
```Powershell
Set-Alias -Name k -Value kubectl
```

- 带参数的命令用“函数 + 别名”:
```Powershell
function Get-AllFiles { Get-ChildItem -Force @args }
Set-Alias -Name lsa -Value Get-AllFiles
```

- 让别名永久生效，默认情况下，直接敲命令创建的别名只对当前窗口/会话有效，关闭后就会消失。想每次打开 PowerShell 都自动生效，把命令写入配置文件 $PROFILE：
  1. 检查并创建配置文件(如果不存在)：
  ```Powershell
  if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
  ```
  2. 用记事本打开并添加别名：
  ```Powershell
  notepad $PROFILE
  ```
  在里面写入 Set-Alias -Name ... 或 function ... 保存即可，重新打开 PowerShell 生效。

### Show-Command
`Show-Command cmdlet` 将打开一个交互式窗口，其中显示命令列表或特定命令的参数。

- 指定一个特定的 `Cmdlet` 作为位置参数 `-Name` 的值：
```Powershell
Show-Command –Name Get-ADUser
```
> [!NOTE]
> `Get-Help` 和 `Show-Command` 都是检索 Cmdlet 的帮助信息，Get-Help 的帮助信息会更全面，Show-Command 会弹出一个交互式的窗口，显示有哪些可用的参数，包括通用参数。

# Windows PowerShell 脚本
和所有脚本语言一样，Windows PowerShell Script 可以完成图形化无法完成的任务，简化管理。对于标准化重复性的的工作可以编写脚本执行周期性计划任务。

Windows PowerShell 脚本具有 .ps1 文件扩展名。 最基本的脚本是Windows PowerShell 命令保存在扩展名为 .ps1 的文本文件中。 

## PowerShell 库
Microsoft 在 PowerShell 库中提供了一组整理好的脚本和模块。 PowerShell 库包含由 Microsoft 和 PowerShell 库成员发布的内容。 可以使用 PowerShell 库中的模块来简化脚本的生成。
 > [!TIP]
 > 有关 PowerShell 库的参考信息，可以阅读[`PowerShell Gallery`](https://www.powershellgallery.com/)

## PowerShellGet 模块
