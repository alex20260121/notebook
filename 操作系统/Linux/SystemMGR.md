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
#### free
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

#### vmstat
vmstat（Virtual Memory Statistics）可以同时看到进程、内存、Swap、磁盘 I/O、系统中断/上下文切换和 CPU 的实时状态。
```bash
--procs-- -----------------------memory---------------------- ---swap-- -----io---- -system-- ----------cpu----------
   r    b         swpd         free         buff        cache   si   so    bi    bo   in   cs  us  sy  id  wa  st  gu
   0    0            0      3397772         3132       185640    0    0     0     0   44   53   0   0 100   0   0   0
   0    0            0      3397772         3132       185640    0    0     0     0   31   40   0   0 100   0   0   0
   0    0            0      3397772         3132       185640    0    0     0     0   32   42   0   0 100   0   0   0
   0    0            0      3397772         3132       185640    0    0     0     0   43   58   0   0 100   0   0   0
   0    0            0      3397772         3132       185640    0    0     0     0   29   46   0   1 100   0   0   0
```
**指标含义**
一、procs（进程/线程队列）
|列|含义|运维关注点|
|:--|:--|:---------|
|r|	正在运行或等待 CPU 时间片的可运行任务数|	长期大于 CPU 逻辑核数，说明 CPU 排队严重、算力不足|
|b|	处于不可中断睡眠状态（D 状态）的任务数|	通常是在等磁盘 I/O（偶尔也可能是等待某些内核锁）|

二、memory（内存，默认单位 KiB）
|列|含义|
|:--|:--|
|swpd	|已使用的 Swap 空间大小|
|free	|完全空闲的物理内存（和 free 命令中的 free 一致，小不代表内存不够）|
|buff	|用于块设备缓冲区的内存（buffers）|
|cache	|用于页缓存（page cache）等的内存|

三、swap（交换速率，默认单位 KiB/s）
|列|含义|运维关注点|
|:--|:--|:---------|
|si	|每秒从磁盘 Swap 读入物理内存的数据量（swap in）|	最关键的内存压力信号！如果 si/so 持续大于 0，说明物理内存真不够用了|
|so	|每秒从物理内存写出到磁盘 Swap 的数据量（swap out）|偶尔出现一次且 si=0 问题不大（内核在换出冷页）；持续飙升则是严重内存抖动|

四、io（块设备读写，单位：块/秒，Linux 中通常为 1 KiB/块）
|列|含义|
|:--|:--|
|bi	|每秒从块设备读入的块数（blocks in）|
|bo	|每秒向块设备写出的块数（blocks out）|

五、system（系统开销）
|列|含义|运维关注点|
|:--|:--|:---------|
|in	|每秒中断次数（含时钟中断和硬件中断）	|异常升高常见于高网络包量（网卡中断）或高磁盘 I/O|
|cs	|每秒上下文切换次数（context switch）	|过高且伴随 sy 升高，说明进程/线程切换太频繁（如锁竞争、线程数过多）|

六、cpu（所有 CPU 核心总时间百分比，合计 ≈ 100%）
|列|含义|
|:--|:--|
|us	|用户态进程消耗的 CPU（应用代码本身的计算）|
|sy	|内核态消耗的 CPU（系统调用、内存分配/回收、中断、调度等）|
|id	|空闲 CPU（不包含等待 I/O 的时间）|
|wa	|等待 I/O 的 CPU 时间比例（实质是 CPU 空闲着等磁盘）|
|st	|被虚拟化宿主机“偷走”的 CPU 时间（云主机上高了说明宿主机超卖或争抢严重）|
|gu	|运行虚拟客户机（KVM/QEMU）消耗的时间（仅较新的 procps-ng 4.x 版本默认显示|

#### /proc/meminfo
`/proc/meminfo` 是 Linux 内核虚拟文件系统（procfs）中的一个动态虚拟文件。它并不真正保存在硬盘上，每次你读取它（例如执行 `cat /proc/meminfo`）时，Linux 内核都会实时从内存管理子系统中收集数据并输出当前系统的内存使用全景。

一、核心容量指标
|指标	|含义|
|:------|:----|
|MemTotal|内核可用的物理内存总量（物理内存减去 BIOS/UEFI、内核镜像及预留区）。|
|MemFree	|完全空闲、未被任何用途占用的物理内存。|
|MemAvailable|估算的不触发 Swap 就能分配给新进程的内存（包含空闲内存 + 可回收缓存 - 安全水位预留）。|

二、缓存与回写（IO 相关）
|指标	|	含义|
|:------|:------|
|Buffers	|块设备缓冲区缓存，存放文件系统的元数据（如目录项、inode、磁盘块索引）。|
|Cached	|	页缓存（Page Cache），存放读写过的文件内容，也包含 Shmem（tmpfs/共享内存）。|
|SwapCached	|从 Swap 换回内存、但 Swap 副本仍保留的那部分页。|
|Dirty	|	已被修改、等待写入磁盘的脏页大小。|
|Writeback	 |正在往磁盘回写途中的数据大小。|
|WritebackTmp	|	FUSE 文件系统回写时使用的临时缓冲区。|

三、LRU 活跃度分类（内存回收依据）
内核用 LRU（最近最少使用）链表管理用户态页和文件缓存，方便内存紧张时决定先回收谁：
- Active / Inactive ：活跃 / 不活跃内存总量。
- Active(anon)  / Inactive(anon) ：匿名页（进程堆/栈等，无对应磁盘文件，也包含 Shmem）。内存紧张时若无 Swap 则无法回收。
- Active(file)  / Inactive(file) ：文件页缓存（对应磁盘文件）。内存紧张时优先回收 Inactive(file)。
- Unevictable：不可回收、不能被换出的内存（如锁定的内存或特殊 ramfs）。
- Mlocked ：通过 mlock() 系统调用显式锁定在物理内存中的页面（防止被换出）。

四、Swap 与压缩交换
|指标	|	含义|
|:------|:------|
|SwapTotal / SwapFree|	交换空间总大小 / 空闲大小。你当前未配置 Swap。|
|Zswap	|	zswap（内存压缩交换缓存）当前占用的物理内存大小。|
|Zswapped|	被压缩存入 zswap 的页面原始大小。|

五、用户态内存与映射
|指标	|	含义|
|:------|:------|
|AnonPages	|	真正映射进进程页表的匿名内存（程序代码运行产生的堆、栈数据等）。|
|Mapped	|	通过 mmap() 映射到进程地址空间的文件（如动态库 .so、可执行文件等）。|
|Shmem	|共享内存和 tmpfs（如 /dev/shm、/run）占用的内存。注意它既算在 Cached 里，也算在 anon LRU 里。|

六、内核内存开销
|指标	|	含义|
|:------|:------|
|Slab	|	内核对象缓存总大小（dentry、inode、task_struct 等内核数据结构）。|
|SReclaimable	|	Slab 中可回收的部分（如 dentry/inode 缓存）。|
|SUnreclaim	|	Slab 中不可回收的部分（内核运行必须持有的对象）。如果这个值持续只增不减，通常意味着内核内存泄漏。|
|KReclaimable	|	内核可回收内存总计（包含 SReclaimable 及其他可回收内核分配）。|
|KernelStack	|	每个线程对应的内核栈占用（通常 x86_64 上每个线程约 16 kB）。|
|PageTables	|管理用户态虚拟地址到物理地址映射的页表所占内存。|
|SecPageTables	|	辅助页表（Secondary Page Tables），常见于 KVM 虚拟化（EPT/NPT）或 IOMMU。|
|Percpu	|	分配给各个 CPU 核心私有的内存（per-cpu 变量，避免多核锁竞争）。|
|VmallocTotal	|	64 位内核虚拟地址空间中可供 vmalloc 使用的总大小（虚拟地址空间，不是物理内存）。|
|VmallocUsed	|	当前通过 vmalloc 分配的空间大小。|
|VmallocChunk	|	历史遗留字段，新内核已废弃（固定显示 0）。|
|NFS_Unstable	|	NFS 客户端已发送给服务端但尚未确认落盘的数据（较新内核通常为 0）。|
|Bounce|	旧式 32 位/DMA 受限设备的弹跳缓冲区（64 位现代虚拟机一般为 0）。|

七、内存承诺与超卖（Overcommit）
|指标	|	含义|
|:------|:------|
|CommitLimit|在当前过量分配策略下系统允许承诺分配的最大虚拟内存。默认公式：SwapTotal + MemTotal * vm.overcommit_ratio(50%)，此处正好是 3740820 / 2。|
|Committed_AS|当前所有进程已经申请承诺的内存总量（仅占 CommitLimit 的约 6.7%）。即使进程还没真正写入使用，只要 malloc 了就会算在这里。|

八、大页内存（HugePages & THP）
- 透明大页（THP）：
  - AnonHugePages (0 kB)：用于匿名页的透明大页（2MB 页）。
  - ShmemHugePages (0 kB) / ShmemPmdMapped (0 kB)：shmem/tmpfs 使用的透明大页总量 / 已按大页粒度映射进用户页表的部分。
  - FileHugePages (0 kB) / FilePmdMapped (0 kB)：文件页缓存使用的透明大页总量 / 已按大页映射的部分。
- 静态标准大页（HugeTLB）：
  - HugePages_Total / Free / Rsvd / Surp (均为 0)：预留的大页个数（总 / 空闲 / 已预留未分配 / 超额）。
  - Hugepagesize (2048 kB)：单个大页大小（2 MiB）。
  - Hugetlb (0 kB)：HugeTLB 实际占用的物理内存总量。

九、特殊用途、虚拟化与硬件
|指标	|	含义|
|:------|:------|
|CmaTotal / CmaFree	|连续内存分配器（CMA）总量/空闲，常用于需要大块连续物理内存的硬件设备（如 GPU/摄像头）。|
|Unaccepted	|机密计算虚拟机（如 Intel TDX / AMD SEV-SNP）中尚未被 Guest 内核“接受”的内存。|
|Balloon	|被虚拟化内存气球驱动（如 virtio-balloon）回收/占用的内存。|
|HardwareCorrupted|检测到物理损坏（如 ECC 不可纠正错误）而被内核隔离下线的内存大小。这里为 0，说明无硬件内存报错记录。|

十、内核直接映射页表（DirectMap）
`DirectMap4k  / DirectMap2M / DirectMap1G ` 这是内核把物理地址空间（含设备 MMIO 预留地址）直接线性映射到内核虚拟地址空间时，分别使用了多大粒度的页表项（4K / 2M / 1G）。页越大 TLB 命中率越高、性能越好。它们之和可以大于 MemTotal，因为覆盖了包含内存空洞在内的物理地址范围，不代表额外占用了物理内存。

