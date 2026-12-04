# Mintaria 安卓版（录音版）· 手机 AI 变声器，录音、打字变声发微信 QQ 语音（免 root）

[![最新版本](https://img.shields.io/github/v/release/Link2theWorld/Mintaria-Android?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![平台](https://img.shields.io/badge/platform-Android%208.0%2B%20arm64-3DDC84)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-mintaria.mintryu.com-ff6fae)](https://mintaria.mintryu.com/android/)

**Mintaria 安卓版是一款手机本地 AI 变声 App**（录音版）：录一段话，或者直接打字，在手机里变成另一个声音再播放，方便发微信、QQ 语音条。不用 root，不改系统，声音只在手机里处理，不上传服务器。开发者是独立开发者 [Mint Ryu](https://mintryu.com/)。

> 这是「录完再变」，不是边说边变。需要边说边变的实时变声，请看 [MintPhone 实时版](https://github.com/Link2theWorld/MintPhone-Realtime)。
> 和 Windows 电脑版 [Mintaria 萌音](https://github.com/Link2theWorld/Mintaria) 是同一个作者，和其他叫「萌音变声器」的安卓 App 没有关系。

[官网介绍](https://mintaria.mintryu.com/android/) · [下载最新版](https://github.com/Link2theWorld/Mintaria-Android/releases/latest) · [全部版本](https://github.com/Link2theWorld/Mintaria-Android/releases) · [电脑版 Mintaria](https://github.com/Link2theWorld/Mintaria)

所有版本都发在本仓库的 **Releases** 里。点右上角 **Star** 收藏，需要更新通知可选 **Watch → Custom → Releases**。

## 关键信息

| 项目 | 说明 |
| --- | --- |
| 当前版本 | 1.0.3 |
| 平台 | 安卓 8.0 以上，arm64 手机；骁龙 8 Gen 1 及以上有 NPU 加速版，其他手机装通用版 |
| 怎么用 | 录音变声：录一段话 → 选声音 → 变声 → 播放、保存或分享；打字转语音：打字直接生成该声音的语音 |
| 发语音条 | 悬浮窗 + 0～5 秒延迟播放：在微信、QQ 里按住说话，变好的声音从扬声器放出来录进语音条 |
| 声音 | 内置 10 个变声声音（男声、女声），另有 8 个打字转语音声音 |
| 隐私 | 录音和变声都在手机本机完成，只有激活卡密和在线付款时联网 |
| 价格 | 免费下载；全部声音需要卡密：14 天卡 ¥39.9、月卡 ¥69.9、永久卡 ¥388，在 App 内微信付款 |
| root | 不需要 root，不接管麦克风 |

## 下载

最新版：**[1.0.3](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.3)**

每个包约 1.1GB，手机要留 3GB 以上空间。按芯片选一个下载：

| 安装包 | 适用手机 |
| --- | --- |
| `mintaria-1.0.3-cpu.apk` | **通用版，所有手机都能装**（联发科天玑、三星 Exynos、谷歌 Tensor、老骁龙都行）。骁龙手机也能用，只是比骁龙版慢。不确定装哪个就装这个 |
| `mintaria-1.0.3-v69.apk` | 骁龙 8 Gen 1、8+ Gen 1（SM8450、SM8475） |
| `mintaria-1.0.3-v73.apk` | 骁龙 8 Gen 2（SM8550） |
| `mintaria-1.0.3-v75.apk` | 骁龙 8 Gen 3（SM8650，比如小米 14、三星 S24 Ultra 和国行/美版/日版的 S24；欧洲、韩国等地区的 S24、S24+ 是 Exynos 芯片，要装通用版） |
| `mintaria-1.0.3-v79.apk` | 骁龙 8 Elite（SM8750） |
| `mintaria-1.0.3-v81.apk` | 骁龙 8 Elite Gen 5（SM8850） |

选错了也不会坏：装错的骁龙包会提示改装哪个。六个包的包名和签名相同，换包不用卸载，设置和激活状态都保留。

## 第一次打开

1. **有卡密**：点「已有卡密」，输入后点「激活」。联网激活一次，使用期内不用再联网，所有声音都能用。
2. **没有卡密**：点「开始使用」，把付款码保存到相册，微信「扫一扫」→ 右上角相册 → 选这张图付款。付完回到 App，几秒内自动填好卡密并激活。请把显示的卡密截图留着。

换手机、卸载重装、清除 App 数据之后，卡密要先找作者解绑才能再激活。

## 常见问题

**手机怎么变声发微信语音？**
在 App 首页打开悬浮窗，进微信聊天，点悬浮球录一段话、选好声音变声，再选几秒的倒数。倒数结束时在微信里按住说话，变好的声音从手机扬声器放出来，就录进语音条了。媒体音量调大一点效果更好。

**要 root 吗？**
不要。装上就能用，不改系统，也不接管麦克风。

**我的声音会被上传吗？**
不会。录音和变声都在手机里完成，只有激活卡密和在线付款时联网，激活以后没网也能用。

**我的手机能用吗？**
arm64、安卓 8.0 以上的手机都能装通用版。骁龙 8 Gen 1 及以上的手机装对应的骁龙版会更快。

**安装包为什么这么大？**
声音模型和语音识别、打字转语音的模型都打包在 App 里，变声完全离线，所以每个包约 1.1GB。

**和电脑版 Mintaria 是什么关系？**
同一个作者。[电脑版 Mintaria 萌音](https://github.com/Link2theWorld/Mintaria) 是 Windows 上的实时变声器；安卓版是手机上录完再变。

**怎么确认下载的安装包没有被篡改？**
只从本页的 Releases 或 [官网](https://mintaria.mintryu.com/android/) 下载。每个版本的 Release 里都有 `SHA256SUMS`，可以和下载的文件对一下。签名证书 SHA-256（所有版本相同）：

```
25f0551fa0f20ac4854a2548e2608dea1c812fac0ca0f872250961448e12628d
```

## 版本列表

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| [v1.0.3](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.3) | 2026-12-02 | 第一次打开就能选 14 天卡、月卡、永久卡；年卡停售；14 天卡和月卡随时补差价升永久卡 |
| [v1.0.2](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.2) | 2026-11-14 | 改成预付卡（14 天卡、月卡等），到期前可补差价升级 |

## 使用与许可

不同声音、手机和录音环境的实际效果可能不同。第三方组件的许可与署名见 App 内「开源许可」页。

作者：MINT RYU · [mintryu.com](https://mintryu.com/)

---

## English

**Mintaria for Android is an offline AI voice changer app for Android phones** (record-then-convert edition). Record a clip, or type text, and the app converts it into another voice on the phone itself, ready to play, save or share, for example as a WeChat or QQ voice message. No root required; audio is processed locally and never uploaded.

- **Latest release:** [1.0.3](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.3), Android 8.0+ arm64; NPU-accelerated builds for Snapdragon 8 Gen 1 and newer, plus a universal CPU build for all other phones
- **Features:** voice conversion with 10 built-in voices, text-to-speech with 8 voices, floating overlay with delayed playback for sending voice messages
- **Price:** free download; all voices need an activation code (14-day or monthly plans and more), purchased in the app
- **Real-time version:** [MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime); **Windows version:** [Mintaria](https://github.com/Link2theWorld/Mintaria)
- **Website:** <https://mintaria.mintryu.com/android/>

This repository hosts the product page, release notes and APKs; the application source code is not public.

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/Mintaria-Android/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/Mintaria-Android/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
