# doubao-gateway-updates

豆包网关 Android 应用内更新使用的静态版本清单仓库。不运行服务、不存账号数据。

## 当前版本

- `versionCode`: 20
- `versionName`: 1.5.0
- APK: `https://aka.doubaocdn.com/s/Q34gfENiz1`
- 主清单: `https://raw.githubusercontent.com/mod1900/doubao-gateway-updates/main/update.json`
- 镜像: `https://cdn.jsdelivr.net/gh/mod1900/doubao-gateway-updates@main/update.json`

## update.json 字段

```json
{
  "versionCode": 21,
  "versionName": "1.5.1",
  "apkUrl": "https://example.com/doubao-gateway-1.5.1.apk",
  "apkUrls": ["https://example.com/doubao-gateway-1.5.1.apk"],
  "sha256": "64位小写十六进制",
  "sizeBytes": 1327021,
  "notes": "更新说明"
}
```

- `versionCode` 必须严格大于客户端当前版本，客户端只认它。
- 下载地址必须是 HTTPS；`apkUrls` 可放多个镜像，客户端按顺序回退。
- `sha256` 必须是安装包原文的 SHA-256；客户端下载后会校验，不匹配直接丢弃。
- 安装包必须继续使用 `b4fe0d5c…` 这张证书签名，否则系统拒绝覆盖安装。

## 发一个新版本

1. 构建并签名 APK，确认 `versionCode` 比上一版大。
2. 计算 `sha256sum 豆包网关-X.Y.Z.apk` 和文件大小。
3. 把 APK 上传到公开 HTTPS 地址：可以放本仓库的 GitHub Release 资产，也可以继续用 CDN。
4. 修改 `update.json`：写入新的 `versionCode`、`versionName`、`apkUrl`/`apkUrls`、`sha256`、`sizeBytes`、`notes`。
5. 提交后打开主清单地址确认 JSON 可访问；客户端下次检查即可看到新版本。

> 客户端只信任内置的主清单地址，不会接受任意下发的安装包；更新安装始终由系统安装器确认，不能静默安装。
