# Loon 插件

由 https://github.com/Hey-sayiwanna/Surge-Modules 转换，原作者 Hey-sayiwanna。转换日期：2026-12-07。

要求 Loon 3.5.1 (983) 或以上。在插件管理中添加对应 Raw 链接，开启脚本、复写和 MitM，并安装信任 Loon 证书（AppleDirect 不需要 MitM）。

- [AppleDirect.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/AppleDirect.lpx)
- [EconomistPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/EconomistPure.lpx)
- [JDPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/JDPure.lpx)
- [PDDPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/PDDPure.lpx)
- [SanlianPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/SanlianPure.lpx)
- [TaobaoFlashPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/TaobaoFlashPure.lpx)
- [TencentVideoAdBlock.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/TencentVideoAdBlock.lpx)
- [TencentVideoHD-iPad.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/TencentVideoHD-iPad.lpx)
- [WeiboPure.lpx](https://raw.githubusercontent.com/ellasd/git/main/Loon/WeiboPure.lpx)

腾讯视频手机版与 HD 版不要同时启用。与其他同 App 净化插件可能冲突。

已完成正则、JavaScript 语法、参数引用检查，以及四个设置页的模拟 API 测试；未使用 Loon 原生解析器或真机流量验证。京东和淘宝闪购非 HTTPS 私有长连接拦截暂未启用。REJECT-NO-DROP 改为 REJECT，移除 pre-matching/extended-matching；不迁移 Surge 的 engine/max-size/script-update-interval/h2/auto-quic-block。腾讯视频如走 QUIC，请检查 Loon 的 QUIC 拦截设置。

脚本保留原作者远程地址，后续改动可能影响兼容性。本目录插件规则为转换快照，不会自动跟随上游 sgmodule 更新。此处仅提供插件，不包含代理节点。
