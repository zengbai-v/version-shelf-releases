# 版序 VersionShelf Windows 发行版
这是公开的二进制发行仓库；不包含程序源码、用户文档、历史或签名私钥。

## 下载
请从 Releases/latest 下载最新 VersionShelf-vX.Y.Z-win-user.zip，解压后双击 VersionShelf.exe。需要 Windows 10/11、.NET Framework 4.8、Git for Windows。原有项目及历史仍保存在本机。
2.2.0 初版因 .NET Framework 默认 TLS 协议不能连接 GitHub，2.2.1 已修复；如使用 2.2.0，请直接下载最新 ZIP。

## 软件更新
软件默认不联网。首次打开「软件更新」会预填公开 GitHub 发行地址。通过可信独立渠道核对发行者和完整公钥 SHA256 指纹后再确认保存；公开仓库不需要账号或令牌。可选择每 24 小时检查，下载及启用必须本人确认。原程序保留用于手动回退。

公钥 SHA256：c96440a936b2d9451ea7281353b7a7de261e29098f8a9d8ee557f0a19494edb7

每个正式 Release 使用不可变标签，提供签名 manifest.json、VersionShelf.exe 和用户 ZIP；用户 ZIP 内附文件 SHA256SUMS.txt。