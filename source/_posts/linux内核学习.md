---
title: linux内核学习
date: 2026-08-08 18:03:10
tags:
---

先拿qemu练练手吧，直接买开发板真没什么头绪。

# linux开发板启动

参考视频：[从裸机到内核就绪，Linux启动过程可视化！](https://www.bilibili.com/video/BV1yp4w6JEMS/?spm_id_from=333.1387.favlist.content.click&vd_source=f8aeadf384af33300290ce06d61fb961)

可以把 ARM 开发板从上电到出现登录界面的过程分成 5 个大阶段。划分依据是当前谁在运行、它要完成什么任务、它把控制权交给谁。其中前两步属于平台启动，Linux 内核从第 3 步开始运行。

| 阶段 | 谁在运行 | 主要工作 | 怎么判断进度 |
|---|---|---|---|
| 1. 复位与早期固件 | Boot ROM、平台早期固件 | CPU 从复位入口开始执行。典型开发板会选择启动介质，加载后续固件，并在早期启动链中初始化 DRAM | 出现 U-Boot 主程序的横幅，说明启动链至少已经走到 U-Boot。Boot ROM 本身可能没有串口输出 |
| 2. 引导加载器 | 常见的是 U-Boot，也有平台使用 UEFI | 选择启动项，准备内核镜像、设备树、启动参数，以及可选的 initramfs，然后跳转到内核入口 | U-Boot 打印 `Starting kernel ...` 表示它已经走到准备交接的位置。看到 Linux 自己的日志，才能确认内核已执行到对应位置 |
| 3. 内核初始化 | Linux 内核 | 从架构相关入口进入 `start_kernel()`，建立内存管理、中断、调度等基础设施，再初始化驱动、发现设备 | `Linux version ...` 是内核已经运行的证据。随后出现的串口、存储控制器和块设备日志，可以继续缩小定位范围 |
| 4. 建立根文件系统并启动 PID 1 | 内核，以及可选的早期用户空间 | 有两条常见路径。内核可以直接挂载最终根文件系统并执行 `/sbin/init`，也可以先执行 initramfs 里的 `/init`，由它寻找并切换到最终根文件系统 | 直接挂根时常见 `VFS: Mounted root ...`。走 initramfs 时，可以让 `/init` 第一行主动打印标记，准确观察内核与用户空间的交界 |
| 5. 用户空间初始化 | PID 1，例如 BusyBox init 或 systemd，以及它启动的进程 | 执行启动脚本、挂载其余文件系统、启动服务和登录终端 | 能看到启动脚本或 systemd 的输出，说明已经进入用户空间。登录提示符则是更晚的里程碑 |

## 阶段1 复位与早期固件

当开发板接通电源之后，linux启动过程就会立即开始，最先运行的软件是BootROM，它要解决的问题是：刚上电时，所有的外部设备都没办法使用（包括DDR，SD/SSD硬盘），CPU如何过渡到下一步阶段？

当CPU刚刚解除复位状态，就能够访问的资源是：
- CPU
- 片内ROM：存放BootROM的代码
- 片内SRAM：用来运行BootROM的代码和MLO
- 配置启动寄存器：Boot ROM 通常可以读取复位时锁存的启动引脚状态、启动模式寄存器或 eFuse 配置，据此选择启动路径。我们在给Jetson刷机的时候，“让Jetson进入Recovery模式”本质上就是改变启动寄存器的锁存状态。
- SD、eMMC、SPI Flash 等启动驱动：取决于该芯片的 ROM 支持哪些启动方式。选中某种介质后，ROM 会配置所需的引脚、时钟和控制器，使它能读出启动镜像。类似于安装硬盘的驱动程序，有的SOC根本不支持SPI Flash启动，那无论如何都没办法。
- USB、UART：某些芯片的 ROM 支持通过 USB 或 UART 下载镜像，通常要进入相应的启动模式。比如Jetson。

启动完Boot ROM之后我们就能够去访问SD卡/eMMC等类硬盘了，硬盘里面装载着第一阶段引导程序（MLO），这时候BootROM程序将MLO加载至片内SRAM，开始运行MLO,MLO程序中最重要的工作就是初始化外部RAM。

当MLO工作完成之后，就能够访问的资源是：
- 外部 DDR：在很多 ARM SoC 上，Boot ROM 刚开始执行时 DDR 还未初始化。常见做法是先在片内 SRAM 运行小型加载程序，由它初始化 DDR。因为后面的U-Boot程序/UEFI程序占用空间比较大，片内SRAM是远远不够的。

拿熟悉的 SD 卡启动来说，可以把这个过程想得很具体：CPU 先从片内 ROM 取指；ROM 根据启动配置选中 SD 卡；接着配置 SD 控制器，从卡上读出一段镜像，写到片内 SRAM；最后跳到 SRAM 里的入口地址。这一路可以在 DDR 尚未可用 的情况下完成。

## 阶段2 引导加载器

沿用上面从 SD 卡启动的例子，MLO 初始化 DDR，把 U-Boot 主程序从 SD 卡读入 DDR，然后跳到它的入口。串口出现 U-Boot 主程序的版本横幅，说明 CPU 已经开始运行 U-Boot。接下来以 ARM64 开发板上的 U-Boot 为例，看它怎样启动 Linux。

1. **选定启动项。** U-Boot 按自己的板级配置初始化需要的外设。自动启动倒计时结束后，它执行 `bootcmd` 指定的命令。例如，板子可以配置成从 SD 卡的启动分区读取 `extlinux/extlinux.conf`，再按选中的条目找到内核和设备树。想知道手里的板子实际走哪条路径，可以在倒计时时按键进入 U-Boot 命令行，用 `printenv bootcmd` 查看起点。
2. **把启动文件读入 DDR。** 对于使用设备树的 ARM64 系统，常见的文件有内核镜像 `Image` 和与板型匹配的设备树 `.dtb`。设备树描述内存、串口、存储控制器等硬件，后面 Linux 会用它识别这块板子。如果启动项指定了外部 initramfs，U-Boot 也会把它读入 DDR。这些文件在内存中各占一段空间，加载地址和大小常能在串口日志里看到。
3. **准备 Linux 的启动参数。** 例如 `console=ttyAMA0 root=UUID=... rootfstype=ext4`，分别告诉 Linux 用哪个控制台、去哪里找最终根文件系统，以及根文件系统的类型。在设备树启动路径上，U-Boot 把最终命令行放进设备树的 `/chosen/bootargs`；如果加载了外部 initramfs，也会在 `/chosen` 中记录它的内存范围。这里的启动分区和最终根分区可以不同。比如 U-Boot 已经从 SD 卡读到了内核，但传入的根分区 UUID 写错了，故障仍然可能到阶段 4 才表现出来。
4. **跳到内核入口。** 对于 ARM64 的 `Image`，U-Boot 常用 `booti` 完成交接，按 ARM64 启动约定把设备树的物理地址放进寄存器 `x0`。串口上的 `Starting kernel ...` 由 U-Boot 打印，说明它已经走到交接前。下一步如果看到 `Booting Linux on physical CPU` 或 `Linux version ...`，就有了来自 Linux 自身的执行证据。如果停在两者之间，除了检查镜像和设备树，还要核对 `console=` 指定的串口，因为切换到内核后，串口输出由 Linux 接管。

**SD 卡上要放什么？** 如果整条链都从 SD 卡启动，卡上要有 SoC 规定的第一阶段加载程序（部分平台称为 MLO）、U-Boot、内核、设备树和根文件系统。前两者也可以在板载 SPI Flash 中。内核和设备树可以分别存放或一起打包，根文件系统通常直接做成卡上的 ext4 分区。是否需要单独的 initramfs 取决于挂根方式。

**设备树和控制权是什么关系？** 可以把交接想成换司机：设备树是提前放好的车辆说明书，`x0` 告诉接班司机去哪里找它，跳转到内核入口才是换司机的时刻。如果 U-Boot 因缺少 DTB 而中止，CPU 仍在运行 U-Boot；如果已经跳转，但 DTB 地址无效，CPU 可能已经执行了 Linux 指令，随后在打印第一条日志前就停住。

## 阶段3 内核初始化

在前两轮 QEMU 实验中，QEMU 都把 ARM64 内核放入 RAM，生成与虚拟板匹配的设备树，然后直接启动内核。看到 `Linux version ...` 后，接着看它发现了哪些设备。比如第二轮的 `virtio_blk ... [vda]` 表示内核已经发现虚拟磁盘，此时还要等挂根日志才能确认 ext4 可用。

### QEMU 启动命令和控制台

```bash
exec qemu-system-aarch64 -machine virt -cpu cortex-a57 -m 512M -nographic \
  -kernel Image -initrd initramfs.cpio.gz -append 'console=ttyAMA0 rdinit=/init'
```

| 参数 | 在第一轮实验中的作用 |
|---|---|
| `exec qemu-system-aarch64` | 让宿主机上运行脚本的进程执行 ARM64 整机模拟器。行末的反斜杠用于续行。 |
| `-machine virt`、`-cpu cortex-a57`、`-m 512M` | 分别选择虚拟板型、CPU 型号和 512 MiB 内存。 |
| `-nographic` | 关闭图形显示，将虚拟串口接到当前宿主机终端。 |
| `-kernel Image`、`-initrd initramfs.cpio.gz` | 指定内核和初始根文件系统归档。QEMU 将两者放入 RAM，内核负责解包归档。 |
| `-append 'console=ttyAMA0 rdinit=/init'` | 把引号内的文字传给内核，指定 Linux 控制台和 initramfs 中的第一个用户程序。 |

真实板子的串口控制器通常由芯片厂商在 SoC 的 `.dtsi` 中描述，板级开发人员再按原理图在 `.dts` 中配置引脚和默认输出。QEMU 则按 `virt` 的硬件模型生成设备树。本实验可用三条命令分别核对硬件路径、启动参数和最终启用的控制台：

```sh
cat /proc/device-tree/chosen/stdout-path; echo
cat /proc/cmdline
cat /sys/class/tty/console/active
```

`/proc/cmdline` 是本次内核命令行的只读记录。第一轮实测去掉整个 `-append` 后，它只输出空行，串口仍出现 shell：设备树的默认输出指向 `/pl011@9000000`，活动控制台包含 `ttyAMA0`，而内核默认就会尝试执行 initramfs 中的 `/init`。

## 阶段4 建立根文件系统并启动 PID 1

两轮实验的内核都在 RAM 中执行。“从内存启动”和“从磁盘启动”在这里描述的是 **根目录 `/` 从哪里来**。

| 观察点 | 第一轮：内存根文件系统 | 第二轮：直接挂载磁盘 |
|---|---|---|
| 根从哪里来 | 内核把 initramfs 解包到内存中的 `rootfs`。 | QEMU 用 `-drive` 和 `-device virtio-blk-device` 接入 `rootfs.ext4`。整块盘直接格式化为 ext4，内核按 `root=/dev/vda rootfstype=ext4 rw` 挂根。 |
| 谁是 PID 1 | 内核执行 `/init`。脚本把输入输出接到 `/dev/console`，挂载 `/proc` 和 `/sys`，最后用 `exec /bin/sh -i` 让交互式 shell 接替它，PID 仍为 1。 | 内核打印 `VFS: Mounted root (ext4 filesystem)` 后执行磁盘上的 `/sbin/init`。BusyBox init 保持 PID 1。 |
| 怎样验证 | `awk '$2 == "/" {print}' /proc/mounts` 显示 `rootfs / rootfs`，说明内存根已可用。关机后其中的修改消失。 | 同一条命令显示 `/dev/root / ext4`。在 `/root` 写入的文件正常关机后保留在磁盘镜像中。 |

第二轮没有传入 initramfs，因此内核必须在挂根前就能驱动 virtio 磁盘并读取 ext4。第一轮的 Alpine 内核直接挂盘时报 `unknown-block(0,0)`，第二轮改用了能直接挂根的 TuxBoot ARM64 内核。

### 香橙派实例：进入 initramfs 后怎样查根分区

香橙派把这两部分串了起来：先运行内存中的 `/init`，由它找到磁盘根分区、挂载并切换过去，再启动正式系统。意外出现 `(initramfs)` 提示符，说明早期用户空间已经能运行。仅凭这个提示符，还无法断定设备树、分区或 UUID 中的哪一项出了问题。

1. 执行 `cat /proc/cmdline` 看预期目标。`root=UUID=...` 可能来自启动分区的 `extlinux/extlinux.conf`、`orangepiEnv.txt` 或 U-Boot 环境，由引导程序传入。
2. 执行 `cat /proc/partitions` 和 `blkid` 看实际设备。截图里只有整盘 `/dev/mmcblk0`，其 `PTUUID` 标识 GPT 分区表；应与 `root=UUID=` 比较的是 ext4 超级块中的文件系统 `UUID`。如果参数写的是 `root=PARTUUID=`，则比较分区的 `PARTUUID`。
3. 若根预期在这张卡上，却只看到整盘，先用 `dmesg | grep -Ei 'mmc|gpt|partition|I/O error|timeout'` 查分区扫描和读卡日志。等预期分区出现并能读出其文件系统 UUID，再核对启动配置。重新格式化根分区或混用两套镜像，都可能让配置仍引用旧 UUID。

## 阶段5 用户空间初始化

第二轮的 BusyBox init 读取 `/etc/inittab`，运行启动脚本，再通过 getty 拉起串口登录。看到 `disk-lab login:` 并成功登录，就是这轮实验的完成标志。登录后 `cat /proc/1/comm` 显示 `init`，`echo $$` 显示当前 shell 自己的 PID。实际产品还要按用途验收，例如采集板要等采集服务就绪。

两轮都能在串口输入命令：控制台负责输入输出，shell 负责解释命令，内核继续调度进程。第一轮直接退出 PID 1 的 shell 会触发内核 panic，可以按 **Ctrl+A**、松开后按 **x** 退出 QEMU。第二轮使用 `poweroff` 正常关机，让磁盘写入完成。
