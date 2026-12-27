# EmailToMoney Resources

这里提供 EmailToMoney 可选数据包的[版本清单](manifest.json)。可下载的 ZIP 附件存放在 [Releases](https://github.com/LoopGo127/EmailToMoney-Resources/releases)。

## 检查更新

在「数据包管理」中选择美国五位邮编精简地址库，点击「检查更新」。程序会读取清单，显示推荐版本和下载大小。确认后才会下载和安装。

如果清单中的 `packages` 为空，表示目前没有可下载的资源。已安装的地址库和本地安装功能仍可使用。

## 发布规则

1. 确认资源允许公开分发，为新版本创建独立的 Release 并上传 ZIP。
2. 验证固定版本的附件链接可以匿名下载，核对 ZIP 的字节数和 SHA-256 摘要。
3. 更新 `main` 分支根目录的 `manifest.json`。每种资源只登记一个推荐版本，保留旧版附件。

清单采用 UTF-8 编码，格式版本为 `schema_version: 1`。程序目前支持的资源标识为 `us_zip5`。

| 字段 | 含义 |
| --- | --- |
| `version` | 与 ZIP 内 `package.json` 一致的版本号 |
| `url` | 本仓库固定版本的 HTTPS Release 附件地址 |
| `size` | ZIP 文件的字节数 |
| `sha256` | ZIP 文件的 SHA-256 摘要，使用 64 位小写十六进制字符串 |
