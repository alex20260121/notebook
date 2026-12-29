# 系统管理
Linux 系统管理涵盖文件系统与权限管理、用户和组权限的安全控制、进程与服务管理、网络排查与配置、日志分析与性能监控、软件包管理与自动化。

## Linux 性能与分析
性能与分析的主要目的是： **发现系统性能瓶颈、定位资源消耗、分析异常原因，并优化系统运行效率。**，Linux系统性能分析主机为: CPU性能分析、内存性能分析、磁盘IO分析、网络进程分析、网络性能分析、内核性能分析。

### 内存
在日常服务器运维和故障排查中，`free` 是常用的一条命令，如何看懂 `free -h` 打印的指标进行分析：
```Text
               total        used        free      shared  buff/cache   available
Mem:           3.6Gi       340Mi       3.3Gi       8.5Mi       137Mi       3.2Gi
Swap:             0B          0B          0B
```

**一、行(ROW)**
- `Mem`: （物理内存）：操作系统实际可见的物理 RAM 使用情况（注：这里会略小于购买的规格，如 16G 云主机显示 15GiB 左右，因为内核启动时会保留一小部分内存给自己使用）。
- `Swap`: （交换分区）：当物理内存紧张时，内核可以将暂时不活跃的内存页换出（`Swap out`）到磁盘上的这部分空间，以防止进程直接被 OOM Killer 杀掉。代价是磁盘 I/O 性能远低于内存，频繁读写 Swap 会导致业务明显卡顿。

**二、列（Column）**
|字段|含义|对应`/proc/meminfo`字段/计算公式|
|----|----|--------------------------------|
|`total`|系统可用总内存/swap总内存|`MemTotal / SwapTotal`|
|`used`|已使用的内存。|新版(4.x)：`total - available`; 旧版(3.x)：`total - free - buff/cache1`; `Swap：total - free`|
|`free`|完全空闲、未被任何进程或缓存占用的内存。|`MemFree / SwapFree`|
|`shared`|多个进程共享的内存，主要是 `tmpfs（如 /dev/shm、内存型 /tmp）`和共享内存段所占用的空间|`Shmem`|
|`buffers`|块设备读写时的临时缓冲（如文件元数据、原始磁盘块）|`Buffers + Cached + SReclaimable`|
|`cache`|文件页缓存（Page Cache）以及可回收的内核 Slab 缓存|`Buffers + Cached + SReclaimable`|
|`available`|估算的真正可用内存：即在不触发 Swap 的前提下，新启动应用程序还能直接申请到多少内存|`MemAvailable`|

真正运维过程中不要只看`free`指标，`Linux` 会利用空闲的内存空间来做磁盘缓存（`buff/cache`）加速磁盘的读写，所以运行一段时间的服务器 free 很小非常正常；一旦有新程序需要内存，内核会自动回收可释放的缓存。只有当 available 很低、且 Swap 开始持续上涨时，才说明内存真的吃紧。

#### 常用的分析命令
- 将 buff/cache 拆分成独立的 buffers 和 cache 两列显示:
```bash
free -hw
```
- 每隔两秒刷新一次，动态观察变化：
```bash
free -h -s 2
```
- 在底部增加一行 Total（物理内存 + Swap 的合计）:
```bash
free -h -t
```
- 按 1000 进制（K、M、G）显示，而不是 1024 进制:
```bash
free -h --si
```