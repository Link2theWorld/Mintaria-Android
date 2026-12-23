# 安全政策与 APK 校验 · Security Policy

## 1. 官方下载渠道与完整性核验

请仅从 [GitHub Releases](https://github.com/Link2theWorld/Mintaria-Android/releases) 或 [Mintaria 安卓版官网](https://mintaria.mintryu.com/android/)（及官网公布的官方夸克网盘）下载安装包。

### 核对 APK SHA-256

下载后请与 Release 中的 `SHA256SUMS` 文件或 [README.md](README.md#下载-v103-与-sha-256-校验) 中的哈希逐字核对：

```bash
# macOS / Linux / Termux
shasum -a 256 mintaria-1.0.3-cpu.apk
# Windows PowerShell
Get-FileHash .\mintaria-1.0.3-cpu.apk -Algorithm SHA256
```

### 核对签名证书指纹

所有官方版本的 APK 签名证书 SHA-256 均为：

```text
25f0551fa0f20ac4854a2548e2608dea1c812fac0ca0f872250961448e12628d
```

可使用 `apksigner verify --print-certs <apk>` 验证签名证书指纹完全一致。

## 2. 隐私与本地安全边界

- 录音、AI 变声和打字转语音全部在手机本机完成，语音数据不上传服务器。
- 联网仅发生在卡密激活、微信在线购卡/续期或补差价升级阶段；激活后无网环境可正常使用。
- 不申请 root 权限，不修改系统分区，不劫持系统麦克风。
- 完整隐私政策见 <https://mintaria.mintryu.com/privacy/>。

## 3. 私密报告安全漏洞

**请勿在公开 Issue 中发布安全漏洞、卡密、设备码或微信付款订单号。**

请通过 [GitHub Security Advisories](https://github.com/Link2theWorld/Mintaria-Android/security/advisories/new) 或邮件 `i@fand.dev` 私密报告。
