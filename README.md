# clashmeta-dl

ClashMeta for Android **2.11.35.Meta（arm64-v8a）** 的下载镜像。APK 与上游 GitHub Release 资产**逐字节相同**（哈希已核对，见下表）。

## 下载

正文里的 GitHub 直连：

```
https://github.com/Tinzlu/clashmeta-dl/releases/latest
```

国内加速（2026-12-03 实测，把 release 资产 URL 拼在镜像前缀后）：

| 成品链接 | 分块实测 | 字节校验 |
|---|---|---|
| `https://ghproxy.imciel.com/https://github.com/Tinzlu/clashmeta-dl/releases/download/v2.11.35-meta/ClashMeta.zip` | 0.52 MB/s | ✅ 一致 |
| `https://gh-proxy.com/https://github.com/.../ClashMeta.zip` | 0.22–0.50 MB/s | ✅ 一致 |
| `https://gh-proxy.org/https://github.com/.../ClashMeta.zip` | 0.33 MB/s | ✅ 一致 |
| `https://hk.gh-proxy.com/https://github.com/.../ClashMeta.zip` | 0.20 MB/s | ✅ 一致 |
| `https://ghproxy.net/https://github.com/.../ClashMeta.zip` | 0.12 MB/s | ✅ 一致，偏慢 |

已失效（实测 404 / 403 / 无响应）：`ghfast.top`、`ghproxy.cc`、`github.moeyy.xyz`、`gh.llkk.cc`、`gitdl.cn`、`ghp.ci`、`kkgithub.com`。
分块速度是本机经代理测的，国内直连通常另有高低，按自己网络挑一个能跑满的即可；46.7 MB 在 0.5 MB/s 下约 90 秒。

## 文件

`ClashMeta.zip` —— **AES-256 加密**压缩包，内含 `ClashMeta.apk`

| 项 | 值 |
|---|---|
| APK 文件名 | `ClashMeta.apk`（上游原名 `cmfa-2.11.35-meta-arm64-v8a-release.apk`） |
| APK 大小 | 48,780,036 字节 |
| APK SHA-256 | `af7f05d8801798a8e75de682e5f67070138becb8623b7a341c3e5cd042a3753d` |
| ZIP 大小 | 46,749,357 字节 |
| ZIP SHA-256 | `0470dcb6c46d4327cb5e7dc90c5d059b862dd8d93c682ccc54ea362cfcc36e68` |

**密码不在本仓库**，由分享者另行提供；没密码本包无法使用。

## 解压与安装

AES-256 的 zip 需要下列工具之一，双击系统自带解压会直接报错：

- Windows：7-Zip / Bandizip
- macOS：Keka（`brew install --cask keka`）
- Android：ZArchiver / MT 管理器

安装 APK 前可自查，与官方一致：

- 包名 `com.github.kr328.clash`
- versionName `2.11.35.Meta`
- 签名证书主体 `CN=Clash Meta`（v1 签名，证书在 `META-INF/CERT.RSA`）

## 来源与许可

- 上游：[MetaCubeX/ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid)（GPL-3.0）
- 上游 release [v2.11.35](https://github.com/MetaCubeX/ClashMetaForAndroid/releases/tag/v2.11.35)，本仓库对应资产为 `cmfa-2.11.35-meta-arm64-v8a-release.apk`
- 上游 API 记录的资产 digest：`sha256:af7f05d8801798a8e75de682e5f67070138becb8623b7a341c3e5cd042a3753d` —— 与本仓库 APK 完全相同
- 构建 revision `94ebfd648abae76d32ae2191cfc413482d654c66`（取自 APK 内 `META-INF/version-control-info.textproto`，该提交存在于上游仓库）
- 源代码以 GPL-3.0 在上游仓库提供，即本仓库分发二进制所需的对应源码

本仓库仅为个人备份 / 加速镜像，不是上游官方发布。仅供个人用途，使用须遵守当地法律法规。
