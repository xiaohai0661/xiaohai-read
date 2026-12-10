# Xiaohai Read

网文阅读器 · 单文件网页 + 安卓 APK + Windows 安装包。

## 安装

- 安卓：下载 Release 里的 `xiaohai-read.apk`，允许「未知来源」安装。安卓 8 以上首次安装需在系统设置里给安装权限。
- Windows：下载 `xiaohai-read-setup.exe` 安装。
- 网页版：https://4mbfbmqms6xmr.doubao.link/app/app_17kn55ddq9c

## 检查更新

App 内「设置 → 应用 → 更新清单地址」填：

```
https://github.com/xiaohai0661/xiaohai-read/releases/latest/download/update.json
```

App 启动后每 6 小时静默检查一次，有新版本会在设置上打角标。

## 发新版本

1. 改版本号，重新出包，文件名保持 `xiaohai-read.apk` / `xiaohai-read-setup.exe`。
2. 改 `update.json` 里的 `version`、`notes`、`pubDate`。
3. 新建一个 Release，把这三个文件作为附件上传。

清单地址和下载地址都不用改，`latest/download/` 永远指向最新 Release。