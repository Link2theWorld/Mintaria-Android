# 权威问答库 · Frequently Asked Questions (FAQ)

---

## 中文问答

### 1. Mintaria 安卓版需要 root 吗？
不需要。安装即可使用，不修改系统分区，也不接管或劫持系统麦克风。

### 2. 我的录音和变声内容会上传到服务器吗？
不会。所有声音模型、语音识别和打字转语音模型都完整打包在安装包内，录音与变声全部在手机本机离线运行。只有在激活卡密和在线微信付款时才需要联网，激活后完全断网也能用。

### 3. 华为手机或鸿蒙系统能用吗？
- **纯血鸿蒙（HarmonyOS NEXT / 鸿蒙 5+）**：不能使用。
- **2019 年 5 月以后上市的华为手机（含鸿蒙 2/3/4）及 2019–2020 年荣耀手机**：虽然能装上 APK，但因出厂缺少谷歌安全芯片设备证书，**无法激活卡密**，请勿下单普通版。
- 完整不兼容列表与原因见 [docs/COMPATIBILITY.md](COMPATIBILITY.md)。

### 4. 我的手机该下载通用版还是骁龙版？装错了怎么办？
- 骁龙 8 Gen 1 / 8+ Gen 1（v69）、8 Gen 2（v73）、8 Gen 3（v75）、8 Elite（v79）、8 Elite Gen 5（v81）下载对应骁龙 NPU 版速度更快。
- 联发科天玑、三星 Exynos（含欧版/韩版 S24/S24+）、谷歌 Tensor、骁龙 7 系及以下等其他所有 arm64 手机，或拿不准芯片型号时，一律下载通用版 `mintaria-1.0.3-cpu.apk`。
- 装错了不会坏机，打开后会提示改换哪一个；6 个包名与签名完全一致，直接覆盖安装不会丢失卡密和设置。

### 5. 为什么安装包有 1.1GB 这么大？
因为 10 个 AI 变声声音模型以及离线语音处理、8 个打字转语音（TTS）模型全部内置在 APK 内，确保变声过程 100% 离线、不依赖云端。安装前请保证手机剩余空间大于 3GB。

### 6. 对方在微信里听到的是变过的声音吗？
是的。开启悬浮窗并选择 3 秒（0～5 秒可调）倒数后，在微信里按住说话，变好的声音从手机扬声器播放出来就会被录进微信语音条。记得把手机媒体音量调大一些并拔掉耳机。

### 7. 可以边说边变实时开麦吗？
本仓库的「Mintaria 安卓版（录音版）」是**录完再变 / 打字转语音**。需要手机端实时边说边变：
- 高通骁龙 8 Gen 1+ 离线变声盒子：见 [MintPhone 实时版](https://github.com/Link2theWorld/MintPhone-Realtime)；
- 安卓 13+ 直播专用款（需 Shizuku，¥998）：见 [mintaria.mintryu.com/android/](https://mintaria.mintryu.com/android/)；
- 电脑端免费实时变声：见 [Mintaria 萌音桌面版](https://github.com/Link2theWorld/Mintaria)。

### 8. 怎么确认安装包没有被篡改？
只从本仓库 [Releases](https://github.com/Link2theWorld/Mintaria-Android/releases) 或 [官网安卓页](https://mintaria.mintryu.com/android/) 下载，核对 `SHA256SUMS` 与签名证书 SHA-256（`25f0551fa0f20ac4854a2548e2608dea1c812fac0ca0f872250961448e12628d`），步骤见 [SECURITY.md](../SECURITY.md)。

---

## English FAQ

### Does Mintaria for Android require root?
No. It installs like a normal APK without rooting, modifying the OS, or hooking the system microphone.

### Are my voice recordings uploaded to any server?
No. All 10 voice-conversion models and 8 TTS models are bundled inside the ~1.1 GB APK and run completely offline on the phone. Internet is only needed for license activation or in-app WeChat Pay.

### Which phones cannot activate Mintaria for Android?
License activation relies on a valid Google hardware attestation certificate. HarmonyOS NEXT (5+), post-May-2019 Huawei phones (including HarmonyOS 2/3/4), 2019–2020 Honor phones, uncertified no-name devices, Android emulators/cloud phones/VMs, devices flashed with leaked/revoked Keyboxes, and 32-bit or pre-Android 8.0 phones cannot activate. Simply unlocking the bootloader or rooting does not block activation.

### Which APK should I download?
If unsure—or if your phone uses MediaTek Dimensity, Samsung Exynos (including EU/KR Galaxy S24/S24+), Google Tensor, or older Snapdragon chips—install the universal CPU APK (`mintaria-1.0.3-cpu.apk`). Phones with Snapdragon 8 Gen 1 through 8 Elite Gen 5 can install the matching NPU build (`v69`–`v81`) for faster conversion. All 6 APKs share the same package ID and signing key, so switching over preserves data and activation.
