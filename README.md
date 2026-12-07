# HTC Droid Incredible (ADR6300) — Android 2.2 + Sense 移植到 QEMU(goldfish)`n`n初代 HTC Droid Incredible（Verizon，ADR6300）的 Android 2.2 (Froyo) + HTC Sense 系统镜像，在老金鱼 emulator-arm（goldfish 引擎）上跑通进系统。`n`n## 关键结论：必须用软件 GL`n`n原版 system.img 的 egl.cfg 同时挂了 android 与 adreno200，并带 qsd8k gralloc，在 goldfish 上必崩，现象是纯黄屏。`n`n可用方案是 system_softgl.img：`n- egl.cfg 只保留 0 0 android`n- lib/hw 只保留 gralloc.default.so（外加 gps / lights / sensors）`n- build.prop 里 ro.sf.hw=0`n- 渲染走 libGLES_android.so（软件光栅）`n`n实测日志可证实：LayerAnimationFactory::init: 480 x 800、loaded /system/lib/egl/libGLES_android.so、Boot is finished (19858 ms)，HTC 开机动画两个 part 正常播完。`n`n## 启动`n`nemulator-arm.exe -avd HTC_Incredible_22 -sysdir %DIR% -kernel %DIR%\kernel_armv7 -ramdisk %DIR%\ramdisk.img -system %DIR%\system_softgl_dbus.img -initdata %DIR%\userdata.img -partition-size 512 -memory 512 -port 5554 -skin 480x800 -gpu off -qemu -cpu cortex-a8`n`n-gpu off 必须保留；-cpu cortex-a8 与 kernel_armv7 配套（换 kernel-qemu + arm926 会 Attempted to kill init）。`n`n## Release 附件`n- system_softgl.img（258,403,200 B，可用系统镜像）`n- kernel_armv7（1,608,880 B）`n- ramdisk.img（152,879 B）`n- userdata.img（4,048,704 B）`n- Star_HTC_Droid_Incredible_22.bat（启动脚本）`n`n## 已知问题`n- 开机无声音：goldfish 音频通路在 -gpu off 下不通`n- 开机动画偏晚：软 GL 需等 SurfaceFlinger 建好 surface 后才拉 bootanim`n- 首次进系统是 HTC 欢迎向导（SetupWizard），点 Skip 后才进 Rosie 桌面`n- adreno200 硬件加速驱动未打通

## dbus.conf 读取失败的修复（v1.0 新增镜像）

原镜像里 `/system/etc/dbus.conf` 权限是 `0640 root:root`，而 `init.rc` 里 `service dbus` 以
`user bluetooth` 运行，且 `/system/etc/passwd`、`/etc/group` 整个缺失 —— 于是 init 每次拉起
dbus 都失败并无限重试，日志疯狂刷 `dbus.conf` 读不了。

两种修法，按需选一个：

1. `system_softgl_dbus.img`（258,411,648 B，MD5 `3f48c5408551ce7a4082ac600112eac6`）
   —— dbus.conf 改 0644，并补上 passwd / group 的 `bluetooth`、`net_bt_admin`、`net_bt_stack`
   条目，让 dbus 真正能起来。配原 `ramdisk.img` 用。
2. `ramdisk_nodbus.img`（152,783 B）—— 在 `init.rc` 里给 `service dbus` 加 `disabled`，
   直接不启动它。配原 `system_softgl.img` 用，镜像不用重打包。

注意：这两种组合不要混用（nodbus 的 ramdisk 已经关掉 dbus，再配 dbus 版镜像等于白改）。
## AVD 配置（免创建，直接解压）

Release `avd-v1.0` 的 `HTC_Incredible_22_AVD.zip`（67,449,879 B）就是 HTC_Incredible_22 的**整个 AVD 文件夹**，不用 avdmanager / emulator 去新建：

1. 解压到你的 avd 目录（如 `F:\AndroidEmu\avd`），解压后应出现 `avd\HTC_Incredible_22.avd\` 与 `avd\HTC_Incredible_22.ini`
2. 打开 `HTC_Incredible_22.ini`，把 `path=` 改成你自己的绝对路径，例如 `path=D:\xxx\avd\HTC_Incredible_22.avd`
3. 启动前设 `set ANDROID_AVD_HOME=<你的 avd 目录>`
4. 运行 `Star_HTC_Droid_Incredible_22.bat`，里面的 `-sysdir`、`-kernel`、`-system`、`-initdata` 路径按你的目录同步改

包内已含 `config.ini`（hw.ramSize=1024、480x800、abi.type=arm、tag.id=android-8）、`hardware-qemu.ini`、`emulator-user.ini`、`cache.img`、`userdata-qemu.img`。因为带了 userdata-qemu.img，首次开机直接是已跳过欢迎向导的状态。