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

联系当前的 QEMU 实验，`run.sh` 里的 `-kernel Image`、`-initrd initramfs.cpio.gz`、`-append 'console=ttyAMA0 rdinit=/init'`，分别指定了内核、初始根文件系统镜像和内核命令行。这次由 QEMU 直接安排内核启动，所以串口日志从 Linux 开始。进入 shell 后执行 `cat /proc/cmdline`，就能核对 Linux 实际收到的参数。

## 阶段3 内核初始化