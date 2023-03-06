>本指南基于[Instructions thread for (nabu) Mi Pad 5 on ArrowOS](https://k001droid.medium.com/instructions-thread-for-nabu-mi-pad-5-on-arrowos-9be3c4054c0a)翻译。文中 ArrowOS 将会替换为 PixelExperience。你可前去源页面为作者 k001droid 打赏。
>
>This chinese guide based on [Instructions thread for (nabu) Mi Pad 5 on ArrowOS](https://k001droid.medium.com/instructions-thread-for-nabu-mi-pad-5-on-arrowos-9be3c4054c0a). All "ArrowOS" will replace to PixelExperience. You can go to origin page to donate k001droid.

# PixelExperience 13.0 系统
>PixelExperience 13 系统基于 Android 13 系统制作。需要基于 MIUI 13（及以上）版本并包含 MIUI vendor 的固件作为前置。 本系统使用默认 OEM 加密方式，即具有元数据密钥加密的 FBE v2。也默认支持 F2FS 作为用户储存空间的文件系统。

## 前期准备
* PixelExperience 系统文件。你可在[本项目 Release](https://github.com/SummonHIM/android_device_xiaomi_nabu-arrow/releases/latest) 中下载
* 基于你设备发行地区的 MIUI 13（及以上）固件。
* 解锁 bootloader 并下载 [PixelExperience Recovery](https://github.com/SummonHIM/android_device_xiaomi_nabu-arrow/releases/latest)

# 刷机指南介绍
注意： 该指南适用于所有第三方 Rom。你可以使用 PixelExperience Recovery 刷入所有第三方 Rom。刷入完毕后，A/B 分区将替换为刷机包内置 Recovery 即 boot.img。

## 若你是第一次从MIUI刷到第三方系统：
* 重启至 Fastboot（推荐使用[最新版本的 Fastboot 工具](https://developer.android.com/studio/releases/platform-tools)，大陆用户可使用[谷歌大陆镜像站](https://developer.android.google.cn/studio/releases/platform-tools)下载，旧版工具可能不支持 v_A/B 分区）
* 打开命令提示符并输入：
```Shell
fastboot -w
```
* 该操作将格式化设备中 Data 和 MetaData 分区
* 然后刷入 boot.img 和 vendor_boot.img。你可在 [ArrowOS Recovery](https://sourceforge.net/projects/kubersharma001/files/nabu/) 或 [PixelExperience Recovery](https://github.com/SummonHIM/android_device_xiaomi_nabu-arrow/releases/latest) 中下载
```Shell
fastboot flash boot boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```
* 小米平板 5 的 Recovery 有无法渲染面板 UI 的问题，但是 Recovery 运行是正常的。
```Shell
adb devices
```
* 该操作可显示当前连接设备的状态，若正常则可重启至 Sideload
```Shell
adb reboot sideload
adb sideload *输入刷机包路径或直接将文件拖入终端*
```
* 安装可能会持续 5-8 分钟。最后可能会卡在 47%，但是问题不大。刷入完毕终端会输出："xfer 1.00x"
* 即代表刷入成功！然后用 Recovery 再格式化一边 data。
```Shell
adb shell
recovery --wipe_data
adb reboot
```
搞定了！好好享受吧 :D

注意：如果还是不能启动，则推荐刷一遍 MIUI，开一次机，重启到 MIUI Recovery 并格式化 Data，然后回到第一步（除了 "fastboot -w"）开始重新刷机。

## 若你想换其他第三方 Rom
* 重启至 Recovery
* 小米平板 5 的 Recovery 有无法渲染面板 UI 的问题，但是 Recovery 运行是正常的。
```Shell
adb devices
```
* 该操作可显示当前连接设备的状态，若正常则可重启至 Sideload
```Shell
adb reboot sideload
adb sideload *输入刷机包路径或直接将文件拖入终端*
adb reboot
```
搞定了！好好享受吧 :D

# 一些 Sideload 时的疑难解答
问题 1： 有时候 `adb sideload` 会卡 10-15 分钟以上 47%，这意味着程序已挂起并且安装可能已损坏。
解决方案：重刷 boot.img，重启到 Recovery 并重刷一边系统。不用但系，你的数据很安全。

问题 2：刷 MIUI 固件 zip 显示 "xfer 0.0" 表示没有成功刷入。重启到 Sideload 尝试重刷。顺便也看看问题 3。

问题 3：刷 MIUI 固件或其他插件（如 Magisk）卡在 0%。
解决方案： 因为 Recovery 在提示确认签名认证，需要手动确认来通过认证。
1. 单击音量下
2. 单击电源键即可。adb 会运行到 47%。"xfer 1.0" = 刷入成功