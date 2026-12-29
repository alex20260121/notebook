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
Windows 10 和 Windows Server 2016 自带 Windows PowerShell 5.1，里面预装的 PowerShellGet 是很老的 1.0.0.1 版本。直接用它连接官方仓库经常会出问题，必须更新（目前支持版本为 2.2.5）。

如果用的是更新的 PowerShell 7.4 及以上版本，官方已经换成了下一代工具 `Microsoft.PowerShell.PSResourceGet`（命令变成了 `Find-PSResource、Install-PSResource` 等），速度更快、功能更现代。旧版 PowerShell 5.1 也能手动装这个新模块。

初次运行 PowerShellGet 的命令时，系统会询问你是否安装 NuGet 提供程序，PowerShell 自己并不重新造轮子去管理文件压缩和包依赖，而是直接借用了微软生态里成熟的包管理器 NuGet 来作为底层搬运工。

**两个最常用的搜索命令:**
1. `Find-Module`：用来找“模块”（一整套封装好的命令工具包）。不仅可以按模块名字搜，还能按你想用的具体命令名、版本号等条件去反查它在哪个模块里。
2. `Find-Script`：用来找单个的 `.ps1` 脚本文件。
> [!TIP]
> 补充理解：在实际使用中，你搜到想要的东西后，通常会接着用同系列的 `Install-Module` 或 `Install-Script` 把它装到电脑上。

### TLS 1.2
PowerShell 库 需要使用传输层安全 (TLS) 1.2 以增强通信的安全性。 默认情况下，Windows 10 和 Windows Server 2016 不支持在 Windows PowerShell 中使用 TLS 1.2。

- 临时强制开启 TLS 1.2:
```Powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```
- 永久启用 TLS 1.2，需要新建注册表项，分别对应32位和64位环境：
```Powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NetFramework\v4.0.30319'-Name 'SchUseStrongCrypto' -Value '1' -Type DWord
```
```Powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value '1' -Type DWord
```

### 专用 PowerShell 库
通过创建自己的 **Netget** 源，共享给内网环境其他人或组织实现专有的 Powershell 库。

- 怎么做：因为底层基于 `NuGet`，你甚至不需要搭复杂的服务器，直接建一个局域网共享文件夹，或者搭一个简单的内部 `Web` 服务作为 `NuGet` 源就行。
- 怎么连：在员工电脑上运行 `Register-PSRepository` 命令，把这个私有地址注册进去。之后大家就能像用官方商店一样，用 `Find-Module` 在内网库里搜模块和装工具了。

## 脚本执行策略
Powershell 脚本`(ps1)`与记事本相关联，不会像`.exe`可执行程序一样双击或键入 `Enter` 键可以直接运行。若要执行 `.ps1` 的 Powershell 脚本时保持打开 **Powershell 控制台**，需要在 `Powershell` 控制台下运行该脚 本。

- 输入脚本的完整路径，例如 C:\Scripts\MyScript.ps1。
- 输入脚本的相对路径，例如 \Scripts\MyScript.ps1。
- 引用当前目录，例如 \MyScript.ps1。

通过设置执行策略来控制Windows PowerShell 脚本是否可以在Windows计算机上运行。 计算机上的默认执行策略因操作系统版本而异，使用 `Get-ExecutionPolicy cmdlet`。

**策略选项:**

|策略选项|描述|作用域|
|-------|----|-----|
|`Restricted`|无法运行任何脚本。|`MachinePolicy`: 通过域或本地组策略（GPO）对整台计算机设置（最高优先级）|
|`AllSigned`|仅当脚本经过数字签名时运行。|`UserPolicy`: 通过组策略对当前用户设置|
|`RemoteSigned`|仅当脚本经过数字签名时，下载的脚本才会运行。|`Process`: 只对 **当前这一个 PowerShell 窗口（进程）** 有效。窗口一关就失效，信息仅保存在当前会话的内存/环境变量中。|
|`Unrestricted`| 所有脚本都可以运行，但运行从互联网上下载的未签名脚本时会出现确认提示。|`CurrentUser`: 只对当前登录的 Windows 用户生效，写入注册表 `HKEY_CURRENT_USER`。修改它不需要管理员权限，且优先级高于`LocalMachine`。|
|`Pass`| 所有脚本都无需提示即可运行。|`LocalMachine`: 对这台电脑的所有用户生效，写入注册表 `HKEY_LOCAL_MACHINE`。它是 `Set-ExecutionPolicy` 的默认作用域，修改它必须用“以管理员身份运行”打开 PowerShell|

> [!NOTE]
> 设置脚本执行策略提供了一个安全网，可防止意外运行不受信任的脚本。 但是，始终可以重写执行策略。

- 使用 `Set-ExecutionPolicy cmdlet` 在计算机上设置执行策略。
```Powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

- 只对针当前Powershell窗口放行：
```Powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

- 在外部启动单次脚本时跳过检查:
```Powershell
powershell.exe -ExecutionPolicy Bypass -File .\myscript.ps1
```

- 在 Powershell 新子进程里设置临时绕过：
```Powershell
Powershell.exe -ExecutionPolicy ByPass
```
> [!NOTE]
> 这里不是对当前 Powershell 窗口设置 Pass，当你直接输入 `Powershell.exe -ExecutionPolicy Bypass` 并回车时，表面上看好像还在同一个窗口里，其实你是在当前窗口里 **“套娃”启动了一个全新的子 PowerShell 进程**

## AppLocker
执行策略只提供有限的控制，如防止用户误执行不该执行的脚本。执行策略只能验证已下载脚本以及脚本是否已签名。

AppLocker，才是 Windows 操作系统层面真正具备强制力的安全边界（白名单防线）。AppLocker 是 Windows 内置的应用程序控制功能。它不再只是“礼貌地提醒”，而是由操作系统底层强制决定：哪些用户或用户组，可以运行哪些程序和脚本。
AppLocker 把管控对象分成了 5 类规则集合（可执行文件 .exe、安装程序 .msi、脚本、DLL、打包应用 .appx）[2][4]。在脚本规则（Script Rules）里，它管控 5 种后缀的文件：.ps1、.bat、.cmd、.vbs、.js。

创建规则时，AppLocker 提供三种核心识别条件（Rule Conditions）：

|条件类型|	识别依据|	优缺点与适用场景|
|-------|---------|-----------------|
|1. 发布者（Publisher）|	依据脚本里的数字签名（证书颁发者、产品名、版本号等）。	|最推荐。只要是你信任的机构签过名的脚本就放行；脚本升级改版后只要重新签名即可，规则不用频繁修改（这也直接引出了下一节|“数字签名”的学习）。|
|2. 路径（Path）|	依据脚本存放的文件夹或具体文件路径。|	配置最简单，但安全性弱于发布者规则。必须确保普通用户对白名单目录没有写入权限，否则恶意用户把脚本丢进那个文件夹就能绕过。|
|3. 文件哈希（File hash）|	依据系统计算出的文件加密哈希值。|	哪怕没有数字签名也能用。但缺点是维护成本极高：脚本里只要改了一个字母甚至一个空格，哈希就变了，规则就会失效，必须重新更新规则。|

> [!WARNING]
> 刚开启 AppLocker 脚本规则时，如果不小心全禁了，Windows 自己的维护脚本也会报错。所以 AppLocker 内置了“生成默认规则”的选项，包含三条基础放行规则：
> 
> 1. 允许本地管理员组（BUILTIN\Administrators）运行所有脚本；
> 2. 允许所有人运行 Windows 文件夹（%windir%\*）下的脚本；
> 3. 允许所有人运行 Program Files 文件夹（%programfiles%\*）下的脚本。

### “受限语言模式”联动
如果一个 .ps1 脚本不在 AppLocker 白名单里，它不会像 .exe 一样直接被系统弹框杀掉。但 PowerShell 处理 AppLocker 规则的方式非常巧妙——它采用的不是“一刀切死”，而是“能力降级"。
1. **白名单里的脚本（已授权）** ➔ 以 完全语言模式`（FullLanguage）` 运行。拥有完整的 PowerShell 能力（随便调用 .NET、COM 对象等）。
2. **不在白名单的脚本**，或用户在交互式命令行敲代码 ➔ PowerShell 会自动把当前环境切入 受限语言模式（ConstrainedLanguage Mode）。

在受限语言模式中，几乎所有危险的底层能力都会被禁用，只要系统开着 AppLocker，控制台就会处于 `ConstrainedLanguage` 模式，恶意代码依然跑不通。

- 查看当前的语言模式：
```Powershell
$ExecutionContext.SessionState.LanguageMode
```
### 部署与排错的 3 个关键实操点
1. 必须启动 AppIDSvc 服务：
  AppLocker 依赖一个名叫 Application Identity（应用程序标识，服务名 AppIDSvc） 的系统服务来校验文件属性。如果这个服务没设为“自动启动”且处于运行状态，你配置的所有 AppLocker 规则都不会生效。
2. 先用“仅审核（Audit only）”模式，再“强制执行（Enforce）”：
  AppLocker 允许把规则设为“仅审核”模式——此时不会真的拦截脚本，但会在事件查看器里记账。正式在公司部署前，通常先开几周审核模式，观察日志确认不会误杀业务脚本，再切到强制模式。
3. 日志看哪里 & PowerShell 管理命令：  
  看日志：打开“事件查看器” ➔ 应用程序和服务日志 ➔ Microsoft ➔ Windows ➔ AppLocker（重点看脚本与 MSI 日志：事件 ID 8005 代表允许，8006 代表审核模式下将被拦截，8007 代表已拦截）。
  用 PowerShell 管 AppLocker：Windows 自带 AppLocker 模块，常用 cmdlet 包括 `Get-AppLockerPolicy、Set-AppLockerPolicy、Test-AppLockerPolicy、Get-AppLockerFileInformation` 等。

## 数字签名
数字签名过后的脚本，如果未经过审核进行了修改，则系统会拒绝执行，直到重新审核签名。对脚本进行数字签名主要解决两个安全问题：
1. 身份验证（防伪造）：证明脚本确实来自受信任的发布者或内部管理员。
2. 完整性校验（防篡改）：一旦脚本在签名后被他人（有意或无意）修改了哪怕一个字符，签名哈希就会失效，系统将拒绝运行该脚本，直到重新签名。

### 前提条件
要给脚本签名，必须使用类型为 Code Signing（代码签名） 的数字证书。证书通常有三种来源：
1. 公共证书颁发机构（Public CA）购买：适用于需要对外分发给不同组织或互联网用户的脚本，因为 Windows 默认信任主流公共 CA。
2. 企业内部 CA 颁发（如域内的 AD CS）：最适合企业内网环境，只要域内所有计算机都信任该企业根证书即可。
3. 自签名证书（Self-Signed Certificate）：可通过 `New-SelfSignedCertificate -Type CodeSigningCert` 免费生成。仅推荐用于个人测试或开发环境；若要在其他电脑上运行，必须手动把证书导入到目标电脑的“受信任的根证书颁发机构”和“受信任的发布者”存储中。

### 如何签名
在 PowerShell 中给 .ps1 脚本签名通常只需两步:
1. 第一步：从本地证书存储中取出代码签名证书:
```Powershell
$cert = Get-ChildItem -Path "Cert:\CurrentUser\My" -CodeSigningCert
```

2. 第二步：使用 `Set-AuthenticodeSignature` 命令签名:
```Powershell
Set-AuthenticodeSignature -FilePath "C:\Scripts\MyScript.ps1" -Certificate $cert
```

3. (进阶推荐)：加上 -TimestampServer 参数（时间戳服务器），这样即使未来证书过期了，只要签名是在证书有效期内完成的，脚本依然有效：
```Powershell
Set-AuthenticodeSignature -FilePath ".\MyScript.ps1" -Certificate $cert -TimestampServer "http://timestamp.digicert.com"
```

> [!NOTE]
> 签名后文件会发生什么变化？
> PowerShell 会在脚本文件的最末尾自动追加一段以 # SIG # 开头和结尾的注释块（不会影响原有代码逻辑，只是记录了脚本内容的哈希值和签名信息）。你可以使用 `Get-AuthenticodeSignature` 命令随时检查签名是否有效（Valid）。

### 配合执行策略生效
单纯给脚本签名并不会自动阻止未签名脚本的运行，数字签名必须和 PowerShell 的 执行策略（Execution Policy） 配合使用：
- AllSigned（最严格，生产环境推荐）：所有脚本（包括本地编写的）都必须带有受信任的数字签名才能运行。
- RemoteSigned：本地编写的脚本可直接运行，但从互联网/邮件下载的脚本必须有数字签名（或手动解除阻止）才能运行。

## 流程控制
脚本是由许多 `PowerShell Cmdlet` 组成，但有时需要在脚本运行过程中进行一些逻辑的判断和流程控制，以达到预期的运行结果。如循环迭代、`if` 逻辑断断、什么时候继续，什么时候结束等。

### ForEach 循环
Windows Powershell 循环有两个语句，一个是 `ForEach` 另一个是 `ForEach-Object`，前者只能操作己知的数组变量，不能用于管道类型的数组对象。

**ForEach 构造:**
```Powershell
ForEach ($user in $users) {
     Set-ADUser $user -Department "Marketing"
}
```

**ForEach-Object 构造：**
```Powershell
$users | ForEach-Object -Parallel { Set-ADUser $_ -Department "Marketing" }
```
PowerShell 7 将 `-Parallel` 参数添加到 `ForEach-Object cmdlet`。 这允许管道同时处理多个对象，这可以提供比标准 `ForEach` 循环更好的性能。
默认情况下， `-Parallel` 参数一次处理五个项。 可以使用参数增加或减少此限制 `-ThrottleLimit` 。

> [!NOTE]
> `ForEach-Object` 不同于 `ForEach` 可以对变量进行命名，`ForEach-Object` 使用固定内置变量 `$_` 或 `$PSItem`。
> 如果需要访问在块外部定义的变量，请使用范围修饰符为其添加前缀 `Using:` ，例如 `$Using:department`。

### if 判断
`if` 语句用于逻辑判断是否（ 成立 | 不成立 ），然后执行代码块。
```Powershell
If ($freeSpace -le 5GB) {
   Write-Host "Free disk space is less than 5 GB"
} ElseIf ($freeSpace -le 10GB) {
   Write-Host "Free disk space is less than 10 GB"
} Else {
   Write-Host "Free disk space is more than 10 GB"
}
```

### Switch 语句
Switch 构造类似于具有多个 ElseIf 部分的 If 语句。`Switch` 提供多个值 1, 2, 3，来匹配 `$choice` 变量，匹配则执行 `{代码块}`。`Default` 在所有都没匹配的情况下进行兜底的选项。

```Powershell
Switch ($choice) {
   1 { Write-Host "You selected menu item 1" }
   2 { Write-Host "You selected menu item 2" }
   3 { Write-Host "You selected menu item 3" }
   Default { Write-Host "You did not select a valid option" }
}
```

**进阶用法：不仅能精确匹配，还能“模式匹配”:**
- `-Wildcard`：支持通配符匹配（语法和 -like 运算符一样，比如 * 代表任意字符）。
- `-Regex`：支持正则表达式匹配。

```Powershell
Switch -Wildcard ($ip) {
   "10.*"   { Write-Host "This computer is on the internal network" }
   "10.1.*" { Write-Host "This computer is in London" }
   "10.2.*" { Write-Host "This computer is in Vancouver" }
   Default  { Write-Host "This computer is not on the internal network" }
}
```
`Switch` 不仅能让多分支判断的代码更整洁，还自带通配符/正则匹配、全部命中都会执行（除非加 Break），以及自动遍历数组元素这三大特点，在写菜单交互或批量分类判断时比 `If / ElseIf` 强大得多。

> [!TIP]
> `Switch` 自带“遍历数组”功能。
> 如果你传给 Switch 的 $ip 不是单个字符串，而是一个包含多个 IP 的数组（比如 @("10.1.1.5", "192.168.1.10")），你不需要在外面再套一层 ForEach 循环，Switch 会自动把数组里的每个元素拿出来逐一比对，并分别执行对应的分支代码。

### For 语句
`For` 构造执行一系列类似于 `ForEach` 构造的循环。 但是，在使用 `For` 构造时，必须定义发生的循环数，这在希望操作执行特定次数时很有用。 例如，可以在测试环境中创建特定数量的用户帐户。
```Powershell
For($i=1; $i -le 10; $i++) {
   Write-Host "Creating User $i"
}
```
`For` 构造使用初始状态、条件和操作。 在前面的示例中，初始状态为 `$i=1`。 条件为 `$i -le 10`。 指定的条件为 `true` 时，执行 `{}` 代码块，然后 `$i++` i 自加 1。

### 其它循环
`Do..While”、“Do..Until”和“While”`。 所有这些循环语句都会处理脚本块，直到满足条件，但它们在操作方式上各有不同。

#### Do..While
Do..While 构造运行脚本块，直到指定条件不为 true。 此构造保证脚本块至少运行一次。
```Powershell
Do {
   Write-Host "Script block to process"
} While ($answer -eq "go")
```

#### Do..Until
Do..Until 构造运行脚本块，直到指定条件为 true。 此构造保证脚本块至少运行一次。
```Powershell
Do {
   Write-Host "Script block to process"
} Until ($answer -eq "stop")
```

#### While
While 构造运行脚本块，直到指定条件为 false。 虽然它类似于 `Do..While` 构造，但它不能保证脚本块的运行。
```Powershell
While ($answer -eq "go") {
   Write-Host "Script block to process"
}
```

### Break 和 Continue
`Break` 和 `Continue` 是两个可用于修改循环的默认行为的命令。
- **`Break`:** 结束整个循环；
```Powershell
ForEach ($user in $users) {
   $number++
   Write-Host "Modify User object $number"
   If ($number -ge $max) {Break}
}
```
- **`Continue`:** 跳地当前这一次循环，断续下一次循环。
```Powershell
ForEach ($user in $users) {
   If ($user.Name -eq "Administrator") {Continue}
   Write-Host "Modify user object"
}
```

## 导入不同格式的数据
Powershell 脚本可以从文本文件、CSV 文件、XML 文件和 JavaScript 对象表示法 (JSON) 文件导入数据。

### Get-Content
用 `Get-Content` 从文本中检索数据存储在数组中，文本中的每一行为数组中的每一个 `Item(数组项)`。
```Powershell
$computers = Get-Content C:\Scripts\computers.txt
```

可以用 `Get-Content` 从多个路径的文本文件中获取数据，用 `-Include（包含）` 和 `-Exclude（不包含）`参数来进行过滤。
- `-Include`：使用 `-Include` 模式时仅包含指定的条件。
- `-Exclude`: 使用 `-Exclude` 模式时所有文件都会包含，只有那些符合条件会被排除。

可以使用 `-TotalCount` 和 `-Tail` 参数限制使用 `Get-Content` 检索的数据量。 `-TotalCount` 参数指定应从文件开头检索多少行。 `-Tail` 参数指定从文件末尾检索多少行。 例如：
```Powershell
Get-Content C:\Scripts\computers.txt -TotalCount 10
```

### Import-Csv
`Import-Csv` 可以将外部程序导出的 csv 文件导入到 `Powershell` 脚本当中进行逻辑处理。导入的 CSV 文件内容每一行为数组中的数组项，**但是第一行除外**，第一行为标题行，用于命名数组每个项的属性。
```Powershell
$users = Import-Csv C:\Scripts\Users.csv
```

**User.csv 示例数据**：
```csv
First,Last,UserID,Department
Amelie,Garner,AGarner,Sales
Evan,Norman,ENorman,Sales
Siu,Robben,SRobben,Sales
```
- 检索数据:
```Powershell
$Users[2].UserID
```
> [!NOTE]
> 检索数据的**下标/序号**从0开始，如上示例输出：**SRobben**

某些程序通过使用逗号以外的分隔符导出数据。 如果数据使用备用分隔符，则可以使用 `-Delimiter` 参数指定哪个字符。
如果数据文件不包含标题行，则可以使用 -Header 参数为列提供名称。 使用 `-Header` 参数时，文件中的所有行都将成为导入数组中的项。

### Import-Clixml
相比只适合扁平表格的 CSV，XML 能保存包含多个值或嵌套子对象的多层复杂数据。

```Powershell
`$users = Import-Clixml C:\Scripts\Users.xml`
```
这样的语法后，命令会把 XML 文件内容还原成一个对象数组。由于 XML 结构通常比较复杂，直接查看原文件很难弄清有哪些字段，你可以配合 `Get-Member` 命令来查看导入对象的具体属性。
如果只想读取部分数据，可以用 `-First` 参数只提取文件开头指定数量的对象，或用 `-Skip` 参数跳过开头指定数量的对象后再获取剩余内容。

> [!WARNING]
> `Import-Clixml` 名字里的 "Cli"（Common Language Infrastructure），意味着它是 PowerShell 专属的“对象序列化”格式。它只认由 PowerShell 的 Export-Clixml 命令导出的 XML 文件。

通过其它方法可以强制将普通的 `xml` 文件转换为 Powershell 识别的 `xml` 对象。
1. 用 [xml] 类型强制转换:
```Powershell
# 读取并转为 XML
[xml]$myXml = Get-Content "C:\Scripts\config.xml"

# 直接像访问属性一样读取节点
$myXml.configuration.appSettings.add
```

2. 使用 Select-Xml 命令（适合做 XPath 高级查询）:
```Powershell
Select-Xml -Path "C:\Scripts\config.xml" -XPath "/configuration/connectionStrings"
```

### ConvertFrom-Json
Windows Powershell 不支持直接从 `Json` 文件直接导入，需要先配置合 `Get-Content -raw` 以单个字符串的形式读取文件。然后再通过管道传给 `ConvertFrom-Json`。
```Powershell
$users = Get-Content -Raw C:\Scripts\Users.json | ConvertFrom-Json
```

**Invoke-RestMethod:**
可以使用 `Invoke-RestMethod` 直接从 Web 服务查询数据。 `Invoke-RestMethod` 将请求发送到指定的 URL，并从响应中检索数据。 响应中的 JSON 数据会自动转换为对象。 无需使用 `ConvertFrom-Json`。
```Powershell
$users = Invoke-RestMethod "https://hr.adatum.com/api/staff"
```
> [!TIP]
> `Invoke-RestMethod` 还能够处理 XML、RSS 源和 ATOM 源。

## 接收用户输入
和所有脚本接受参数的方式一样，Powershell 也提供与用户交互式的接收用户传过来的参数。

### Read-Host
使用 Read-Host cmdlet 获取用户的输入。然后将用户传过来的值存储在`$answer`变量中，`"How many days"` 是给用户的提示。
```Powershell
$answer = Read-Host "How many days"
```

当使用 Read-Host 显示文本时，总会在文本末尾附加一个冒号 (\:)，果使用 Read-Host 而不显示文本，则不会显示冒号， 可以将 Write-Host 命令与 读取主机 合并，以显示文本并避免追加冒号。
```Powershell
Write-Host "How many days? " -NoNewline
$answer = Read-Host
```

使用 `-AsSecureString` 参数来屏蔽用户在提示符下输入的内容。 当使用此参数时，用户输入的字符将显示为星号（*），并且响应将收集为 SecureString 对象。 对于设置密码等方案，需要 SecureString 对象，其中数据不应作为明文存储在内存中。

### Get-Credential 
当运行脚本需要更高权限的时候，可以通过 `Get-Credential` 获取管理员身份的密码来进行账号的切换。变量里存的是 `System.Security.SecureString` 对象，不是明文密码。
```Powershell
$cred = Get-Credential
Set-ADUser -Identity $user -Department "Marketing" -Credential $cred
```

### Export-Clixml 
`Export-Clixml` 可以将身份凭据存储到文件以便达到重复使用，存储之前凭据对象是加密码的。
```Powershell
$cred | Export-Clixml C:\cred.xml
```
> [!NOTE]
> `Export-Clixml` 存储的身份凭据只能在当前本地计算机内检索和使用。

### SecretManagement
`SecretManagement` 模块，可用于存储和检索凭据。 此方法更适合存储可在多个用户和计算机之间共享的凭据。 `SecretManagement` 模块中包含的 cmdlet 可以从多个机密保管库访问凭据。

在 PowerShell 库 中可以找到 SecretManagement 模块。 可以通过运行以下命令来安装 SecretManagement 模块：
```Powershell
Install-Module Microsoft.PowerShell.SecretManagement
```

> [!NOTE]
> 如果使用 `PSResourceGet`（PowerShell 7.4 及更高版本随附），则也可以使用 `Install-PSResource Microsoft.PowerShell.SecretManagement` 安装模块。

还提供 `SecretStore` 模块，可以使用该模块创建用于存储凭据的本地机密保管库。 然而，与使用 `Export-Clixml` 类似，保管库存储在本地计算机上，并在当前用户上下文中。

### Out-GridView 
`Out-GridView` 主要用于查看数据。 但是，还可以使用 `Out-GridView` 创建简单的菜单选择界面。 当用户在 `Out-GridView` 提供的窗口中进行一个或多个选择时，这些对象的数据要么通过管道进一步传递，要么放入变量中。
```Powershell
$Process = Get-Process
$Selection = $Process | Out-GridView -PassThru
```
上示例，获取进程列表后然后管道传递给 `Out-GridView` 弹出窗口可以选择一行或多行存储在`Selection`变量中，之后可以对这个变量进一步处理。

可以使用 `-OutputMode` 参数控制用户选择的数量：
|Value|Describetion|
|-----|------------|
|`None`|这是不会在管道中进一步传递任何对象的默认值。|
|`Single`|此值允许用户在 `Out-GridView` 窗口中选择零行或一行。|
|`Multiple`|此值允许用户在 `Out-GridView` 窗口中选择零行、一行或多行。 此值等效于使用 `-PassThru` 参数。|

### 脚本的参数传递
Powershell 脚本参数可以和 Powershell Cmdlet 一样的方式接受参数，使用 `Param()` 块来存储参数值的变量。
```Powershell
Param(
   [string]$ComputerName ,
   [int]$EventID
)
```
`Param()` 块中定义的**变量名称=参数名称**，也可以像 `Cmdlet` 一样用 Tab 键补全，使用参数运行脚本的语法为：
```Powershell
.\GetEvent.ps1 -ComputerName LON-DC1 -EventID 5772
```
> [!NOTE]
> 默认情况下，参数是位置参数。 如果未指定参数名称，则按顺序将参数值传递给参数。 例如，脚本名称后面的第一个值放在第一个参数变量中。
> 如果未在脚本中放置 Param() 块，仍然可以使用未命名的参数将数据传递到脚本中。 脚本名称后面提供的值在 $args 数组中的脚本内可用。

#### 设置参数默认值
可为 `Param()` 块中的参数定义默认值。当必须要这个参数时，即使用户没提供脚本运行时会使用默认值。
```Powershell
Param(
   [string]$ComputerName = "LON-DC1"
)
```

#### 要求用户输入
如果用户没有提供参数值，也可以提示输入。 这可确保在你无法指定逻辑默认值时，用户会为参数提供值。
```Powershell
Param(
   [int]$EventID = (Read-Host "Enter event ID")
)
```

## 脚本的错误和故障处理
高效的故障排除使脚本开发更快。 了解错误消息是该故障排除的基础。 对于困难问题，可以使用断点暂停正在运行的脚本并检查变量值。

错误发生时，它们将存储在 `$Error` 数组中。 最近的错误始终在索引零处。往后一步最新的错误消息只需要在最新索引 `+1`。

### 输出脚本调试信息
初学者写脚本排查问题时，常会把所有提示信息都直接输出（比如直接写字符串或用 `Write-Output`）。但在 PowerShell 中，这会带来一个问题：**管道污染**。

PowerShell 把输出分成了多条互不干扰的**输出流（Output Streams）**：
* **成功流（Stream 1，对应 `Write-Output` 或直接输出变量）**：这是**唯一**默认传递给下一条管道命令的数据流。如果你在脚本里用 `Write-Output "正在连接..."`，这句提示文字就会混进你的业务数据里，导致后面的 `Export-Csv` 或 `Where-Object` 报错或结果错乱。
* **其他辅助流（警告、详细、调试、信息、错误）**：专门用来输出提示、状态和排错信息，**不会进入管道**，因此可以在不破坏脚本正常输出结果的前提下帮你定位问题。

#### 四种最常用的输出命令与适用场景

通常会重点对比以下几种输出方式：

| 命令 | 所属流 | 默认是否显示 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **`Write-Host`** | 信息流 (Stream 6) | **是** | 直接在控制台屏幕上显示文字，支持 `-ForegroundColor` / `-BackgroundColor` 改颜色 |
| **`Write-Warning`** | 警告流 (Stream 3) | **是** | 提醒用户出现了需要注意的异常情况，但脚本仍可继续运行 |
| **`Write-Verbose`** | 详细流 (Stream 4) | **否** | 记录脚本执行到哪一步了（面向运维/排错的详细过程日志） |
| **`Write-Debug`** | 调试流 (Stream 5) | **否** | 输出内部变量值或关键节点状态，在 Windows PowerShell 中开启时会暂停脚本以便单步确认 |

#### 逐个理解它们的细节与控制开关：

1. **`Write-Host`（直接写到屏幕）**
   * **特点**：专为“给控制台用户看”而设计，能设置前景色和背景色，常用于交互菜单或搭配 `Read-Host` 提示输入。
   * **局限**：虽然从 PowerShell 5.0 起它可以作为信息流被重定向，但默认总是直接打印在屏幕上，在自动化脚本或无人值守任务中显得杂乱，因此 PowerShell 最佳实践通常建议**用 `Write-Verbose` 替代 `Write-Host` 来写排错/日志信息**。

2. **`Write-Warning`（警告信息）**
   * **特点**：输出带 `WARNING:` 前缀的黄色提示。它的行为由首选项变量 `$WarningPreference` 控制，默认值是 `Continue`（即**显示警告并继续执行**）。
   * **适用**：比如“找不到某个可选配置文件，将使用默认配置继续”。

3. **`Write-Verbose`（详细信息，最推荐的排错手段）**
   * **特点**：由 `$VerbosePreference` 控制，默认值为 `SilentlyContinue`——也就是说**平时正常跑脚本时它完全静默，不会干扰用户**。
   * **如何打开**：排查故障时，在运行命令或脚本后加上公共参数 **`-Verbose`**，就会临时显示所有 `VERBOSE:` 开头的详细信息。或者在当前会话中设置 `$VerbosePreference = 'Continue'`。

4. **`Write-Debug`（调试信息）**
   * **特点**：由 `$DebugPreference` 控制，默认同样是 `SilentlyContinue`（不显示）。
   * **在 Windows PowerShell 中的特殊行为**：当你使用 **`-Debug`** 参数运行脚本/函数时，PowerShell 会把作用域内的 `$DebugPreference` 设为 `Inquire`。这意味着每执行到一行 `Write-Debug`，控制台不仅会显示 `DEBUG:` 消息，还会**暂停脚本并弹出确认提示**（`[Y] Yes [A] Yes to All [H] Halt Command`），让你有机会检查当前状态再决定是否继续往下跑。

#### 实战中最容易踩的坑

很多人在脚本 `.ps1` 里写了 `Write-Verbose "Step 1"`，然后在命令行执行 `.\myscript.ps1 -Verbose` 时却发现提示“找不到名为 Verbose 的参数”或没有任何输出。

原因在于：只有启用了高级函数/脚本特性，PowerShell 才会自动为脚本添加 `-Verbose`、`-Debug`、`-WarningAction` 等**公共参数（Common Parameters）**。

所以你需要在脚本最开头加上 **`[CmdletBinding()]`** 和 **`param()`**：

```powershell
[CmdletBinding()]
param(
    [string]$TargetFolder = "C:\Logs"
)

Write-Verbose "1. 准备检查目录: $TargetFolder"

if (-not (Test-Path $TargetFolder)) {
    Write-Warning "目录不存在，将跳过清理。"
    return
}

$files = Get-ChildItem -Path $TargetFolder
Write-Debug "当前获取到的文件数量为: $($files.Count)"

Write-Verbose "2. 开始输出文件对象到管道..."
Write-Output $files
```

**运行效果对比：**
* **平时正常运行**：`.\Clean.ps1`
  * 只会通过管道输出 `$files`（如果目录不存在则只显示一条黄色警告），界面非常干净。
* **遇到问题要看执行过程**：`.\Clean.ps1 -Verbose`
  * 除了正常结果，还会额外显示 `VERBOSE: 1. 准备检查目录...` 等步骤信息，方便定位卡在哪一步。
* **需要深入看变量值并一步步停下来检查**：`.\Clean.ps1 -Debug`
  * 会在 `Write-Debug` 处显示文件数量，并询问你是否继续执行。


写脚本时**不要用 `Write-Output` 打日志，也尽量少用 `Write-Host` 堆砌调试输出**；学会给脚本加上 `[CmdletBinding()] param()`，然后根据严重程度和需要分别使用 **`Write-Verbose`**（过程跟踪）、**`Write-Debug`**（断点式变量检查）和 **`Write-Warning`**（非致命异常提醒），做到“平时静默干净，排错一键开启”。

### 使用断点
断点可暂停脚本并提供交互式提示。 在交互式提示下，可以查询或修改变量值，然后继续执行脚本。 当脚本不按预期运行时，可以使用断点对脚本进行故障排除。

使用 `Set-PSBreakPoint cmdlet `设置断点。 可以基于脚本行、正在使用的特定命令或正在使用的特定变量来设置断点。

#### 行断点
在脚本的特定行处设置断点：
```Powershell
Set-PSBreakPoint -Script "MyScript.ps1" -Line 23
```

#### 命令断点
特定命令设置断点：
```Powershell
Set-PSBreakPoint -Command "Set-ADUser" -Script "MyScript.ps1"
```

#### 变量断点
特定变量设置断点:
```Powershell
Set-PSBreakPoint -Variable "computer" -Script "MyScript.ps1" -Mode ReadWrite
```

> [!NOTE]
> `-Mode` 变量的参数来确定是要在读取、写入还是同时读取变量值时中断。 有效值为`Read、Write` 和 `ReadWrite`。

## 处理错误
在排除脚本故障时如何控制 PowerShell 命令发生错误时的行为，以及如何正确捕获和处理错误。Powershell 有两种错误类型：**终止错误** 和 **非终止错误**。

|错误类型	|英文名称	|行为|
|-----------|-----------|----|
|终止错误	|Terminating Error|	当前执行流程停止|
|非终止错误	|Non-Terminating Error|	报告错误，但继续执行|

### 全局错误处理策略
`$ErrorActionPreference` 是 PowerShell 内置的全局变量。它决定 PowerShell 遇到非终止错误时应该如何处理。
```Powershell
$ErrorActionPreference = 'Stop'
```

|参数值	|行为|	说明|
|--------|----|-------|
|`Continue`	|继续	|默认值，显示错误并继续执行|
|`SilentlyContinue`|	静默继续|	不显示错误，但记录到 $Error|
|`Ignore`	|忽略|	不显示错误，也不记录到 $Error|
|`Inquire`	|询问	|交互式询问用户如何处理|
|`Stop`	|停止	|将错误转为终止错误|
|`Break`	|中断	|启动 PowerShell 调试器|

### 单条命令的错误处理策略
`-ErrorAction` 是 PowerShell 的通用参数（Common Parameter），别名是 -EA。它与 `$ErrorActionPreference` 使用相同的错误处理值，但区别的是：
- `$ErrorActionPreference`：控制当前作用域内命令的默认错误行为。
- `-ErrorAction`：只针对指定命令有效，优先级高于 `$ErrorActionPreference`。如果同时设置，会覆盖全局作用域。

```Powershell
$ErrorActionPreference = 'Continue'

Get-Item "C:\NotExist\File.txt" -ErrorAction Stop

Write-Host "后续代码"
```
> [!NOTE]
> 因为设置了 `-ErrorAction Stop`，即使全局策略是 Continue，这条命令仍会产生终止错误。

## 函数和模块
函数是可复用的代码，函数解决的是避免在整个脚本中使用重复的代码，函数接收参数的方式和脚本一样使用 `Param()` 块。
```Powershell
Function Get-SpecEventLog {
  param(
    [String]$LogType,
    [String]$LogLevel,
    [int]$Lines
  )
  Get-SpecEventLog -LogName $LogType -EntryType $LogLevel -Newest $Lines
}
```
在脚本中调用函数：
```Powershell
Get-SpecEventLog -LogType System -LogLevel Error -Lines 10
```

### 变量范围
Powershell 变量具有特定的作用域，用于限制它们与其他作用域的交互方式。

|作用域|描述|
|:------|:----|
|`Global`|全局变量，在 Powershell 窗口内声明的变量，在 Powershell 窗口都可以使用该变量。|
|`Script`|脚本内声明的变量，所有脚本内可以使用该变量，但如果和 `Global` 同名，脚本会创建新变量并且脚本声明的变量优先。|
|`Function`|函数内声明的变量，只会在该函数内生效，如果与 `Global` 和 `Script` 变量同名并且函数内声明的优先。|

> [!NOTE]
> 应避免不同的作用域范围，使用相同的变量。

- 除了可以查看不同作用域的变量外，还可以修改不同作用域的变量：
```Powershell
$script:var = "Modified from function"
```
> [!NOTE]
> 应该避免修改作用域范围外的变量，可以使用函数返回变量。

```Powershell
Return($users)
```

### 创建模块
可以把脚本变成模块在不同脚本之间共享函数，将函数放入模块后，可以像 `Cmdlet` 一样使用，与内置Windows模块一样，模块在需要函数时也会自动加载。

将己有函数的脚本文件重命名为 `.psm1 ` 模块文件。`$env:PSModulePath` 环境变量可以查看模块加载路径。

> [!WARNING]
> 不能直接将**模块文件**放置在**模块目录**中，必须创建与该模块文件同名的子文件夹，并将模块文件放入该子文件夹内。

### 导入脚本
将其它来源的脚本导入到当前脚本，可以获得导入其它来源脚本的功能和函数，也可以在 Powershell 提示符窗口内导入其它来源的脚本，包含函数的脚本文件将函数加载到内存中。一般脚本执行完成后函数会直接从内存中删除，但使用导入的方式，函数会保留在内存中。

```Powershell
. D:\PowershellScript\Other-Funtions.ps1
```

## 数组、哈希表
数组和哈希表可以存储比简单变量更复杂的数据结构，使脚本完成更复杂的任务。

### 定义数组
数据是一种数据结构，普通的变量只能装一个值，如：`$Computer = LD-1` 而数组是按顺序存储多个值，如放一批服务器名和一组IP地址，或都直接通过命令获取返回的多条结果。

- 在 PowerShell 中，只要用英文逗号 , 把值隔开，它就会自动变成一个数组：
```Powershell
$computers = "LON-DC1", "LON-SVR1", "LON-CL1"
```
- 创建一个空数组 `@()`:
  如果你在脚本开头还不知道具体有哪些数据，想先建一个“空盒子”，等后面跑循环时再往里塞数据。
```Powershell
$newUsers = @()
```
- 可以将只包含一个值的变量强制转换成数组，其后可以在这个数组变量内添加数组项：
```Powershell
[array]$computers="LON-DC1"
```
- 使用范围运算符`(..)`生成顺序的整数数组：
```Powershell
$numbers = 1..10
```

### 操作数组
在脚本某处需要引用数据变量中的值，可以访问全部，也可以访问其中某个数组项。若要访问数组中的所有数组项直接使用变量名即可。

- 按索引访问数组项，数组的索引位置从**0**开始：
```Powershell
$users[0]
```

- 向数组添加新项，以下示例将存储在 `$user1` 中的用户帐户添加到 `$users` 数组中：
```Powershell
$users = $users + $user1
```

- 查看数组中可以执行的操作，一般是对 **数组项** 的方法和属性：
```Powershell
$files | Get-Member
```

- 只是查看 **数组对象** 的方法和属性：
```Powershell
Get-Member -InputObject $files
```

> [!WARNING]
> 这里有一个很重要的区别：`$files | Get-Member` 这里通过管道方式查看可操作的方法和属性是 **数组变量中每个数组项**， `Get-Member -InputObject $files` 这里是查看 **数组变量** 可执行的操作方法和属性。

### 使用数组列表
Windows Powershell 默认创建的数组类型是固定大小的数组，如果需要向数组内添加新的数组项时，每次会使用新的数组项重新创建数组对象，比如：
```Powershell
$IPAddress = "192.168.122.2", "192.168.122.3"
$IPAddress = $IPAddress + "10.96.12.33"
```
对于小的数组这种性能开销可以忽略，但是遇到有几千个数组项要逐个添加，那对性能是一笔不小的开销。若要解决数组的缺点，可以使用数组列表，数组列表的大小是不固定的，它有添加和删除的方法。

- 创建数组列表：
```Powershell
[System.Collections.ArrayList]$computers = "LON-DC1","LON-SVR1","LON-CL1"
```

- 创建空数组列表，准备后续使用：
```Powershell
$computers=New-Object System.Collections.ArrayList
```

- 使用添加和删除方法操作数组列表：
```Powershell
[System.Collections.ArrayList]$computers = "LON-DC1","LON-SVR1","LON-CL1"
[void]$computers.Add("LON-CH2")
Write-Host "删除之前的值："$computers
$computers.Remove("LON-DC1")
Write-Host "删除之后的值：" $computers
```
> [!NOTE]
> `ADD` 方法会将新添加数组项的索引号作为整数返回并且在控制台输出，通过添加 `[void]` 可以取消返回索引号。

- 根据索引号删除：
```Powershell
$computers.RemoveAt(1)
```

**新版本 Powershell `ArrayList` 己弃用，改用泛型列表`List[]`，使用 `ADD` 方法时不需要通过 `[void]` 来取消返回索引号:**
- `[System.Collections.Generic.List[string]]::new()` 用于字符串列表;
- `[System.Collections.Generic.List[int]]::new()` 整数列表。

```Powershell
$computers = [System.Collections.Generic.List[string]]::new()
$computers.Add("LON-DC1")
$computers.Add("LON-SRV1")
```

### 哈希表
哈希表与数组的概念类似，都是可以存储多个项，但不同于数组使用索引号检索数据，哈希表使用键值对来存储数据，通过键名来检索值，并且键名是唯一的标符。

- 创建哈希表：
```Powershell
$server = @{"LON-DC1" = "192.168.0.10"; "LON-SRV1" = "192.168.0.11"}
```

- 默认情况下哈希表没有进行排序，使用 `[ordered]` 对哈希表进行排序:
```Powershell
$servers = [ordered]@{"LON-DC1" = "192.168.0.10"; "LON-SRV1" = "192.168.0.11"}
```

- 添加和删除哈希表的项使用 `Add` 和 `Remove` 方法：
```Powershell
$servers.Add("LON-SRV2","172.16.0.12")
$servers.Remove("LON-DC1")
```

- 使用数组表示法添加或更新值：
```Powershell
$servers["LON-SRV3"] = "172.16.0.13"
```
> [!TIP]
> `Add` 和数组表示法不同的是，如果 `Add` 添加时键名己经存在会引发无法更新错误，而数组表示法无论哈希表的键名是否存在，都会添加或更新键值对。

- 同样也可以用这个方法：
```Powershell
$servers."LON-SRV2"="172.16.0.100"
```

## PowerShell 管道
PowerShell 管道的概念几乎和 Linux 概念一样，区别的是 PowerShell 管道流输出的是对象，对象有它的方法和属性，Powershell 管道用 `|` 分隔，前面一条命令的结果作为管道下一条命令的输入，管道由多个 Powershell 命令链组成。

- 使用 `Get-Member` 查看可以操作的对象成员：
```Powershell
Get-Service | Get-Member
```
**对象成员组成：**
- 属性（Properties）：属性存储了对象的数据或状态。
- 方法（Methods）：方法是对象可以执行的动作或函数。
- 事件（Events）：当特定情况发生时触发的通知（例如文件被修改、计时器到期），通常在编写高级监控脚本或 GUI 界面时使用。

### 控制管道输出格式
PowerShell 提供了多种控制管道输出格式的方法。 输出的默认格式取决于输出中存在的对象和定义输出的配置文件。

- Format-Table (别名：ft) —— 表格形式（最常用）: 以表格形式输出，适合属性较少、需要横向对比的数据。
  - `-AutoSize`: 可根据数据的宽度来调整列的大小和数量;
  - `-HideTableHeaders`: 输出时会移除表头；
  - `-Wrap`：超出列宽的文本换行到下一行。
```Powershell
# 只显示进程名、ID 和内存占用，并自动调整列宽、允许换行
Get-Process | Format-Table -Property Name, Id, WorkingSet -AutoSize -Wrap
```
- Format-List (别名：fl) —— 列表形式：以“属性名 : 值”的垂直列表形式输出。当对象属性很多，或者表格装不下时非常有用。
```Powershell
# 查看某个进程的所有详细属性（使用 * 通配符）
Get-Process -Name explorer | Format-List -Property *
```
- Format-Wide (别名：fw) —— 宽列表（多列）形式：只显示对象的单个属性，并将其平铺在多列中（类似于 CMD 的 dir /w），适合快速浏览大量对象名称。
  - `-Column`: 显示列数。
  - `-AutoSize `: 自动调整列的大小和数量，但不能同时和 `-Column` 使用。
```Powershell
# 以 4 列形式显示当前目录下的文件/文件夹名
Get-ChildItem | Format-Wide -Property Name -Column 4
```
- Format-Custom (别名：fc) —— 自定义视图：根据预先定义的视图或对象结构以树状形式输出（较少手动直接调用，通常用于展示深层嵌套对象）：
```Powershell
Get-Process -Name explorer | Format-Custom -Depth 1
```

### 管道对象属性的排序和分组
Powershell 有时会按特定的命令进行排序输出，如：`Get-Process` 和 `Get-Service` 会按字母排序，`Get-EventLog` 会按时间排序，有时需要不按默认的方式排序 `Sort-Object` 可以完成不同的排序操作。

#### Sort-Object
`Sort-Object` 命令接受一个或多个要排序的属性名称。默认排序方式是升序，如果要反序使用 `-Descending`，如果指定多个属性排序，会从第一个然后每二个以此类推。
```Powershell
Get-Process | Sort-Object -Property CPU,ProcessName  -Descending
```
- 使用哈希表达式：
```Powershell
Get-Process | Sort-Object -Property @{Expression = "Status"; Descending = $true}, @{Expression = "Name"; Descending = $false}
```

#### 按属性进行分组
`Format-List`、`Format-Table` 和 `Format-Wide` 格式化输出控制支持一个参数 `-GroupBy` 通过指定对象属性来对对象进行分组显示。
```Powershell
Get-NetTCPConnection | Sort-Object -Property OwningProcess,LocalAddress -Descending | Format-Table -GroupBy OwningProcess
```

### 计量管道对象
`Measure-Object` 命令可以接受集合中的任何对象。 默认情况下，该命令会对集合中的对象数进行计数，并生成包含计数的测量对象。它仅接受一个 `-Property` 并且该属性必须是数值类型。

- `Sum`: 计算总合；
- `Minimum`: 最小值;
- `-Maximum`: 最大值；
- `-Average`: 平均值；
- `-StandardDeviation`: 计算指定数值属性的标准偏差;
- `-AllStats`: 同时计算所有数值统计信息，相当于指定 `-Sum、-Average、-Maximum、-Minimum` 和 `-StandardDeviation`。

以下命令计算文件夹中的文件数，并显示文件大小的最小、最大和平均值：
```Powershell
Get-ChildItem -File | Measure -Property Length -Sum -Average -Minimum -Max
```

### 选择管道对象
`Select-Object` 可以限制管道中命令的输出，支持指定 **头(`-First`)、尾(`-Last`)和跳过(`-Skip`)**来控制输出的数量。

- 选择最小使用虚拟内存(VM)的前10的进程：
```Powershell
Get-Process | Sort-Object –Property VM | Select-Object –First 10
```

- 选择按名字排序，列出最后10个正运行的服务：
```Powershell
Get-Service | Sort-Object –Property Name | Select-Object –Last 10
```

- 选择CPU使用量最少的5个进程，并跳过最少的那个进程：
```Powershell
Get-Process | Sort-Object –Property CPU –Descending | Select-Object –First 5 –Skip 1
```

- 如果传递给 `Select-Object` 的对象集合的某些成员具有重复的名称和值，并且添加了 `-Unique `参数，则 `Select-Object `仅返回其中一个重复的对象。
```Powershell
Get-NetTCPConnection -State Established | Sort-Object -Property OwningProcess -Descending | Select-Object -Property OwningProcess -Unique
```

### 创建和计算属性
`Select-Object` 可以通过哈希表创建自定义属性和计算属性，每个自定义属性有它的 **标签(Lable)/名称(Name)** 和 **计算属性的表达式 expression**,通过哈希表创建自定义属性时必须遵守以下规范:

- `label、l、name` 或 `n`。 这指定计算属性的标签或名称。
-  `expression` 或 `e`。 这将指定设置计算属性值的表达式。

1. 查看当前连接状态，并且自定义输出的属性：
```Powershell
Get-NetTCPConnection -State Established | Select-Object -Property LocalAddress,@{n="本地端口";e={$PSItem.LocalPort}},@{n="远程地址";e={$PSItem.RemoteAddress}},@{n="远程端口";e={$PSItem.RemotePort}}
```

2. 计算虚拟内存属性：
```Powershell
Get-Process | Sort-Object -Property VirtualMemorySize -Descending | Select-Object -Property ProcessName,@{n="虚拟内存(MiB)";e={$_.VM/1024/1024/1024}}
```

3. 格式化小数点:
```Powershell
Get-Process | Sort-Object -Property VirtualMemorySize -Descending | Select-Object -Property ProcessName,@{n="虚拟内存(MiB)";e={'{0:N2}' -f ($_.VM / 1024 / 1024 /1024)}},@{n="句柄数";e={$PSItem.Handles}},@{n="CPU分片(秒)";e={$PSItem.CPU}} -First 30
```
> [!TIP]
> `{0:N2}` 的含义：把后面第 0 个值格式化为数字（N），保留 2 位小数，并自动加千分位逗号。

### 筛选管道对象
`Where-Object` 指定各种条件来从管道中筛选出对象。同于使用 `Select-Object` 从集合中选择多个对象，因为它提供了更大的灵活性。借助这种新技术，可以根据几乎任何复杂程度的条件保留或删除对象。

`Where-Object` 通过比较运算符将对象的特定属性与指定的值进行比较。如果比较为 true，则 PowerShell 将保留对象，如果比较为 false，则将其删除。

**比较运算符:**
|运行符|描述|
|:----|:----|
|`-eq`|相等|
|`-ne`|不相等|
|`-gt`|大于|
|`-lt`|小于|
|`-le`|小于或等于|
|`-ge`|大于或等于|

> [!TIP]
> 字符串比较不区别大小写，要区分大小写加上*c*: `-ceq`、`cne`。

`-like` 运算符和 `-eq` 类似，但该运算符支持在字符串比较中使用 **?** 和 "*"(通配符)"。 区别大小写同样使用 `-clike`。

```Powershell
100 -gt 10
True
'hello' -eq 'HELLO'
True
'hello' -ceq 'HELLO'
False
```

### 基本筛选器语法
Where-Object 命令及其别名Where具有两种语法形式：基本和高级（分别在 Microsoft 文档中称为 simplified 语法和 scriptblock 语法）。

可以以 `Where` 别名或完整 `Where-Object` 命令开头，紧接跟上要对比的属性，然后跟上一个比较运算符，最后跟上需要比较的值:
```Powershell
Get-Service | Where Status –eq Running
```
> [!NOTE]
> 基本语法的限制：
> 只能对单个比较使用基本语法，不能将基本语法用于复杂表达式。

### 高级筛选器语法
`Where-Object` 的高级语法（在Microsoft文档中也称为`scriptblock`语法）使用过滤器脚本。 筛选器脚本是一个脚本块，其中包含比较操作，并通过`-FilterScript`参数进行传递。
```Powershell
Get-NetTCPConnection | Where-Object -FilterScript { $_.State -eq 'established'}
```

- 多条件组合支持逻辑运算`-and`和`-or`：
```Powershell
Get-WinEvent -LogName Security -MaxEvents 100 |
Where { $PSItem.Id -eq 4672 -and $PSItem.LevelDisplayName -eq 'Information' }
```

### 访问 True 或 False 属性
筛选器通过比较运算符产生的结果只有 `True` 或 `False` ，如果属性本身就是 `True` 或 `False` 无需显示比较运算，可以直接用布尔值比较：
```Powershell
Get-Process | Where-Object -FilterScript { $_.Responding -eq $True }
```

- 反转逻辑:
```Powershell
Get-Process | Where-Object -FilterScript { -not $_.Responding }
```

- 访问嵌套属性：
```Powershell
Get-Process | Where-Object { $PSItem.Name.Length -gt 7 }
```

### 管道枚举对象
枚举的概念：用一句话概括：对一堆对象（集合）里的每一个对象，一次只拿出一个来执行同样的操作。
在 PowerShell 里，管道`（|）`传过来的通常不是单个东西，而是一批对象（比如几十个进程、几百个文件）。当你希望针对其中的每一个对象单独做某件事时，这个过程就叫枚举。
大多数情况下，PowerShell 会“默默”帮你完成枚举，不需要你显式写循环，例如，你想关掉电脑上所有正在运行的记事本进程，可以直接写:
```Powershell
Get-Process -Name Notepad | Stop-Process
# 或者更简单：
Stop-Process -Name Notepad
```

虽然很多 `Cmdlet` 自带批处理能力，但以下一些场景还是要显示通过枚举处理：
1. 没有对应的 cmdlet，必须直接调用对象的方法（Method）;
2. 需要把当前对象放进更复杂的操作里;比如要针对每个对象同时做好几步操作、打印自定义信息、或者根据条件动态拼参数传给命令。
3. 负责显式枚举的核心命令：`ForEach-Object`，`PowerShell` 里在管道中做枚举，用的就是 `ForEach-Object`（常见别名：`ForEach` 或 `%`）。它每从管道接到一个对象，就把操作执行一遍，并可以用 `$PSItem`（或简写 `$_`）来指代“当前正在处理的这一个对象”。

#### 基本语法
基本语法也称「简化语法」，目的是在管道中用尽可能短的写法，对每个对象读取一个属性或调用一个方法。

在 PowerShell 里，对象的属性和方法统称为成员（Member），所以用的是 `-MemberName` 参数，以下三种写法等效：

```Powershell
# 完整写法
Get-ChildItem -Path C:\Encrypted\ -File | ForEach-Object -MemberName Encrypt

# 省掉参数名 + 用 ForEach 别名
Get-ChildItem -Path C:\Encrypted\ -File | ForEach Encrypt

# 最短写法：用 % 别名
Get-ChildItem -Path C:\Encrypted\ -File | % Encrypt
```

- 方法需要传参数，用`用 -ArgumentList`:
```Powershell
# 完整写法
"Microsoft.PowerShell.Core" | ForEach-Object -MemberName Split -ArgumentList "."

# 位置简写（省略 -MemberName 和 -ArgumentList）
"Microsoft.PowerShell.Core" | foreach Split "."
```

> [!NOTE]
> 基本语法限制：只能访问一个属性或调用一个方法，不能用 `-and` 和 `-or` 进行逻辑运算，也不能运行任何其它命令。

#### 高级语法
高级语法也称脚本块`(ScriptBlock)`语法，它比简化语法提供了更多的灵活性和功能性，`ScriptBlock` 可以访问多个 `Member` 对象成员、一个或多个命令。
```Powershell
Get-ChildItem -Path 'D:\Desktop\PSTest\' -File | ForEach-Object -Process { $PSItem.Encrypt() }
```
> [!NOTE]
> `-Process` 参数后面接受的是脚本块`(ScriptBlock)`管道里每传来一个对象，它就执行一次，`$_` 和 `$PSItem`：这两个内置变量完全等价，都代表“当前正在处理的这一个对象”。脚本块里能写任意代码：可以只有一条命令，也可以用分号或换行连续写多条命令、加 if 判断、调用多个方法等。

- **范围运算符重复执行:**
```Powershell
1..100|ForEach-Object -Process { Get-Random }
```

- **开始和结束块：** 
  - `-Begin { ... }`：在处理第一个对象之前，只运行 1 次。
  - `-Process { ... }`：每来一个对象，运行 1 次。
  - `-End { ... }`：在处理完最后一个对象之后，只运行 1 次。

```Powershell
Get-ChildItem -Path D:\Desktop\PSTest\ -File | ForEach-Object -Begin { "读取文件开始: $(Get-Date)" } -Process {$_.Name} -End {"读取文件结束: $(Get-Date)"}
```

#### 并行枚举
`-Parallel` 参数允许同时处理多个管道对象，而不是一次处理一个。 `-Parallel` 参数需要 PowerShell 7.0 或更高版本-它在 Windows PowerShell 5.1 中不可用。
```Powershell
1..5 | ForEach-Object -Parallel { "Processing $_" }
```
> [!NOTE]
> 默认情况下， `ForEach-Object -Parallel` 最多同时运行五次迭代。 使用 `-ThrottleLimit` 参数控制并发脚本块的最大数目。

```Powershell
Get-Content servers.txt | ForEach-Object -Parallel {
    Test-Connection -ComputerName $_ -Count 1
} -ThrottleLimit 10
```
- 变量传递到脚本块:
  并行脚本块在单独的运行空间中运行，无法直接从调用方作用域访问变量。 使用 $using: 范围修饰符传入外部变量：
```Powershell
$logPath = "C:\Logs"
Get-ChildItem $logPath -File | ForEach-Object -Parallel {
    $path = $using:logPath
    Move-Item $_.FullName -Destination "$path\Archive\$($_.Name)"
}
```

**其它参数:**
- `-TimeoutSeconds`（超时保护）：防止某个任务卡死导致整条命令无限期挂着。
- `-AsJob`（放到后台跑）：加上 -AsJob 后，命令会作为 PowerShell 后台作业运行，立刻把命令行还给你。后续可以用熟悉的作业命令查看和取结果：`Get-Job、Receive-Job、Remove-Job`。

### 将管道数据写入到文件
PowerShell 提供了多种将输出写入文件的方法，`Out-File` 命令可以接受来自管道的输入，并将该数据以文本的方式写入文件。

```Powershell
Get-Service |
Sort-Object –Property Status, Name |
Select-Object –Property DisplayName,Status |
Out-File –FilePath ServiceList.csv
```

- `ConvertTo-Csv` 转换为 `csv` 格式：
  `ConvertTo-Csv` 接收来自上一条命令作为输入，转换之后输出到管道中，最后由 `Out-File` 写入到文件。
```Powershell
Get-Service | ConvertTo-Csv | Out-File Services.csv
```

- `Export-Csv` 转换之后直接写入文件：
  导出命令，如 `Export-Csv`，将 `ConvertTo` 的功能与诸如 `Out-File` 之类的命令结合在一起。 导出命令通常不会将任何输出放入管道中。 因此，导出命令运行后，屏幕上不会显示任何内容。
```Powershell
Get-Service | Export-Csv Services.csv
```

> [!NOTE]
> `CSV` 和 `XML` 都支持 `ConvertTo` 和 `Export` 转换/导出，但 `JSON` 和 `HTML` 只支持 `ConvertTo`。

### 控制输出选项
PowerShell 提供用于控制输出的各种其他选项。如控制滚动输出，将输出数据传递给打印机。

- 控制分页输出：
```Powershell
Get-NetTCPConnection | Out-Host -Paging
```

- 传递给打印机：
```Powershell
Get-NetTCPConnection | Out-Printer
```

### 管道参数绑定
当两个命令用 `|` 连在一起时，后面的命令到底是怎么“默默接住”前面传过来的数据的。先看示例：
```Powershell
Get-ADUser -Filter {Name -eq 'Perry Brill'} | Set-ADUser -City Seattle
```

仔细看右边的 `Set-ADUser`：
- 表面上，你只传了 1 个参数：`-City Seattle`（把城市改成西雅图）。
- 你没告诉它要改哪个用户！ 如果单独运行 `Set-ADUser -City Seattle`，它根本不知道该改谁，你必须显式写 `-Identity PerryBrill`。
- 但放到管道后面，它却成功改了 Perry Brill 的城市。

原因很简单：实际运行时，`Set-ADUser` 其实收到了 2 个参数：
- 你肉眼能看到的 `-City Seattle`；
- PowerShell 在幕后“偷偷”从管道里接过来、塞给它的隐形参数（来自左边 `Get-ADUser` 输出的用户对象）。

把上面那个“幕后塞参数”的过程起个正式名字，就叫管道参数绑定。当你用 | 把命令 A 和命令 B 连在一起时，PowerShell 会拿着命令 A 的输出，自动决定把这份数据塞进命令 B 的哪一个参数里。

PowerShell 一共有两种匹配规则，而且有严格的先后顺序：
1. 第一种：`ByValue`（按值绑定）—— 永远最先尝试！
    - 先看“类型”对不对得上。比如左边吐出来一个 AD 用户对象，右边刚好有个参数允许按值接收 AD 用户对象，就直接塞进去，任务完成。
2. 第二种：ByPropertyName（按属性名绑定）—— 只有 `ByValue` 失败了才用！
    - 如果类型对不上（`ByValue` 行不通），PowerShell 才会退而求其次，去检查左边对象的属性名，看看有没有跟右边命令的参数名同名的，按名字对号入座。

#### 属性重命名
当输出对象的属性与输入对象的的参数没匹配时，需要用到 `Select-Object` 对属性进行重命名。

```Powershell
Get-ADComputer -Filter * | Test-Connection
```
如上示例，没有哪个 `Test-Connection` 参数与 `Get-ADComputer` 的输出属性名称相匹配。查看输出`Get-ADComputer | Get-Member 和Get-HelpTest-Connection`，你会看到你需要将`Get-ADComputer`的`Name`属性与`Test-Connection`的`-ComputerName`参数进行匹配。 可以通过使用`Select-Object`，将`Get-ADComputer`命令的`Name`属性名称更改为`ComputerName`，然后将结果传递给`Test-Connection`。 以下命令有效：

```Powershell
Get-ADComputer -Filter * | Select-Object @{n='ComputerName';e={$PSItem.Name}} | Test-Connection
```

#### 括号内命令传递
还有一种方法将一个命令的结果作为另一个命令参数的的值，可以使用括号来完成。括号括起来的是执行的命令，与数学运算一样，括号内的命令优先执行，然后插入到基它位置作为其它命令接受参数的值。

```Powershell
Get-ADGroup "London Users" | Add-ADGroupMember -Members (Get-ADUser -Filter {City -eq 'London'})
```

#### 展开属性值
`Powershell Cmdlet` 执行之后生成结果的数据类型为对象，对象是数据在内存中抽象的集合，有自己的属性和方法。但如果传递给另一个命令作为参数接收的值要求是纯值，就直接会报错。
```Powershell
# 正确写法：使用 -ExpandProperty 展开 Name 属性的值
Get-Service -ComputerName (Get-ADComputer -Filter * | Select-Object -ExpandProperty Name)
```

# PowerShell "PSProvider" 和 "PSDrive"
`PowerShell Provider` 把 Windows 里各种长得完全不一样的系统数据（比如注册表、环境变量、数字证书、Active Directory），抽象成 Windows 平台熟悉的文件夹概念。
- 数据存储`（Data Store）`：存放系统数据的任何地方。
- 提供程序（`Provider / PSProvider`）：本质上是一个 `.NET` 程序。没有它的话，管硬盘要用一套命令、管注册表要另一套命令、管环境变量又要第三套命令。它负责访问数据存储的统一接口。
- 驱动器（`PSDrive`）：访问数据存储的具体入口。
使用 `Get-PSProvider` 和 ` Get-PSDrive` 可以查看相关信息。因为底层统一了概念，你在哪里都能用同一套命令（微软叫 `Provider cmdlets`）:

```Powershell
# 列出注册表
Get-ChildItem HKCU:\AppEvents\EventLabels\

# 列出当前系统环境变量
Get-ChildItem Env
```

## 系统内置 Get-Provider 字段结构
|Name|Capabilities|Drives|
|:---|:-----------|:-----|
|Registry|ShouldProcess, Transactions|{HKLM, HKCU}|
|Alias|ShouldProcess|{Alias}|
|Environment|ShouldProcess|{Env}|
|FileSystem|Filter, ShouldProcess, Credentials|{C, D, E, F}|
|Function|ShouldProcess|{Function}|
|Variable|ShouldProcess|{Variable}|
|Certificate|ShouldProcess|{Cert}|
|WSMan|Credentials|{WSMan}|

### 能力 (Capabilities) 字段
- `ShouldProcess`: 支持 `-WhatIf`（只预演不真执行）和 `-Confirm`（执行前问你“确定吗？”）。
- `Transactions`: 事务原子性，要么全部成功，要么失败回滚，没有要么一些成功一些失败中间态。
- `Filter`: 支持过滤芯条件。
- `Credentials`: 支持以不同的用户执行，切换用户凭据。
- `Include`: 筛选查询时，按名称只“保留/选中”匹配的项（支持通配符 `*、?`）。
- `Exclude`: 跟 Include 相反：按名称跳过/过滤掉匹配的项（也支持通配符）。
- `ExpandWildcards`: 允许在路径里直接写通配符比如 `C:\Users\*\Desktop）`。

在实际写脚本的过程中，如果命令 `-Credential、Include` 之类参数结果报错了，先 `Get-PSProvider` 查看对应的 `Drives` 是否支持这个能力。

## 如何使用帮助
用 `Get-PSProvider` 只能看到当前已加载的 Provider。很多第三方或系统功能模块自带 Provider，必须加载那个模块后才会冒出来。
  - 比如：Active Directory 的 Provider 默认不在列表里，只有你执行了 `Import-Module ActiveDirectory`（或者直接跑了一个 AD 命令触发自动加载）之后，它才会出现。

### 查看使用帮助说明
很多 Provider 自带帮助文档，完整命名规则是 `about_<名字>_Provider`：
- 按完整名字查:
```Powershell
Get-Help about_FileSystem_Provider
```

- 直接列出所有 Provider 帮助:
```Powershell
Get-Help * -Category Provider
```

- 简写:
```Powershell
Get-Help FileSystem
Get-Help Registry
``

- 查找所有与 `Provider` 搭配的命令：
```Powershell
Get-Command *-Item,*-ItemProperty
```

