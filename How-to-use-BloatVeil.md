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

## Configuration File / 配置文件
Please open the configuration file `/data/adb/bloat_veil/settings.conf` to view and modify the settings if needed.

### Core Function / 核心功能
1. **`hide_mode`**: the method of BloatVeil blocking bloatwares.
- `MB` (Mount Bind), a method that is generally applicable to various Root solutions in most ROMs.  
- `MR` (Magisk Replace), a method specific to Magisk.  
- `MN` (Make Node), a method available for Magisk 28102+、KernelSU, and APatch.
- `ME` (Mount Empty apkfile), a method available for nearly each root solution supports mounting.
In `settings.conf`, the default value of BloatVeil is `MB` (Mount Bind), since the method has the highest compatibility.   
   
2. **`mb_umount_bind`**: As `hide_mode` setting to `MB` (Mount Bind) and this option is enabled, BloatVeil will unmount the mount points created by itself and hide the traces by module itself. It is set to `true`(enable) by default.
> You do NOT need to change this option usually.
### Brick Rescue / 救砖
1. **`brick_rescue`**: To set if module inbuilt brick rescue mode has enabled. The default value is `true`.
> If setting `brick_rescue=false`, BloatVeil will do NOTHING if detecting device cannot boot.
2. **`brick_timeout`**: Sets the timeout for determining if the device has bricked. It requires a positive integer, measured in seconds.
> If it is not set in `settings.conf`, the default value is `300 seconds (5 minutes)`.
3. **`brick_and_disable`**: Determines whether the module should automatically disable itself when the device is detected as bricked. By default, it is set to `true` (enabled), but you can set it to `false` to disable this feature.
> When enabled, the module will disable itself to prevent further issues. If you set it to `false`, the module will only skip mounting without disabling itself. This allows you to troubleshoot and reboot the system after removing unstable items from `target.conf`, without needing to re-enable the module via Root manager manually.
4. **`last_worked_target_list`**: The worked target list at the last time feature. BloatVeil will backup the latest `target.conf` can boot successfully, and restore it and reboot again as detecting device cannot boot. It is set to `true` (enable).
> This options cannot work with `brick_and_disable` enabled. That means if enable `brick_and_disable`, the option `last_worked_target_list` will NOT take effect logically.

### Target List optimization / 目标列表优化
1. **`auto_update_target_list`**: Control the behavior whether to update the items in `target.conf` to the paths of bloatwares apps during each boot. By default, it is set to `true` (enabled) to speed up system boot.
> If you prefer to keep your custom comments or retain items in `target.conf` that were not found by the module, you can set this to `false`.