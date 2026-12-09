# Windows PowerShell 维护系统管理任务
此学习笔记中包含用于与 `Active Directory`、网络配置、服务器管理和 `Windows 10` 设备管理相关的系统管理任务的 `cmdlet`。

## AD域服务
Active Directory 域服务 (AD DS) 及其相关服务构成了基于 Windows Server 的网络的核心。 AD DS 数据库存储有关属于网络环境的对象的信息，例如用户、计算机和组的帐户。 AD DS 数据库可搜索，并提供一种机制，用于为所有这些对象应用配置和安全设置。

## 管理用户账户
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

