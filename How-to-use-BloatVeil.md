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