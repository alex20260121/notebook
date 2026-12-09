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

