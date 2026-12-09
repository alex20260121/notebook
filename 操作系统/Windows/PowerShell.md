# Windows PowerShell
PowerShell 是一种自动化解决方案，由命令行 shell、脚本语言和配置管理框架组成。

## 命令行
Windows PowerShell 取代了 Windows 命令行接口 (cmd.exe) 及其批处理文件脚本语言的有限功能。 PowerShell 接受并返回 .NET 对象，其中包括：
- 命令行历史记录。
- Tab 自动补全和预测。
- 支持命令和参数别名。
- 链接使用管道功能的命令。
- 可靠的控制台内帮助系统

> [!NOTE]
> `Windows Powershell`只能在`Windows`操作系统内运行，而`Powershell`可以在`MacOs`、`Linux`、`Windows`不同平台运行，`Powershell`使用 .NET Core 实现。

## 脚本语言
`Windows Powershell`脚本简单来说，就是和`Linux`类似，由不同的`Powrshell`命令组成。

## 配置管理框架
PowerShell 中的配置管理框架主要指 DSC（Desired State Configuration，期望状态配置），这是微软官方的声明式配置管理平台。

### 核心概念
声明式 vs 命令式：
- 命令式: 告诉系统怎么做(一步一步执行命令)。
- 声明式（DSC）：告诉系统"要什么状态"，系统自动判断并达成。

## 执行策略
PowerShell 中的执行策略，用于控制 PowerShell 加载配置文件和运行脚本的条件。 此功能有助于防止恶意脚本的执行。

> [!TIP]
> 用户无法执行脚本，但可以通过在命令行中输入脚本内容来绕开策略。

### 作用域（Scope）
|作用域|说明|
|------|----|
|`MachinePolicy`|	通过组策略（GPO）为计算机所有用户设置|
|`UserPolicy`|	通过组策略（GPO）为当前用户设置|
|`Process`|	仅对当前 PowerShell 会话进程有效（保存在环境变量 $env:PSExecutionPolicyPreference 中，关闭窗口即失效）|
|`CurrentUser`|	仅对当前登录用户有效（修改无需管理员权限）|
|`LocalMachine`|	对本机所有用户有效（Set-ExecutionPolicy 的默认作用域，修改需要管理员权限）|

### 常见执行策略
|策略|	说明|
|----|------|
|`Restricted`	|默认策略，不允许运行任何脚本（Windows 客户端）
|`AllSigned`	|只能运行由可信发布者签名的脚本
|`RemoteSigned`|	本地脚本可运行，下载的脚本需要签名（推荐）
|`Unrestricted`|	允许运行所有脚本（会有警告）|
|`Bypass`	|不阻止任何脚本，无警告|
|`Default（默认）`|	最常用的开发配置|
|`Undefined`|表示当前作用域（Scope）没有设置执行策略，如果所有作用域均为 Undefined，则 Windows 客户端实际生效的策略为 Restricted，Windows Server 为 RemoteSigned|

- 查看当前作用域的执行策略：
```Powershell
Get-ExecutionPolicy
```

- 查看所有作用域的执行策略：
```Powershell
Get-ExecutionPolicy -List
```

- 设置执行策略:
```Powershell
Set-ExecutionPolicy -ExecutionPolicy <PolicyName>
```

## 语法
`Powershell`的命令语法结构结组成："动词+名词"。如: `Get-NetTCPIP`：**Get**为动词，**NetIPaddress**为名词。名词部分指示该 cmdlet 影响的资源或对象的类型。如`Service`是 windows 服务，`Process`是 windows 进程。

### 参数格式
参数修改 cmdlet 执行的操作。 可不为 cmdlet 指定参数或为其指定一个参数或多个参数。

参数名称以短划线 (-) 开头。 空格用于分隔要从参数名称传递的值。 如果传递的值包含空格，需要用引号将文本引起来。 某些参数接受多个值，这些值必须用逗号分隔（不含空格）。

### Tab补全
这个功能就类似`Linux`操作系统的补全功能了。输入 cmdlet 或参数的几个字符，然后按 Tab 键。 PowerShell 根据输入的内容自动提供缺少的名称部分。

Tab 自动补全甚至可以使用通配符。 如果知道某个 cmdlet 在服务上运行，但不确定需要哪个 cmdlet，在控制台中输入文本 *-service ，然后按 Tab 键查看名称中包含文本 -service 的所有 cmdlet。

## 帮助主题
主题：是 PowerShell 的概念文档，解释核心概念、设计理念和最佳实践，而不是具体命令的用法，与 `Get-Help <命令>` 的区别：后者告诉你"怎么用这个命令"，而 `about_*` 告诉你"这个功能背后的原理"

- 查看完整的帮助主题:
```Powershell
Get-Help about*
```

- 查看某个帮助主题，如有关cmdlet参数的主题:
```Powershell
Get-Help about_CommonParameters
```

- 联机查看主题：
```Powershell
Get-Help about_CommonParameters -Online
```

- 新窗口中查看主题：
```Powershell
Get-Help about_CommonParameters -ShowWindow
```

## Get-Command 和 Get-Help
cmdlet 太多肯定无法记住所有命令，`Powershell`内置了查找帮助相关的命令来辅助该如何使用这些`cmdlet`。

### 模块
模块是一组相关的 PowerShell 功能，它们被捆绑在一起形成一个单元。可以将它们视为托管多个 cmdlet 的容器。 模块有助于将 cmdlet 组织到可分发单元中。

- 检索当前可用的模块:
```Powershell
Get-Module -ListAvailable
```
- 加载模块:
```Powershell
Import-Module <模块名>
```

> [!NOTE]
> Windows PowerShell 版本 3.0 及更新版本中，如果运行属于该模块的 cmdlet，模块会自动加载。
> 查看加载模块的路径：`echo $$env:PSModulePath`

### Get-Command
Get-Command 检索单个命令或多个命令的相关信息，例如名称、类别、版本，甚至它所属的模块。

- 检索单个命令：
```Powershell
Get-Command Get-ChildItem
```
- 通配符检索：
```Powershell
Get-Command *enent*
```
- 通过名词(`Noun`)筛选出动词(`Verb`)Get的命令:
```Powershell
Get-Command -Noun *event* -Verb Get
```
- 通过模块名包仿的命令列表:
```Powershell
 Get-Command -Module ProcessMitigations
```

> [!TIP]
> 模块名可以通过`Get-Module -ListAvailable`获取。

### Get-Help
使用 Get-Help 和 Get-Command 不同的是，如果 Get-Help 找不到匹配的命令名称，它会使用查询字符串执行全文搜索。 如果运行 Get-Command \*beep\* 命令，则不会获得任何结果。 如果运行 Get-Help \*beep\* 命令，它将返回多个结果。

## Show-Command
Show-Command cmdlet 打开一个窗口，其中显示命令列表或特定命令的参数。

![Get-NetIPAddress](/操作系统/Windows/IMAGE/show-command-get-childitem.png)

## Windows PowerShell 管道
`PowerShell`管道概念类似于`Linux`，上个命令的输出通过管道传给下一个命令，管道符用`|`表示。和`Linux`管道概念区别的是`Linux`传递的是文本字符，而`Windows Powershell`传递的是一个对象。

> [!NOTE]
> 对象是内存中结构化并且有属性的，无需解析，可以通过属性直接过滤。

### 对象成员
成员是组成对象的集合，包括：
- 属性，描述对象的特性。 属性的示例包括服务名、进程 ID 号和事件日志消息。
- 方法，用于对对象调用操作。 例如，可以停止进程对象，并且可以清除事件日志。
- 事件，在对象发生某些情况时触发。 文件在更新时可能会触发事件，或者进程在有输出要生成时可能会触发事件。

- 列出所有对象成员：
```Powershell
Get-Service | Get-Member
```

> [!NOTE]
> `Get-Member`使用命令列出对象的所有成员。 此命令会列出所有属性，即使是默认情况下不在屏幕上显示的属性。 此命令还列出方法和事件，并显示对象的类型名。 例如，生成的对象 `Get-Service` 具有类型名称 System.ServiceProcess.ServiceController。

### 控制管道输出的格式
PowerShell 提供了多种控制管道输出格式的方法。 输出的默认格式取决于输出中存在的对象和定义输出的配置文件。
格式输出包括:
`Format-List`: 将命令的输出格式设置为简单的属性列表，其中每个属性在新行上显示。
`Format-Tabl`: 输出格式设置为表，其中每行表示一个对象，每个列表示一个属性。 表格格式可用于同时显示多个对象的属性，并对这些对象的属性进行比较。
`Format-Wide`: 输出是单个列表中显示的单个属性，以多列显示。
`Format-Cust`: 自定义输出。

### 管道对象排序
Sort-Object 命令接受一个或多个要排序的属性名称。 默认情况下，命令按升序排序。 如果要反转排序顺序，需要添加 -Descending 参数。 如果指定多个属性，命令将按第一个属性排序，然后按第二个属性排序，依此类推。

- 还可以通过将哈希表用作属性表达式，以不同的方向对多个属性进行排序。 每个哈希表指定属性名称和键ExpressionDescending。 例如：
```Powershell
Get-Service | Sort-Object -Property @{Expression = "Status"; Descending = $true}, @{Expression = "Name"; Descending = $false}
```

- 降序:
```Powershell
Get-Service | Sort-Object -Property Status -Descending
```

- 多个属性排序
```powershell
Get-Service | Sort-Object -Property Name,Status
```

### 按属性为管道对象进行分组
对象排序支持按组显示对象，输出格式化: `Format-List、Format-Table、Format-Wide`有一个 -GroupBy 参数，该参数接受属性名称。 通过使用参数 -GroupBy ，可以按指定属性对输出进行分组。
```Powershell
Get-Service | Sort-Object Status,Name | fw -GroupBy Status
```

### 计量管道对象
Measure-Object 用来统计管道中对象的数量和数值属性的聚合值。它有一个别名 Measure，可以直接用 Measure 代替。

- 统计对象个数（默认）：
```Powershell
Get-Process | Measure-Object
```
- 指定一个属性必须为数值，再配合聚合参数计算统计值：
```Powershell
Get-ChildItem -File | Measure-Object -Property Length -Sum -Average -Minimum -Maximum
```

#### 可用的聚合参数:
|参数|功能|可缩写|
|----|----|------|
|`-StandardDeviation`|计算指定数值属性的标准偏差。|不可缩写|
|`-AllStats`|同时计算所有数值统计信息，相当于指定 -Sum、-Average、-Maximum、-Minimum 和 -StandardDeviation。|不可缩写|
|`-Sum`|求和|`-Sum`|
|`-Average`|平均值|`-Ave`|
|`-Minimum`|最小值|`-Min`|
|`-Maximum`|最大值|`-Max`|

### 选择一组管道对象
有时，可能不需要显示命令生成的所有对象。`Select-Object`选择管道中传递给它的对象子集。来限制其输出。

择对象子集的方法之一是按位置选择。 如果将对象集合视为表或电子表格，那么选择子集意味着仅选择某些行。 Select-Object 可以选择特定数量的行。 使用 Select-Object 不能按列或属性值选择这些行，只能按位置选择。 可以指示它从集合的开头或末尾开始。 还可以指示它在开始选择前跳过一定数量的行。 在将对象传递给管道中的 Select-Object 之前，可以使用 Sort-Object 命令控制行顺序。

- 例如，若要选择使用最少虚拟内存排名前 10 的进程，请在控制台中输入以下命令，然后按 Enter 键：
```Powershell
Get-Process | Sort-Object –Property VM | Select-Object –First 10
```

- 若要选择最后 10 个正在运行的服务并按名称排序:
```Powershell
Get-Service | Sort-Object –Property Name | Select-Object –Last 10
```

- 若要选择 CPU 用量最少的五个进程，并跳过使用最少 CPU 的那一个进程:
```Powershell
Get-Process | Sort-Object –Property CPU –Descending | Select-Object –First 5 –Skip 1
```

## PowerShell 脚本
`PowerShell` 脚本的目的是完成图形工具无法完成的任务，简化管理而不是运行单个命令，也可以使用脚本完成重复性标准化的工作任务。`Windows PowerShell` 脚本保存时使用用 `.ps1` 为文件扩展名。

## PowerShell 脚本构造
PowerShell脚本构造 是指用 PowerShell 语言编写、组织和结构化脚本的过程。

### 基础构成
- Cmdlet —— 动词-名词命名的内置命令（如 Get-Process, Set-Item）
- 管道 (|) —— 对象流式传递，而非文本
- 变量 ($var) 、数组、哈希表
- 控制流 —— if/else, switch, foreach, while, do/until
- 函数 —— function Name { param() ... }，支持高级参数绑定
- 模块 —— .psm1 + .psd1，实现复用与作用域隔离

### 进阶构造模式
|模式|用途|
|----|----|
|参数块 (param())|	声明式参数、类型、验证、默认值、动态参数|
|Begin/Process/End|	流式处理管道输入的标准三段式|
|错误处理|	try/catch/finally, $ErrorActionPreference, trap|
|作用域|	global:, script:, private:, using:（远程/作业）|
|类/枚举|	PowerShell 5+ 支持 class, enum, 继承、静态成员|
|DSC/配置|	声明式期望状态配置|

### ForEach 循环
`Powershell` 脚本语法中的 `ForEach` 循环概念和所有编程语言中的 `for` 循环大致相同，遍历数组变量中的每个元素，直到最后一个结束。

```Powershell
ForEach ($user in $users) {
     Set-ADUser $user -Department "Marketing"
}
```

> [!NOTE]
> 有一个名为 \$users 的数组，其中包含 Active Directory 域服务 (AD DS) 用户对象。 ForEach 构造会针对每个对象处理位于\{\}中的 Windows PowerShell 命令一次。 处理命令时，\$user 是包含数组中每个项的变量。 在第一次迭代中，\$user 包含 \$users[0]，在第二次迭代中，\$user 包含 \$users[1]。 这会一直持续到数组中的所有项都已处理一次。

> [!IMPORTANT]
> `ForEach` 仅支持数组变量的循环，不能用于管道。

### ForEach-Object
`ForEach-Object`支持引用管道对象对其进行循环，并且使用参数 `-Parallel ` 允许管道同时处理多个对象，这可以提供比标准 ForEach 循环更好的性能。

```Powershell
$users | ForEach-Object -Parallel { Set-ADUser $_ -Department "Marketing" }
```

> [!NOTE]
> 在 `-Parallel` 脚本块中，使用 `$_` 来引用当前管道对象，这与普通 `ForEach-Object` 块中的用法相同。 这不同于语句 ForEach ，在该语句中自行命名迭代变量。 如果需要访问在并行块外部定义的变量，请使用范围修饰符为其添加前缀 Using: ，例如 $Using:department。

> [!TIP]
> 默认情况下， `-Parallel` 参数一次处理五个项。 可以使用参数 `-ThrottleLimit` 增加或减少此限制  。

### If 语句
和大多数的脚本或编程语言一样，用`if`来作为条件判断。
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
Switch 构造类似于具有多个 ElseIf 部分的 If 构造。Switch 设计多个值匹配变量或任意元素，匹配则执行该值的代码块。如果没有匹配则设计一个 `Default` 来兜底。
```Powershell
Switch ($choice) {
   1 { Write-Host "You selected menu item 1" }
   2 { Write-Host "You selected menu item 2" }
   3 { Write-Host "You selected menu item 3" }
   Default { Write-Host "You did not select a valid option" }
}
```

进阶用法：模糊匹配（通配符与正则），Switch 不只能做“一模一样”的精确相等判断，还能加上参数来做模式匹配。

- `-Wildcard` 参数：支持通配符（比如 * 代表任意字符），语法和 PowerShell 里的 `-like` 运算符一样。
- `-Regex` 参数：支持用正则表达式进行更复杂的匹配。

判断 IP 网段的示例:
```Powershell
Switch -Wildcard ($ip) {
    "10.*"   { Write-Host "This computer is on the internal network" }
    "10.1.*" { Write-Host "This computer is in London" }
    "10.2.*" { Write-Host "This computer is in Vancouver" }
    Default  { Write-Host "This computer is not on the internal network" }
}
```

> [!NOTE]
> 在 If / ElseIf 语句里，只要匹配成功了第一个条件，后面的条件就不再看了（只会执行一个代码块），但在 PowerShell 的 Switch 里，即使匹配中了一个条件，默认还是会继续往下检查剩下的条件！
> 如上示例: 假设IP是10.1.0.5，它先匹配了 "10.\*" 👉 输出 “这台电脑在内网”；它不会停下来，继续往下比对，发现也匹配 "10.1.\*" 👉 又输出 “这台电脑在伦敦”；所以最终两条都会输出！
> 如果放进 Switch ($ip) 里的不是单个值，而是一个包含多个值的数组（例如 $ip = @("10.1.0.5", "192.168.1.1")），Switch 会自动像循环一样，把数组里的每个元素拿出来依次走一遍上面的判断逻辑。

### For 循环
`For` 循环和 `ForEach` 循环它俩都是用来做重复的事，但还是有区别的。
- ForEach（遍历已知对象）：当你手里已经有一堆东西（比如一个包含 50 个用户的数组），你想把里面的每一个元素都拿出来处理一遍，就用 ForEach；
- For（按次数重复）：当你手里没有现成列表，只是想把某个动作精确地重复执行 N 次（例如：在测试环境里批量创建 10 个测试账号），就用 For；
```Powershell
For ($i=1; $i -le 10; $i++) {
    Write-Host "Creating User $i"
}
```
> [!NOTE]
> 如上示例：\$i初始值为1；当\$i小于等于10时，执行代码块，代码块执行完之后\$++自加1。

### Do..While
`Do..While`：先做一次，只要条件成立就继续:

```Powershell
Do {
    Write-Host "Script block to process"
} While ($answer -eq "go")
```

### Do..Until
`Do..Until`：先做一次，直到条件成立才停止:

```Powershell
Do {
    Write-Host "Script block to process"
} Until ($answer -eq "stop")
```

### While
While：先检查条件，成立才干活:

```Powershell
While ($answer -eq "go") {
    Write-Host "Script block to process"
}
```

### Break 和 Continue
`Break` 和 `Continue`是用来“中途改变循环节奏”的两个循环流程控制语句。
- “**Continue** 可结束当前循环迭代的进程”👉 这里的“进程”跟系统进程没关系，意思是：“立刻跳过本轮循环剩下的代码，直接开始下一轮（下一个元素）”。
- "**Break**" 彻底结束整个循环。

1. Continue 示例：遇到特例就跳过:
```Powershell
ForEach ($user in $users) {
   If ($user.Name -eq "Administrator") {Continue}
   Write-Host "Modify user object"
}
```

2. Break 示例：达到上限就彻底结束:
```Powershell
ForEach ($user in $users) {
   $number++
   Write-Host "Modify User object $number"
   If ($number -ge $max) {Break}
}
```

### 变量
`Windows PowerShell` 的变量符号用`$`表示，如存储用户帐户的变量可以是 `$user`，存储日志文件名称的变量可以是 `$logFileName`。
- 并且变量名不区分大小写。
- 变量名的书写规范使用驼峰命名`($logFileName)`和下划线分隔`(log_file_name)`都有效。
- 如果你想在变量名中使用空格或其他特殊字符，需要用花括号 {} 把变量名括起来（例如 ${Server Path}）。

> [!TIP]
> `$`不是变量的一部份，它的作用是`PowerShell`要访问变量的值，不是操作变量名本身。

操作变量值时，可以使用标准的数学运算符,例如等号 (=)、加号 (+) 和减号 (–)。
- 变量赋值使用 **`=`**。
- 可以使用命令`(cmdlet)`结果作为变量的值。
> [!NOTE]
> 如果命令返回多个结果，则变量会成为包含多个值的数组。

可以通过输入变量名，然后按 Enter 键来显示变量的值。 还可以使用 `Write-Host` 显示变量值。
```Powershell
$user
Write-Host "The location of the log file is $logFile"
```
> [!WARNING]
> 使用 `Write-Host` 显示变量值需要放在双引号 ("")内，如果放在单引号('')内则直接显示原始内容。
>
> Write-Host 将输出直接发送到控制台并绕过 PowerShell 管道。 无法将Write-Host写入的输出捕获到变量中，也不能通过管道传输到另一个命令。 对于与管道兼容的输出，请使用Write-Output，或者只输入变量名称在单独的一行。

删除变量的值可以将该变量的值等于`$null`,变量 `$null` 由 `PowerShell` 自动定义为无内容。也可以使用 `Clear-Variable` 清除变量。

使用 cmdlet 设置变量 `Set-Variable` 的值。 使用此 cmdlet 时，在引用名称时不包括 `$` 符号，如以下示例所示：
```Powershell
Set-Variable -Name num1 -Value 5
```

**分配变量的类型：**
绝大多数情况下，`PowerShell` 会在赋值期间自动确定变量的类型。 变量类型的自动赋值在大多数时候都运行良好。 但是，在某些情况下，数据类型会不明确，最好显式设置变量类型。
*PowerShell 中使用的常见变量类型:*
|类型|英文|描述|示例|
|----|----|----|----|
|字符串|`String`|存储文本内容（可包含特殊字符）|`"This is a string."`|
|32位整数|`Int`|存储不带小数点的整数|`228`|
|双精度浮点数|`Double`|存储可包含小数点的 64 位浮点数|`128.45`|
|日期时间|`DateTime`|存储同时包含日期和时间的日期对象|`January 5, 2018 10:00 AM`|
|布尔值|`Bool`|只能存储 `$true`（真）或 `$false`（假）|`$true` / `$false`|


- 设置变量类型：
```Powershell
[Int]$num2 = "5"
[DateTime]$date = "January 5, 2022 10:00AM"
```
- 查看变量类型：
```Powershell
$date.GetType()
```

### 操作字符串变量和方法
PowerShell 是建立在 .NET 平台之上的，它的核心设计理念是“一切皆对象”。既然是对象就继承了自带的属性和方法。

字符串变量只有一个属性，即“Length”。 查看字符串变量的长度时，它会返回字符串中的字符数。
```Powershell
$logFile.Length
```

以下列出一些字符串变量的方法：
|方法|描述|
|----|----|
|`Contains(string value)`|确定变量是否包含特定字符串。 结果为 `$true 或 $false`。|
|`Insert(int startindex,string value)`|	在指定的字符编号处插入文本字符串。|
|`Remove(int startindex,int count)`|	从字符串中删除指定数量的字符（从指定的字符编号开始）。 如果未指定计数，字符串会在指定的字符编号处被截断。|
|`Replace(string value,string value)`|	用第二个字符串替换第一个字符串的所有实例。|
|`Split(char separator)`|	在字符指定的点处将单个字符串拆分为多个字符串。|
|`ToLower()`|	将字符串转换为小写。|
|`ToUpper()`|	将字符串转换为大写。|

### 操作日期变量和方法
创建的许多脚本都需要引用当前日期或之前的时间点。 例如，若要确保唯一性，可能需要根据当前日期创建日志文件名。 此外，可能会在 AD DS 中搜索很长时间都未登录的用户。 可以使用 `DateTime` 变量来完成这些任务。

- **DateTime 属性：**
`DateTime` 变量包含日期和时间。 可以使用 `DateTime` 变量属性访问日期或时间的特定部分。 下表列出了 `DateTime` 变量的一些可用属性。

|属性|描述|
|----|----|
|`Year`|	获取年份（如 2026）|
|`Month`|	获取月份（1-12）|
|`Day`|获取当月第几天（1-31）|
|`Hour`|获取小时（0-23）|
|`Minute`|获取分钟（0-59）|
|`Second`|获取秒数（0-59）|
|`DayOfWeek`|星期几（如 Tuesday）|
|`DayOfYear`|今年已经过了多少天|
|`Date`|只取日期部分（时间归零）|
|`TimeOfDay`|	只取今天经过的时间段|

- **DateTime 常用方法（Methods）:**

|方法|描述|
|----|----|
|`AddDays(double value)`|添加指定天数。|
|`AddHours(double value)`|添加指定小时数。|
|`AddMinutes(double value)`|添加指定分钟数。|
|`AddMonths(int months)`|添加指定月数。|
|`AddYears(int value)`|添加指定年份。|
|`ToLongDateString()`|以字符串形式返回长格式的日期。|
|`ToShortDateString()`|以字符串形式返回短格式的日期。|
|`ToLongTimeString()`|以字符串形式返回长格式的时间。|
|`ToShortTimeString()`|以字符串形式返回短格式的时间。|

> [!TIP]
> 如果需要从 `DateTime` 变量中减去时间，请使用其中一种方法添加以负数作为参数的时间。 示例为 `$date.AddDays(-60)`。

### 数组
数组是一种数据结构，可以存储多个同类型或不同类型的元素，也可以将一个数组作为值传给一个变量。

**定义数组:**

- 提供多个值来创建数组:
```Powershell
$computers = "LON-DC1","LON-SRV1","LON-SRV2"
$numbers = 228,43,102
```

- 使用命令的输出创建数组:
```Powershell
$users = Get-ADUser -Filter *
$files = Get-ChildItem C: 
```

- 运算符生成整数的顺序数组:
```Powershell
$numbers = 1..10
```

- 创建空数组:
```Powershell
$newUsers = @()
```

- 向变量添加单个值时强制创建数组:
```Powershell
[array]$computers="LON-DC1"
```

### 脚本中使用数组
在脚本中使用数组中的数据，可以访问数组中的所有元素，也可以单独访问。
- 直接引用变量名可以访问数组中所有元素；
- 按索引号可以单独访问数组中的单个元素，数据中的索引号第一个开始为**0**

```Powershell
$User[0]
```
- 向数组中追加新元素:
```Powershell
$users = $users + $user1
```
或
```Powershell
$users += $user1
```

- 查看数组内每个对象的方法和属性：
```Powershell
$files | Get-Member
```

- 只查看数组对象本身的方法和属性：
```Powershell
Get-Member -InputObject $files
```

#### 数组列表
已经有“数组”了，为什么还要“数组列表（ArrayList）”？普通数组（比如 $users = "Tom", "Jerry"），在底层有一个死穴：长度是固定的（Fixed Size）。
- 如果你试着对普通数组直接调用 $users.Add("Spike") 或 $users.Remove("Tom")，PowerShell 会直接报错：“集合的大小是固定的”。
- 那平时为什么能写 $users += "Spike" 呢？其实 PowerShell 在背后做了一件很笨的事：它把原来的旧数组销毁，在内存里重新申请一个大一号的新数组，把旧数据全搬过去，再把新元素放进去。如果数据有几千条，脚本就会卡死，而且普通数组依然没法直接用方法删除元素。

数组列表（ArrayList）就是为了解决这个问题而生的：它的大小是动态可变的，你可以随时往里塞东西、随时删东西，不用重建整个数组。

- 赋值创建数组列表:
```Powershell
[System.Collections.ArrayList]$computers = "LON-DC1","LON-SVR1","LON-CL1"
```
- 创建空且已准备好添加项的数组列表:
```Powershell
$computers=New-Object System.Collections.ArrayList
```
- 使用数组列表时，可以使用方法来添加和删除项:
```Powershell
[void]$computers.Add("LON-SRV2")
$computers.Remove("LON-CL1")
```
> [!TIP]
> `.Add()` 方法在把数据塞进去之后，会顺手给你返回这个新元素排在第几位（索引号）。这在写脚本时是个大麻烦：如果你不把这个数字处理掉，它就会混在你的脚本输出里。使用[void]取消返回值。
>
> 从数组列表中删除项时，如果有多个匹配项，PowerShell 将仅删除第一个实例。

- 根据索引号从数组列表中删除项:
```Powershell
$computers.RemoveAt(1)
```
### 哈希表
`Windows Powershell` 哈希表概念类似于 `Python` 编程语言中的字典了，一个哈希表里的项由`Key`和`value`组成。

- 创建哈希表：
```Powershell
$servers = @{"LON-DC1" = "192.168.0.10"; "LON-SRV1" = "192.168.0.11"}
```
> [!NOTE]
> 如果哈希表之间的项在同一行必须要以 `;` 隔开，如果不在同一行不需要使用 `;` 隔开。

- 创建有序哈希表：
```Powershell
$servers = [ordered]@{"LON-DC1" = "192.168.0.10"; "LON-SRV1" = "192.168.0.11"}
```

- 访问哈希表：
```Powershell
$servers.'LON-DC1'
# 或
$servers['LON-DC1']
```

- 添加或删除哈希表中的项:
```Powershell
$servers.Add("LON-SRV2","172.16.0.12")
$servers.Remove("LON-DC1")
```

- 还可以使用数组表示法添加或更新值：
```Powershell
$servers["LON-SRV3"] = "172.16.0.13"
```
> [!NOTE]
> 使用 `Add()` 更新己存在的 `Key` 会引发错误，数组表示法会不提示直接更新，在不确定哈希表的`Key`是否存在时很有用。


- 还可以更新键的值：
```Powershell
$servers."LON-SRV2"="172.16.0.100"
```

### 捕获用户输入
使用 `Read-Host` cmdlet 获取用户的输入。 提示可以在脚本的开头或脚本已处理某些数据之后显示。

`Read-Host` cmdlet 的语法:
```Powershell
# 捕获用户输入的文本后，将存储在 $answer 变量中
$answer = Read-Host "How many days"
```

- 禁止在 `Read-Host` 显示的文本后追加 `:` 号：
```Powershell
Write-Host "How many days? " -NoNewline
$answer = Read-Host
```
> [!WARNING]
> `Read-Host` 接受用户输入限制为 Windows PowerShell 5.1 中的 8190 个字符。

可以使用-AsSecureString参数来屏蔽用户在提示符下输入的内容。


### 脚本中使用管理员权限
如里在非管理员账号下，执行需要管理员账号的脚本，需要用到 `Get-Credential` 。
```Powershell
$cred = Get-Credential
Set-ADUser -Identity $user -Department "Marketing" -Credential $cred
```
在弹出的窗口输入管理员账户和密码就可以把它传给`$cred`变量。另外还保以使用：
- `-Message`: 弹窗提示信息。
- `-UserName`: 提定要操作的管理员账号。

#### Export-Clixml
可以将凭据存储到文件以供以后重复使用，而不会提示输入凭据。对于凭据对象，Export-Clixml 在将凭据对象存储到 XML 文件之前对其进行加密。
```Powershell
$cred | Export-Clixml C:\cred.xml
```
> [!NOTE]
> Export-Clixml 使用的加密特定于用户且特定于计算机。无法共享，只能在存储于它的本地计算机上使用。

#### SecretManagement
为了解决 `Export-Clixml` 无法跨用户、跨主机共享的痛点，文档介绍了微软推出的 `Microsoft.PowerShell.SecretManagement` 模块，它充当一个“统一中间层”，让你的 PowerShell 脚本可以用统一的命令去读写不同后台保管库（Vault）里的凭据，适合团队协作或跨机器场景。
**保管库:**
- 本地/第三方工具：KeePass、LastPass、CredMan（Windows 凭据管理器）
- 云端密钥库：Azure Key Vault

- 安装模块：
```Powershell
Install-Module Microsoft.PowerShell.SecretManagement
```

- 与 SecretStore 的区别:
  
  微软还配套提供了本地保管库模块 SecretStore，用来在本地创建机密仓库；`SecretStore` 和 `Export-Clixml` 一样，数据绑定在本地计算机和当前用户上下文中，同样不适合跨机器共享。

### Out-GridView
`Out-GridView` 的本职工作是把命令行输出的数据放到一个独立的图形化表格窗口中展示（自带排序和搜索过滤功能）但只要加上特定参数，窗口右下角就会出现 “确定 / 取消” 按钮，变成一个菜单选择界面。
```Powershell
$selection = $users | Out-GridView -PassThru
```
- 运行流程：
  1. 把 `$users`（比如一组 AD 用户账号对象）通过管道传给 `Out-GridView`。
  2. 屏幕弹出表格窗口，用户在里面点击选择一行或多行（按住 `Ctrl` 或 `Shift` 可多选），然后点击 “确定”。
  3. 选中的对象会被存进 `$selection` 变量（也可以直接用管道传给下一条命令），从而作为脚本的输入继续处理。

- 控制可选数量：`-PassThru` 与 `-OutputMode`:  
  默认情况下，-PassThru 允许用户选多行。如果希望更严格地控制用户的选择数量（比如某些后续命令一次只能处理 1 个对象），推荐改用`-OutputMode`。
  |参数值|含义说明|
  |------|--------|
  |`None（默认值）`|不在管道中传递任何对象|
  |`Single`|此值允许用户在 `Out-GridView `窗口中选择零行或一行。|
  |`Multiple`|此值允许用户在 `Out-GridView` 窗口中选择零行、一行或多行。 此值等效于使用 `-PassThru` 参数。|

### 脚本参数传递
用 `Param()` 块让你的脚本像 `PowerShell` 原生命令`（cmdlet）`一样，直接在命令行后面跟 -参数名 值 来运行。这样做不仅体验一致、支持 Tab 键自动补全，也更适合自动化和批量任务。

- 在脚本中，通过 Param() 块来声明脚本需要接收哪些变量:  
  ```Powershell
  Param(
    [string]$ComputerName,
    [int]$EventID
  )
  ```
- 调用方式:  
  ```Powershell
  .\GetEvent.ps1 -ComputerName LON-DC1 -EventID 5772
  ```
> [!NOTE]
> 默认情况下，参数是位置参数。 如果未指定参数名称，则按顺序将参数值传递给参数。 例如，脚本名称后面的第一个值放在第一个参数变量中。

> [!NOTE]
> 不写 Param() 也能传参（$args 数组）：如果脚本里完全没写 Param()，你在命令行脚本名后面传的值并不会丢失，它们会被自动放进一个内置数组变量 $args 里（可以通过 $args[0]、$args[1] 取用）。

最佳实践是在 `Param()` 里给每个变量加上数据类型（比如 [string]、[int]），这有两个目的:
1. 如果参数定义了 [int]$EventID，而用户传了一个无法转成整数的字符串（如 "abc"），PowerShell 会直接报错拦截，防止脚本带着错误数据继续往下跑。
2. 使用 [switch] 制作“开关参数”：  
  当参数只需要表达“开启/关闭”某种功能时（例如 -Quiet 静默模式，关闭屏幕输出），应该用 [switch] 类型，而不是布尔类型 [bool]：  
  ```Powershell
  Param(
   [string]$ComputerName = "LON-DC1",
   [switch]$Quiet
  )
  
  if (-not $Quiet) {
     Write-Host "正在从 $ComputerName 查询日志..."
  }
  
  # 核心业务代码...
 ```  
 - 调用时带了该参数：`.\MyScript.ps1 -Quiet`，此时 `$Quiet` 自动被设为 `$true`，上面的 `if (-not $Quiet)` 为假，屏幕提示被屏蔽。
 - 调用时没带该参数：`.\MyScript.ps1`，此时 `$Quiet` 自动被设为 `$false`，上面的 `if (-not $Quiet)` 为真，屏幕正常输出状态信息。

- 默认值：`Param()`块中可以定义默认参数，仅当用户未提供参数值时，才会使用默认值。
```Powershell
Param(
   [string]$ComputerName = "LON-DC1"
)
```

- 接受用户输入：
```Powershell
Param(
   [int]$EventID = Read-Host "Enter event ID"
)
```

### 导入不同格式的数据
`Powershell cmdlet` 和大多数其它程序一样，可以导入外部数据源以不同的格式如`CSV`，`JSON`,`XML`等。

#### Get-Content
Get-Content 可以从文本文件中检索数据。

- 语法：
```Powershell
$computers = Get-Content C:\Scripts\computers.txt
```

- `-Include` 包含匹配文件和 `-Exclude`排除匹配文件：
```Powershell
Get-Content -Path "C:\Scripts\*" -Include "*.txt","*.log"
```

- 使用 `-TotalCount` 参数指定应从文件开头检索多少行 和 `-Tail` 参数参数指定从文件末尾检索多少行。
```Powershell
Get-Content C:\Scripts\computers.txt -TotalCount 10
```

#### Import-Csv
导入外部`CSV`数据源，除第一行外，文件的每一行都是数组中的一个项。

- 语法：
```Powershell
$users = Import-Csv C:\Scripts\Users.csv
```

- 示例数据:
```csv
id, name, status, nodeCount, NodeNumber, cpu, ram, disk
b89724ec-ae4a-42ef-b494-5ddd2a0c3e2a, es1280011, ACTIVE, 11, 10, 18, 65536, 120
2bdca011-509e-4936-b058-a6c2113be1ef, es1280026, ACTIVE,3,3,4,16384,100
d36ff515-65a1-4290-b0bd-0ec6804d558f,	es1280020,	ACTIVE,	3,	3, 8,	15360,	300,
```

- 检索数据：  
  如示例数据作为数组传递给`$user`变量名，示例数据有4行，除了表头外其它三行为数组的项，其中表头中第一个用逗号隔开的为这些项的属性，如属性`id`下有`b89724ec-ae4a-42ef-b494-5ddd2a0c3e2a`,`2bdca011-509e-4936-b058-a6c2113be1ef`，`d36ff515-65a1-4290-b0bd-0ec6804d558f`。
```Powershell
# 这里会检索出第一行`id`属性的项。
$users[0].id
```

- 可以使用 `-Delimiter` 参数指定分隔符。
- 如果数据文件不包含标题行，则可以使用 `-Header` 参数为列提供名称。

#### Import-Clixml
`Import-Clixm` 可以把 `XML` 格式的数据文件重新读取并还原为 `PowerShell` 对象。

- 基本语法：
```Powershell
$users = Import-Clixml C:\Scripts\Users.xml
```

- 用参数控制读取数量：  
  - `First <数量>`: 从文件开头读取指定数量的对象。
  - `Skip <数量>`: 跳过文件开头的指定数量对象，读取剩余数量对象。

> [!NOTE]
> `CLIXML` **不是“普通 XML”**，CLI 指的是 `Common Language Infrastructure`（公共语言基础结构），`Import-Clixml` 只能读取由 `Export-Clixml` 生成的特定格式 XML 文件，它是 PowerShell 专门用来 **“序列化/反序列化对象”** 的配套工具。

#### ConvertFrom-Json
读取`JavaScript`对象数据格式`Json`，`Powershell`不直接读取`json`内容，需要通过`Get-Content`与`-raw`读取，然后通过管道传递给` ConvertFrom-Json`。
```Powershell
$users = Get-Content -Raw C:\Scripts\Users.json | ConvertFrom-Json
```

#### Invoke-RestMethod
使用 `Invoke-RestMethod` 可以直接从 Web 服务查询数据。 `Invoke-RestMethod` 将请求发送到指定的 URL，并从响应中检索数据。 响应中的 JSON 数据会自动转换为对象。 无需使用 `ConvertFrom-Json`。
```Powershell
$users = Invoke-RestMethod "https://hr.adatum.com/api/staff"
```
> [!NOTE]
> Invoke-RestMethod 还能够处理 XML、RSS 源和 ATOM 源。


## PowerShell 脚本故障和错误排除
高效的故障排除使脚本开发更快。 了解错误消息是该故障排除的基础。 对于困难问题，可以使用断点暂停正在运行的脚本并检查变量值。

运行脚本错误的消息存储在`$Error`数组中，最新的错误消息总会插入到`$Error[0]`处，也就是下标0的位置。

### 将输出添加到 Windows PowerShell 脚本
当脚本跑不通或者结果不对时，光看最后一条报错往往不够——你通常还需要知道：
1. 程序执行到哪一步了？（比如循环跑到第几个计算机名时卡住了）
2. 变量当时是什么值？（比如拼出来的路径或筛选条件对不对）

PowerShell 为不同类型的消息提供了不同的流和对应的 `Write-*` 命令:
|命令(Cmdlet)|所属输出流|是否默认显示|核心用途与排错定位|
|------------|---------|-----------|---------------|
|`Write-Output`（别名 `echo / write`）|流 #1：Success（成功流）|是|输出真正的业务数据/对象，并传递给管道[4]。不要用来打印“正在处理中…”之类的排错提示，否则会污染脚本返回值。|
|`Write-Host / Write-Information`|流 #6：Information（信息流，PS 5.0+）|Write-Host 直接显示在屏幕；Write-Information 默认静默|Write-Host 直接把文本打印到控制台，支持 -ForegroundColor 上色，不会进入管道（Stream #1）。适合交互提示或临时排错；正式脚本里需要通过 -InformationAction 控制时可用 Write-Information。|
|`Write-Warning`|流 #3：Warning（警告流）|是（`$WarningPreference` 默认为 `Continue`）|输出非致命警告（脚本还能继续跑，但管理员需要留意，比如某台远程主机连不上被跳过了），通常呈黄色显示。|
|`Write-Verbose`|流 #4：Verbose（详细流）|否（`$VerbosePreference` 默认为 `SilentlyContinue`）|最常用的排错/进度说明命令。用来替代只写在代码里的注释，记录“正在执行什么操作”。平时运行不显示，需要排查时再一键开启。|
|`Write-Debug`|流 #5：Debug（调试流）|否（`$DebugPreference` 默认为 `SilentlyContinue`）|深度程序员级排错信息（例如打印关键变量的值、内部状态）。平时隐藏，排错时开启|
|`Write-Error`|流 #2：Error（错误流）|是|主动写入一条非终止错误，并记录进 `$Error` 变量中|

**如何开关 Write-Verbose 和 Write-Debug？**
**方法1: 通过 `[CmdletBinding()]` 启用通用参数:**
在脚本或函数最顶部加上 [CmdletBinding()] param()，PowerShell 就会自动为你的脚本注入 -Verbose、-Debug 等通用参数（Common Parameters）。
```Powershell
[CmdletBinding()]
param(
    [string]$ComputerName = "localhost"
)

Write-Verbose "开始检查主机: $ComputerName"
$services = Get-Service -ComputerName $ComputerName

Write-Debug "共获取到 $($services.Count) 个服务对象"

if ($services.Count -eq 0) {
    Write-Warning "未从 $ComputerName 获取到任何服务"
}

# 真正给管道/调用者的结果用 Write-Output（或直接输出对象）
Write-Output $services
```
  - 平时正常使用：.\Check-MyService.ps1 → 只返回干净的 $services 对象，屏幕不刷屏。
  - 需要看执行步骤：.\Check-MyService.ps1 -Verbose → 会额外打印 VERBOSE: 开始检查主机: localhost。
  - 需要深度调试：.\Check-MyService.ps1 -Debug → 会打印 DEBUG: 共获取到 ... 个服务对象。

**方法 2：修改首选项变量`（Preference Variables）`**
如果脚本没有加 [CmdletBinding()]，也可以在当前 PowerShell 会话中临时修改环境变量：
```Powershell
$VerbosePreference = "Continue"  # 开启所有 Write-Verbose 输出
$DebugPreference = "Continue"    # 开启所有 Write-Debug 输出，且在 PS 5.1 中也不会暂停询问
```

### 在脚本中使用断点
（断点 Breakpoint）：相当于给脚本按下 **“暂停键”。脚本运行到指定条件时会自动冻结，并把控制权交给你——此时你可以实时检查内存里任意变量的值、调用堆栈，甚至临时改一个变量的值再让脚本接着跑**。

**三种断点类型和创建方式:**
|断点类型|触发时机|命令示例|排错场景|
|-------|-------|-------|-------|
|1. 行断点(Line)|脚本执行到指定文件的某一行（甚至某一列）之前暂停|Set-PSBreakpoint -Script .\Demo.ps1 -Line 12（也可以同时传多个行号：12, 20）|怀疑第 12 行开始逻辑或循环算错了，想停在那里看状态。|
|2. 命令断点(Command)|即将执行某个命令（Cmdlet）或自定义函数之前暂停|`Set-PSBreakpoint -Command Remove-Item`或针对脚本里的函数：`Set-PSBreakpoint -Script .\Demo.ps1 -Command Get-Data`|想拦截所有危险操作（如删文件前确认一下参数），或每次进某个函数都停下来。|
|3. 变量断点(Variable)|当某个变量被读取或修改时暂停|`Set-PSBreakpoint -Script .\Demo.ps1 -Variable Server`可选 `-Mode：Write`（默认，值被写入/修改时）、`Read`（被读取时）、`ReadWrite`（读写都停）|明明没打算改 $Server，但它中途莫名其妙变空了，想抓出是哪一行改了它。|

> [!TIP]
> 进阶技巧——条件断点（-Action 参数）：如果一个循环要跑 1000 次，只想在 $i -eq 500 时停下来，可以配合 -Action 代码块。注意一个关键规则：一旦使用了 -Action，调试器不会自动暂停，必须在代码块里显式写上 break 才会停下：
```Powershell
Set-PSBreakpoint -Script .\Demo.ps1 -Line 15 -Action { if ($i -eq 500) { break } }
```

### PowerShell 错误命令操作
PowerShell 错误要么 终止 ，要么 非终止。 终止错误会立即停止命令 - PowerShell 无法恢复并继续。 如果出现非终止性错误，脚本或管道将继续运行。 非终止性错误更为常见。

例如：
```Powershell
Get-CimInstance -ClassName Win32_BIOS -ComputerName LON-SVR1,LON-DC1
```
如果 LON-SVR1 在网络上不可用， Get-CimInstance 将生成错误。 但是，该命令继续执行到下一台计算机 LON-DC1。 该行为使错误不可终止。

**两种方法控制错误操作：**
1. `$ErrorActionPreference`: 内置全局变量，发生不确定错误时，PowerShell 会检查此变量以确定如何继续。该变量接受6个值:  
  - `Continue` 是默认值。 PowerShell 显示错误消息并继续运行。
  - `SilentlyContinue` 禁止显示错误消息，但将继续运行。 错误仍在记录中 `$Error`。
  - `Ignore` 将禁止显示错误消息，并且不会在中 $Error记录错误。 仅当确定错误预期且无关时，才使用此值。
  - `Inquire` 显示提示，询问用户该怎么做。
  - `stop` 将错误视为终止并停止运行。
  - `Break` 发生错误时，Break 会让 PowerShell 调试器启动，从而允许用户在故障点对脚本状态进行交互式调查。

```Powershell
$ErrorActionPreference = 'Inquire'
```

2. `ErrorAction`: 仅对当前命令有效。它接受与 `$ErrorActionPreference` 相同的值，并且会覆盖`$ErrorActionPreference`。
```Powershell
Get-CimInstance -ClassName Win32_BIOS -ComputerName LON-SVR1,LON-DC1 -ErrorAction Stop
```

## 使用 PowerShell 函数和模块
脚本通常在单个脚本中或跨多个脚本重复使用相同的代码。 无需重复该代码，可以创建一个函数，该函数定义一次，并根据需要重复使用。 如果需要跨多个脚本使用相同的函数，则可以将其存储在任何脚本可以共享的模块中。

### 变量范围
PowerShell 变量作用域范围分为三个层级：
1. 全局范围（Global）: 只在当前 Powershell 命令行窗口提示符下所有脚本有效，但不会在另一个 PowerShell 窗口或 ISE 下生效。
2. 脚本范围（Script）: 只在当前脚本范围内生效。
3. 函数范围（Function / 局部范围）：只针对单个函数内部范围内有效，不被当前脚本内其它函数共享。

**关键机制：“同名遮蔽”而非“覆盖”：**
子范围可以读取父范围的变量，但如果子范围试图给与父范围同名的变量直接赋值，PowerShell 不会修改父范围的原变量，而是在当前子范围新建一个同名变量（Shadowing / 遮蔽）。

- 函数内部修改外层脚本的变量，必须在变量名前加上作用域修饰符：
```Powershell
$script:var = "Modified from function"
```
> [!NOTE]
> 应避免跨作用域直接修改变量（因为会破坏函数的独立性，使代码难以维护）。正确做法是让函数返回结果，再在脚本层接收赋值；如果要传回变量中的数据，可使用 Return($users)。
```Powershell
Return($users)
```

> [!WARNING]
> 在 PowerShell 函数中，`Return($users)` 只是把指定数据添加到函数返回的管道输出流中，而不会清除或替换管道中之前已经产生的其他输出数据。
> 这意味着，如果函数体前面某一行意外输出了一段文本或对象，即便最后写了 `Return($users)`，调用者拿到的结果也会把前面的输出一并混入，因此开发时必须核实函数实际返回的内容。

### 函数
函数是可重用代码块。 使用函数避免在整个脚本中重复相同的代码。函数和脚本一样接受`Param()`参数，插入 `Param ()` 块以及定义预期传入参数的类型给变量名。
```Powershell
Function Get-SecurityEvent {
   Param (
      [string]$ComputerName
   ) #end Param
   Get-EventLog -LogName Security -ComputerName $ComputerName -Newest 10
}
```

调用函数:
```Powershell
Get-SecurityEvent -ComputerName LON-DC1
```

也可以用作变量的值:
```Powershell
$securityEvents = Get-SecurityEvent -ComputerName LON-DC1
```

### 模块
可以将包含函数的脚本放入模块像 **cmdlet** 一样可发现。 与内置Windows模块一样，模块在需要函数时也会自动加载。

**模块内函数的编写规范:**
- 在模块中命名函数时，使用与 cmdlet 相同的动宾命名约定。 例如，使用动词-名词格式。
- 函数内部可以包含基于注释的帮助（Comment-based Help），放入模块后用户可直接使用 Get-Help 查看该函数的使用说明。

**将脚本转换为模块:**
- 如果已经有一个包含函数的 .ps1 脚本文件，只需将文件扩展名重命名为 .psm1，文件内部不需要做复杂的结构性改动（注意：如果原 .ps1 末尾有测试调用函数的语句，应先删除，只保留函数定义。
- 模块加载路径`($env:PSModulePath)`，Windows PowerShell 使用 `$PSModulePath` 环境变量来定义从中加载模块的路径。
  - `C:\Users\UserID\Documents\WindowsPowerShell\Modules` ：只对当前用户环境下有效。
  - `C:\Program Files\WindowsPowerShell\Modules` ：系统/全用户级别，适合存放团队或管理员通用的自定义模块。
  - `C:\Windows\System32\WindowsPowerShell\1.0\Modules`：Windows 内置模块目录（通常不建议自行往里放自定义脚本模块）。

> [!NOTE]
> .psm1 文件不能直接裸放在 Modules 目录下，必须创建一个与 .psm1 文件同名的子文件夹，再把文件放入其中。

### 使用点来导入外部脚函数
使用`.`来包含其它来源的脚本函数加载到当前内存当中，通常，使用函数运行脚本文件时，脚本完成后，这些函数将从内存中删除。但是使用`.`导入外部函数后，函数会保留在内存中，可以在 Windows PowerShell 的命令提示符下使用它们。
```Powershell
. C:\scripts\functions.ps1
```

