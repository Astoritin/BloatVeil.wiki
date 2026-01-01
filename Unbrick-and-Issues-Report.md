# Unbrick / 救砖

BloatVeil has a built-in brick recovery method. If the device takes too long to boot, it will automatically disable the module's mounting functionality and reboot.   
After rebooting, you will see a message in the module status.   
Please adjust `targets.txt` by removing entries that should not be disabled and reboot again.   
The default wait time is 120 seconds (2 minutes), meaning BloatVeil will disable itself and reboot after waiting for 2 minutes.If your system is updating, temporarily disable or uninstall this module and reinstall it later is recommended.   
***
BloatVeil 内置救砖机制，当检测到手机启动时间过长，会自动禁用模块的挂载功能并自动重启。   
重启后，你会在模块状态上看见相应信息，请自行调整 `targets.txt` ，删除不该被禁用的项目后重新启动。  
默认的等待时长是120秒（2分钟），也就是说 BloatVeil 会在等待2分钟后自我禁用并重新启动。   
若你的系统正在更新，请临时禁用或卸载该模块，之后再安装。

# Issues Report / 问题报告

Logs are saved in `/data/adb/bloat_veil/logs`, you can review them and submit them when reporting issues.   
**When reporting issues, please simply zip the entire `bloat_veil` folder and upload it.**
***
日志被保存在 `/data/adb/bloat_veil/logs`。   
**反馈问题时，请直接打包整个`bloat_veil`文件夹后上传。**