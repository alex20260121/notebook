# Windows PowerShell 维护系统管理任务
此学习笔记中包含用于与 `Active Directory`、网络配置、服务器管理和 `Windows 10` 设备管理相关的系统管理任务的 `cmdlet`。

## PowerShell Cmdlet 管理 Active Directory 域服务
Active Directory 域服务 (AD DS) 及其相关服务构成了基于 Windows Server 的网络的核心。 AD DS 数据库存储有关属于网络环境的对象的信息，例如用户、计算机和组的帐户。 AD DS 数据库可搜索，并提供一种机制，用于为所有这些对象应用配置和安全设置。

### 管理用户账户
`Windows PowerShell` 的 `Active Directory` 模块的 `cmdlet` 可以单独或批量创建、修改和删除用户帐户。 用户帐户 `cmdlet` 在名称的名词部分包含 "`User`" 或 “`Account`”。通过`Get-Help` 或 `Get-Command` 包含通配符搜索关于 AD DS 相关管理的 `Cmdlet`。

- **用于管理用户帐户的常见 `cmdlet`:**
*表一:*

|`Cmdlet`(命令工具行)|描述|
|:-------------------|:----|
|`New-ADUser`|创建用户帐户|
|`Get-ADUser`|检索用户|
|`Set-ADUser`	|修改用户帐户的属性|
|`Remove-ADUser`|	删除用户帐户|
|`Set-ADAccountPassword`|	重置用户帐户的密码|
|`Unlock-ADAccount`|	解锁在登录次数超过允许的错误次数后被锁定的用户帐户|
|`Enable-ADAccount`|	启用用户帐户|
|`Disable-ADAccount`|	禁用用户帐户|

- 检索用户：
```Powershell
Get-ADUser -Identity anabowman -Properties Department,EmailAddress
```
使用 `Get-ADUser` 时，Windows PowerShell 仅返回一组默认属性。 要查看其他属性，需要使用 `-Properties` 参数，并使用逗号分隔的属性列表或“*”通配符。

- 另一种指定用户的方法是使用 `-Filter` 参数。 `-Filter` 参数接受基于正则表达式的查询。例如，要检索所有 AD DS 用户及其属性:
```Powershell
Get-ADUser -Filter * -Properties *
```

## PowerShell cmdlet 管理 Windows 设备的网络服务设置
为 Windows 设备配置网络设置的 PowerShell 模块和 cmdlet。

### 在 PowerShell 中管理IP地址
用于管理 Windows 网络设备和 IP 地址的 Cmdlet 在 **NetTCPIP**模块。可以使用 NetTCPIP cmdlet 添加、删除、更改和验证 IP 地址设置。

**查看 NetTCPIP 模块包含的 Cmdlet：**
```Powershell
Get-Command -Module NetTCPIP
```

- 管理 IP 地址设置的常用 cmdlet：

|`Cmdlet`(命令行工具)|描述|
|-------------------|---|
|`New-NetIPAddress`	|创建新的 IP 地址|
|`Get-NetIPAddress`	|显示 IP 地址的属性|
|`Set-NetIPAddress`	|修改 IP 地址的属性|
|`Remove-NetIPAddress`|	删除 IP 地址|

### 创建新的 IPAddress
创建新的网络 IP 地址需要 IPv4 或 IPv6 地址、网卡接口的索引或别名、还有子网掩码和网关参数。

|参数|说明|
|:---|:---|
|`-IPAddress`|	定义要创建的 IPv4 或 IPv6 地址|
|`-InterfaceIndex`|	为 IP 地址通过索引定义网络接口|
|`-InterfaceAlias`|	按名称为 IP 地址定义网络接口|
|`-DefaultGateway`|	定义默认网关主机的 IPv4 或 IPv6 地址|
|`-PrefixLength`|	定义 IP 地址的子网掩码|

- 创建针对以太网接口的新 IP 地址：
```Powershell
New-NetIPAddress -IPAddress 192.168.1.10 -InterfaceAlias "Ethernet" -PrefixLength 24 -DefaultGateway 192.168.1.1
```

## PowerShell cmdlet 管理本地 Windows 计算机的设置
可用于在本地Windows 10或Windows 11计算机上执行任务的常见 PowerShell cmdlet。

### 管理 Windows 10
Microsoft.PowerShell.Management 模块包含许多内置 cmdlet，可用于获取信息并在本地计算机上执行特定操作。 若要查看此模块中包含的 cmdlet，可以输入以下内容：
```Powershell
Get-command -module Microsoft.PowerShell.Management
```

**Microsoft.PowerShell.Management 模块包含的一些更常见的 cmdlet**

|`Cmdlet`|	描述|
|:-------|:-----|
|`Get-ComputerInfo`|	从计算机检索所有系统和操作系统属性|
|`Get-Service`|	检索计算机上的所有服务的列表|
|`Get-EventLog`|	从本地和远程计算机检索事件和事件日志（仅在 Windows PowerShell 5.1 中可用）|
|`Get-Process`|	检索本地或远程计算机上所有活动进程的列表|
|`Stop-Service`|	停止一个或多个正在运行的服务|
|`Stop-Process`|	停止一个或多个正在运行的进程|
|`Stop-Computer`|	关闭本地和远程计算机|
|`Clear-EventLog`|	从本地计算机或远程计算机上的指定事件日志中删除所有条目（仅在 Windows PowerShell 5.1 中可用）|
|`Clear-RecycleBin`|	清空计算机回收站的内容|
|`Restart-Computer`|	重新启动本地和远程计算机上的操作系统|
|`Restart-Service`|	停止然后启动一项或多项服务|

### PowerShell 管理权限
Microsoft.PowerShell.Security 模块包含许多内置 cmdlet，可用于管理 Windows 计算机上的基本安全功能。
```Powershell
Get-command -module Microsoft.PowerShell.Security
```

#### 管理对文件或文件夹的访问权限
|Cmdlet|	描述|
|:-----|-------|
|`Get-Acl`|	此 cmdlet 获取表示文件或资源安全描述符的对象。 安全描述符包括资源的访问控制列表 (ACL)。 ACL 列出了用户和组访问资源所具有的权限。|
|`Set-Acl`|	此 cmdlet 更改指定项（例如文件、文件夹或注册表项）的安全描述符，用于匹配提供的安全描述符中的值。|

- 检索访问权限，以列表方式输出：
```Powershell
Get-Acl -Path D:\PowerShellScript\elasticsearch_cluster_exporter.csv | Format-List
```

- 检索更详细的访问属性列表，其中包含指定对象的文件系统权限、访问控制类型和继承设置：
```Powershell
(Get-Acl -Path D:\PowerShellScript\elasticsearch_cluster_exporter.csv).Access
```

#### 更新文件和文件夹访问权限
`Set-Acl` cmdlet 用于将更改应用到特定对象的 ACL。 修改文件或文件夹权限的过程包括以下步骤：

1. 使用 `Get-Acl` 检索对象的现有 ACL 规则。
2. 新建 `FileSystemAccessRule`，并将其应用于对象。
3. 将新规则添加到现有 ACL 权限集。
4. 使用 `Set-Acl` 将新 ACL 应用于现有文件或文件。

以下示例将“修改”权限分配给名为“User1”的本地用户的“C:\Folder1”。

第一步是声明包含 Folder1 的现有 ACL 规则的变量。
```Powershell
$ACL = Get-Acl -Path C:\Folder1
```

第二步是新建 FileSystemAccessRule 变量，该变量指定要应用的访问规范：
```Powershell
$AccessRule = New-Object System.Security.AccessControl.FileSystemAccessRule("User1","Modify","Allow")
```

第三步是将新的访问规则添加到 Folder1 的现有 ACL 规则中：
```Powershell
$ACL.SetAccessRule($AccessRule)
```

最后，需要将新的 ACL 应用于 Folder1：
```Powershell
$ACL | Set-Acl -Path C:\Folder1
```

> [!TIP]
> 步骤**3**使用`$ACL.RemoveAccessRule($AccessRule)`可以删除`User1` 对 `Folder1` 的访问权限。

#### 将ACL复制到新对象
使用 `Get-Acl` 和 `Set-Acl` 命令的组合，可以复制ACL到一个新的对象上面。
```Powershell
Get-Acl -Path C:\Folder1|Set-ACL -Path C:\Folder2
```
将从 `C:\Folder1` 的安全描述符复制到 `Folder2` 的安全描述符。 命令完成后，两个文件夹的安全描述符是相同的。

