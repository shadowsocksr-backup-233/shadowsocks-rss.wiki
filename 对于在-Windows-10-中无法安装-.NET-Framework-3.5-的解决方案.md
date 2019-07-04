翻译自 **superuser**，[原文链接](https://superuser.com/questions/946988/cant-install-net-3-5-on-windows-10#947660)。

## 写在前面
**.NET Framework 3.5 是一个严重过时的版本，如无特别需要，建议使用基于 .NET Framework 4.0 构建的版本。**

## 解决方案
1. 下载一份 Windows 10 的**官方版**安装镜像。
2. （这里以 Windows 10 自带的虚拟光驱功能为例）挂载 Windows 安装镜像，假设盘符为 `D:`。
3. 使用管理员权限运行 `cmd` 或 `PowerShell` （快捷键 `Alt-x a`）。
4. 在打开的窗口中输入如下命令：（此处的 `D:\` 是你挂载 Windows 安装镜像的盘符）。
```
DISM /Online /Enable-Feature /FeatureName:NetFx3 /Source:D:\sources\sxs /All /LimitAccess
```
5. 稍等片刻，即可安装完毕。


