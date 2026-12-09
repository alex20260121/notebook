# Windows PowerShell 维护系统管理任务
此学习笔记中包含用于与 `Active Directory`、网络配置、服务器管理和 `Windows 10` 设备管理相关的系统管理任务的 `cmdlet`。

## AD域服务
Active Directory 域服务 (AD DS) 及其相关服务构成了基于 Windows Server 的网络的核心。 AD DS 数据库存储有关属于网络环境的对象的信息，例如用户、计算机和组的帐户。 AD DS 数据库可搜索，并提供一种机制，用于为所有这些对象应用配置和安全设置。

## 管理用户账户
Windows PowerShell 的 Active Directory 模块的 cmdlet 可以单独或批量创建、修改和删除用户帐户。 用户帐户 cmdlet 在名称的名词部分包含“User”或“Account”。通过`Get-Help` 或 `Get-Command` 包含通配符搜索关于 AD DS 相关管理的 `Cmdlet`。

