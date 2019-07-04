经过一系列测试，得出如下结论：
- .NET 2.0 版**无论如何**都不支持 TLS 1.1、1.2
- .NET 4.0 版在本机**未安装** .NET Framework 4.5 的情况下**不支持** TLS 1.1、1.2

综上，服务端使用 Modern TLS 发布订阅的用户请使用 .NET 4.0 版客户端，并在本机安装 .NET Framework 4.5。

#### 备注：.NET Framework 兼容性说明
- .NET Framework 4.5/4.6 支持 Windows 7 SP1、Windows 2008 R2 SP1 或更高版本。