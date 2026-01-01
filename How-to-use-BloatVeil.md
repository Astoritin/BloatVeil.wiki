## Steps / 步骤
1. Flash BloatVeil, the steps is just like how do you flash other Magisk modules.
2. Use [App Manager](https://github.com/MuntashirAkon/AppManager) to search for the pre-installed app names you want to "remove".
3. Open the app details page and copy its source directory (the full path or the directory name is okay, just do it as you like).
> Use Root Explorer, MT Manager or MiXplorer to manually locate and copy the directory names of pre-installed apps under `/system` is okay too.
4. Open the file `/data/adb/bloat_veil/targets.txt` and paste the bloatwares directories, **one per line**.
5. Save the changes to `targets.txt` and reboot your device to observe the results.   
   
_For example, I need to uninstall XiaoAi Voice Assistant, so I will get the directory XiaoAi Voice Assistant located in by AppManager and soon get its name `VoiceAssistAndroidT`, then copy `VoiceAssistAndroidT` and add it into `targets.txt` , save the changes and reboot my device._
***
1. 刷入 BloatVeil ，步骤跟你刷入其他 Magisk 模块的操作一样
2. 打开 [App Manager](https://github.com/MuntashirAkon/AppManager) 以查找你想“移除”的预装软件名称
3. 打开应用详情页面并复制其来源目录 (完整路径或者仅目录名称都可以，怎么喜欢怎么来)
> 你也可以通过 Root Explorer, MT管理器 或 MiXplorer 自行定位和复制位于 `/system` 下预装软件的目录名
4. 打开配置文件 `/data/adb/bloat_veil/targets.txt` 并粘贴这些目录名，**一行一个**
5. 保存 `targets.txt` 的改动并重新启动你的设备以观察结果   
   
_例如：我需要卸载小爱同学，那么我会通过 AppManager 查看小爱同学所在的文件夹，得知其名字是 VoiceAssistAndroidT，然后将 VoiceAssistAndroidT 复制到 targets.txt ，回车并保存更改后重启设备。_

# BloatVeil / 预装软件面纱
A bloatware vanishing act on the system / 预装软件，于系统启动时悄然隐去
## What is "BloatVeil"? / 什么是 “预装软件面纱”？
- A Magisk module for "removing" pre-installed APP(s) systemlessly.
- BloatVeil hides targeted pre-installed APP(s) during boot so system skips loading them.
- _No pre-installed APP(s) are deleted: they just stay out of sight as booting system._
***
- 一个不修改系统分区的前提下“移除”预装软件的 Magisk 模块。
- 在系统启动时，BloatVeil 将指定预装软件“掩盖在面纱下”，这样系统就不会加载它们。
- *预装软件并没有被删除，它们只是在系统扫描过程中“不可见了”。*
## Supported Root Solution / 支持的 Root 方案
- [Magisk](https://github.com/topjohnwu/Magisk) (Recommend!/推荐!)
- [KernelSU](https://github.com/tiann/KernelSU)
- [APatch](https://github.com/bmax121/APatch)   
   
*For KernelSU/APatch, you may need to flash [MetaModule](https://kernelsu.org/guide/metamodule.html) before flashing BloatVeil*   
*对 KernelSU/APatch, 在刷入 BloatVeil 前你可能需要刷入[元模块](https://kernelsu.org/zh_CN/guide/metamodule.html)*
## Steps / 步骤
1. Flash BloatVeil, the steps is just like how do you flash other Magisk modules.
2. Use [App Manager](https://github.com/MuntashirAkon/AppManager) to search for the pre-installed app names you want to "remove".
3. Open the app details page and copy its source directory.
> Use Root Explorer, MT Manager or MiXplorer to manually locate and copy the directory names of pre-installed apps under `/system` is okay too.
4. Open the file `/data/adb/bloat_veil/targets.txt` and paste the bloatwares directories, **one per line**.
5. Save the changes to `targets.txt` and reboot your device to observe the results.   
   
_For example, I need to uninstall XiaoAi Voice Assistant, so I will get the directory XiaoAi Voice Assistant located in by AppManager and soon get its name `VoiceAssistAndroidT`, then copy `VoiceAssistAndroidT` and add it into `targets.txt` , save the changes and reboot my device._
***
1. 刷入 BloatVeil ，步骤跟你刷入其他 Magisk 模块的操作一样
2. 打开 [App Manager](https://github.com/MuntashirAkon/AppManager) 以查找你想“移除”的预装软件名称
3. 打开应用详情页面并复制其来源目录
> 你也可以通过 Root Explorer, MT管理器 或 MiXplorer 自行定位和复制位于 `/system` 下预装软件的目录名
4. 打开配置文件 `/data/adb/bloat_veil/targets.txt` 并粘贴这些目录名，**一行一个**
5. 保存 `targets.txt` 的改动并重新启动你的设备以观察结果   
   
_例如：我需要卸载小爱同学，那么我会通过 AppManager 查看小爱同学所在的文件夹，得知其名字是 VoiceAssistAndroidT，然后将 VoiceAssistAndroidT 复制到 targets.txt ，回车并保存更改后重启设备。_
## Notes / 注意
1. `targets.txt` supports commenting out entire lines with the "#" symbol. BloatVeil will ignore commented lines and empty lines.
2. BloatVeil supports custom paths, for example: `/system/app/MiVideo`. In this case, BloatVeil will directly process the custom path without scanning other system directories.
3. To save the time and reduce the cost of resources, now BloatVeil will update the items of `targets.txt` into the system path bloatwares located in automatically in each time booting. You can read the chapter `Config File` to know.
4. If the resource directory starts with `/data`, it means the app was installed as first booting after the initial of ROM setup. You can uninstall it manually and should NOT add it to `targets.txt`, as BloatVeil's processing will not affect such apps.
***
1. `targets.txt` 支持"#"号注释整行和项目旁存在注释，BloatVeil 不会处理被注释掉的行和空行。
2. BloatVeil 支持自定义路径，例如：`/system/app/MiVideo`。此时 BloatVeil 会直接处理该自定义路径而不会再扫描其他系统文件夹。
3. 为了节省时间和减少资源消耗，现在`targets.txt`会随着每次系统启动自动更新为预装APP对应的系统目录，你可以查阅“配置文件”部分进行了解。
4. 若你看到的资源目录以 `/data` 开头，则说明该APP是安装完ROM后的第一次初始化安装上的，实质上属于用户应用，只是内置于ROM的刷机包的特定目录。这类应用可以自行卸载，并且只有恢复出厂设置时才可能重新被自动安装，请不要加入到 `targets.txt` 中，因为BloatVeil的处理也不会对这类软件生效。

## Configuration File / 配置文件
Please open the configuration file `/data/adb/bloat_veil/settings.conf` to view and modify the settings if needed.   
如有需求请打开配置文件`/data/adb/bloat_veil/settings.conf`查看并修改。
### Core Function / 核心功能
1. **`hide_mode`**: the method of BloatVeil blocking bloatwares.
- `MB` (Mount Bind), a method that is generally applicable to various Root solutions in most ROMs.  
- `MR` (Magisk Replace), a method specific to Magisk.  
- `MN` (Make Node), a method available for Magisk 28102+、KernelSU, and APatch.
- `ME` (Mount Empty apkfile), a method available for nearly each root solution supports mounting.
In `settings.conf`, the default value of BloatVeil is `MB` (Mount Bind), since the method has the highest compatibility.   
   
2. **`mb_umount_bind`**: As `hide_mode` setting to `MB` (Mount Bind) and this option is enabled, BloatVeil will unmount the mount points created by itself and hide the traces by module itself. It is set to `true`(enable) by default.
> You do NOT need to change this option usually.
***
1. **`hide_mode`**: BloatVeil 屏蔽预装软件的方式。
- `MB` (Mount Bind), 是在绝大多数ROM内的各种Root方案通用的方法。
- `MR` (Magisk Replace), 是 Magisk 专用的方法。
- `MN` (Make Node), 是 Magisk 28102+、KernelSU 和 APatch 可用的方法。
- `ME` (Mount Empty apkfile), 是近乎所有的支持挂载的Root方案通用的方法。
> 在`settings.conf`中，默认值为 `MB` (Mount Bind)，因为该方案兼容性最高。
2. **`mb_umount_bind`**: 当 `hide_mode` 被设定为 `MB` (Mount Bind) 且该选项被启用时，BloatVeil 会卸载由自身创建的挂载点，进而隐藏被处理的痕迹，默认情况下为`true`(启用)。
> 正常情况下无需修改该选项的状态。
### Brick Rescue / 救砖
1. **`brick_rescue`**: To set if module inbuilt brick rescue mode has enabled. The default value is `true`.
> If setting `brick_rescue=false`, BloatVeil will do NOTHING if detecting device cannot boot.
2. **`brick_timeout`**: Sets the timeout for determining if the device has bricked. It requires a positive integer, measured in seconds.
> If it is not set in `settings.conf`, the default value is `300 seconds (5 minutes)`.
3. **`brick_and_disable`**: Determines whether the module should automatically disable itself when the device is detected as bricked. By default, it is set to `true` (enabled), but you can set it to `false` to disable this feature.
> When enabled, the module will disable itself to prevent further issues. If you set it to `false`, the module will only skip mounting without disabling itself. This allows you to troubleshoot and reboot the system after removing unstable items from `targets.txt`, without needing to re-enable the module via Root manager manually.
4. **`last_worked_target_list`**: The worked target list at the last time feature. BloatVeil will backup the latest `targets.txt` can boot successfully, and restore it and reboot again as detecting device cannot boot. It is set to `true` (enable).
> This options cannot work with `brick_and_disable` enabled. That means if enable `brick_and_disable`, the option `last_worked_target_list` will NOT take effect logically.
***
1. **`brick_rescue`**：设定是否启用模块内置的救砖模式，默认情况下为`true`。
> 若设定 `brick_rescue=false`，则在检测到无法开机时，BloatVeil不会采取任何行动。
2. **`brick_timeout`**：设定判断设备变砖的时限(Timeout)，要求正整数，以秒为单位。
> 如果不在`settings.conf`中指定，则默认值是`300`秒(5分钟)。
3. **`brick_and_disable`**：设定是否在触发设备变砖时自动禁用该模块。默认情况下为`true`(启用)，你也可以设置为`false`以禁用该功能。
> 当启用时，模块会在触发救砖模式时自我禁用以防止潜在问题。若禁用，则模块在检测到设备变砖时就**只会跳过挂载而不会自我禁用**，在排除`targets.txt`中的不稳定项目后即可自行重新启动，无需再进入Root管理器重新启用本模块。
4. **`last_worked_target_list`**：最后一次正确目标列表，BloatVeil 会备份最新的能够启动系统的 `targets.txt`，并在检测到设备无法开机时尝试恢复该列表文件并重新启动设备，默认情况下为`true`(启用)。
> 该选项与 `brick_and_disable` 无法同时启用，若启用 `brick_and_disable` 则 `last_worked_target_list`(最后一次正确目标列表) 功能在逻辑上无法生效。
### Target List optimization / 目标列表优化
1. **`auto_update_target_list`**: Control the behavior whether to update the items in `targets.txt` to the paths of bloatwares apps during each boot. By default, it is set to `true` (enabled) to speed up system boot.
> If you prefer to keep your custom comments or retain items in `targets.txt` that were not found by the module, you can set this to `false`.
***
1. **`auto_update_target_list`**：每次启动时是否更新 targets.txt 中的项目为预装应用所在路径，默认情况下为`true`(启用)以加快下次系统的启动速度。
> 如果你不希望自己在 `targets.txt` 中编辑的内容(例如注释或者保留未找到的项目)被模块自动更新覆盖掉，则可以设定为`false`。
