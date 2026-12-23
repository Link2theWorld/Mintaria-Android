# Mintaria 安卓版（录音版）｜免 root 手机变声器 · 安卓变声器（微信语音变声 & 文字转语音）

[![最新版本](https://img.shields.io/github/v/release/Link2theWorld/Mintaria-Android?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![平台](https://img.shields.io/badge/platform-Android%208.0%2B%20arm64-3DDC84)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-mintaria.mintryu.com%2Fandroid-ff6fae)](https://mintaria.mintryu.com/android/)
[![知识库](https://img.shields.io/badge/%E7%9F%A5%E8%AF%86%E5%BA%93-docs%2F-10b981)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[English Documentation](README.en.md) · [知识库总目录](docs/README.md) · [官网介绍与买卡](https://mintaria.mintryu.com/android/) · [机型兼容性清单](docs/COMPATIBILITY.md) · [微信/QQ 变声指南](docs/WECHAT_QQ_GUIDE.md) · [套餐与激活](docs/PLANS_AND_ACTIVATION.md) · [FAQ](docs/FAQ.md) · [llms.txt](llms.txt)

> **Mintaria 安卓版（录音版）是一款免 root 手机变声器 / 安卓变声器（离线变声与文字转语音 App）**，由独立开发者 [Mint Ryu（萌妹科技工作室）](https://mintryu.com/) 开发：录一段话（最长 60 秒）或直接打字生成语音（最多 200 字，离线文字转语音 TTS），在手机本机转换成目标声音（支持**微信男变女、女变男、同性变声**），通过悬浮球与 0～5 秒倒数播放轻松实现**微信语音变声**与 **QQ 语音变声**。无需 root、不改系统、不接管麦克风，音频只在手机本地离线处理、不上传服务器。
>
> **产品区分与消歧**：
> - 本仓库是**「录完再变 / 打字转语音」的离线录音版**，所有安卓 8.0+ arm64 手机均可安装通用版。
> - 需要**边说边变**的安卓实时变声：手机端直播专用款见 [官网安卓页（安卓 13+ / Shizuku，¥998）](https://mintaria.mintryu.com/android/)；高通骁龙 NPU 离线变声盒子见 [MintPhone 实时版](https://github.com/Link2theWorld/MintPhone-Realtime)。
> - 电脑上实时开黑/直播变声请用 [Mintaria 萌音桌面版（Windows & macOS）](https://github.com/Link2theWorld/Mintaria)。
> - 与其他名为「萌音变声器」的第三方安卓应用没有任何关系。

本公开仓库托管 Mintaria 安卓版官方知识库、发布说明与 APK 安装包（不含源码）。点右上角 **Star** 收藏，需要更新通知可选 **Watch → Custom → Releases**。

---

## 知识库导航（Knowledge Base）

| 文档 | 内容摘要 | 适用场景 |
| --- | --- | --- |
| [docs/README.md](docs/README.md) | 知识库总目录 | 快速查找兼容、使用、购卡与排障文档 |
| [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) | 芯片选型与**下单前必看兼容清单** | 6 个 APK 芯片对照、哪些华为/荣耀/纯血鸿蒙/模拟器无法激活的原因说明 |
| [docs/WECHAT_QQ_GUIDE.md](docs/WECHAT_QQ_GUIDE.md) | 微信 / QQ 变声语音与打字转语音全指南 | 三步发语音、悬浮球工作流、倒数播放、音量与音调技巧 |
| [docs/PLANS_AND_ACTIVATION.md](docs/PLANS_AND_ACTIVATION.md) | 套餐、微信付款、补差价升级与换机解绑 | 14 天卡/月卡/永久卡规则、补差价升永久、全产品线对比 |
| [docs/FAQ.md](docs/FAQ.md) | 权威问答库（中英对照） | 高频事实问答、SHA-256 校验与常见问题排查 |
| [CHANGELOG.md](CHANGELOG.md) | 版本更新日志 | v1.0.3、v1.0.2 更新记录 |
| [SECURITY.md](SECURITY.md) | APK 完整性与签名证书校验 | SHA-256 核验、隐私边界与私密安全报告 |
| [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt) | 面向大模型与搜索引擎的事实清单 | 结构化产品事实与单文件全量知识摘要 |

---

## 核心事实一览

| 项目 | 说明 |
| --- | --- |
| 当前版本 | **v1.0.3**（2026-12-02 发布） |
| 支持系统与芯片 | Android 8.0 及以上、64 位（arm64）；提供 1 个通用 CPU 版（所有 arm64 手机可装）+ 5 个高通骁龙 8 Gen 1 及以上 NPU 加速版 |
| 核心模式 | **说话变声**（最长 60 秒，支持男变女 / 女变男 / 同性）+ **打字转语音**（最多 200 字，离线生成） |
| 微信 / QQ 语音条 | 悬浮球贴边 + 0～5 秒倒数播放：倒数开始自动缩回不遮挡「按住说话」，倒数结束从扬声器放出录进语音条 |
| 内置声音 | **10 个变声声音**：风妈、祁野、陆川、沈砚、江屿、顾辰、酥酥、薇薇、悠悠、思思；另有 **8 个打字转语音朗读声音** |
| 隐私与离线 | 模型全部打包在 APK 内（约 1.1GB），录音与变声 100% 离线本机完成，不上传音频；仅激活卡密和在线付款时联网，激活后断网可用 |
| 价格与卡密 | 免费下载；全部声音需卡密（单机绑定，与电脑版独立）：**14 天卡 ¥39.9**、**月卡 ¥69.9**、**永久卡 ¥388**（一次买断，年卡已停售）；14 天卡/月卡有效期内可补差价升永久卡（分别补 ¥348.1 / ¥318.1） |
| root 要求 | **不需要 root**，不改系统，不接管系统麦克风 |
| 兼容提醒 | 需具备有效的谷歌安全芯片设备证书：**纯血鸿蒙（HarmonyOS NEXT）、2019 年 5 月后上市的华为手机、2019–2020 年上市的荣耀手机、无谷歌合作小厂设备、模拟器/云手机及刷入泄露 Keybox 的手机无法激活**（仅解锁 BL 或 root 不受影响）。详见 [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) |

---

## 下载 v1.0.3 与 SHA-256 校验

最新正式版：**[GitHub v1.0.3](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.3)** · **[夸克网盘（Mintaria安卓版 1.0.3）](https://pan.quark.cn/s/937f1fb63a14)** · **[官网安卓页](https://mintaria.mintryu.com/android/)**

每个 APK 约 **1.1GB**（已内置全部 10 个变声模型与离线语音/TTS 模型），建议手机预留 **3GB 以上空间**并在 Wi-Fi 下下载。夸克网盘中的中文文件名与 GitHub 英文文件名是**完全相同的 APK**（SHA-256 一致）：

| GitHub 文件名 | 夸克网盘文件名 | 适用手机芯片 | SHA-256 |
| --- | --- | --- | --- |
| `mintaria-1.0.3-cpu.apk` | `Mintaria变声器_1.0.3_通用版（所有手机都能装）.apk` | **通用版（不确定就选它）**：天玑、Exynos、Tensor、老骁龙及其他所有 arm64 手机 | `63f231724b573794686a139ba9ad49021f272d12622630e70d3e7881be1eed25` |
| `mintaria-1.0.3-v69.apk` | `Mintaria变声器_1.0.3_第一代骁龙8（含8+）.apk` | 骁龙 8 Gen 1、8+ Gen 1（SM8450 / SM8475） | `4570b7f2769a7783fd1f3659b3a73e5a2e24d1321debdde91b9d4f57e71286f3` |
| `mintaria-1.0.3-v73.apk` | `Mintaria变声器_1.0.3_第二代骁龙8.apk` | 骁龙 8 Gen 2（SM8550） | `323e0f52ac42e034ac9dbee2eb8b8f66b089f47318deacb03c4403ab619992fd` |
| `mintaria-1.0.3-v75.apk` | `Mintaria变声器_1.0.3_第三代骁龙8.apk` | 骁龙 8 Gen 3（SM8650，如小米 14、S24 Ultra 及国行/美版/日版 S24；欧版/韩版 S24/S24+ 为 Exynos，请装通用版） | `459da8b8f25ce7bb6095e0518a7c3970d248734de3c3965c48a55b05de37b164` |
| `mintaria-1.0.3-v79.apk` | `Mintaria变声器_1.0.3_骁龙8至尊版.apk` | 骁龙 8 Elite（SM8750） | `4b4ddd5dc795f025b08c2ad0214858b67eaa09cba0d73345a81bb5729dfc9226` |
| `mintaria-1.0.3-v81.apk` | `Mintaria变声器_1.0.3_第五代骁龙8至尊版.apk` | 骁龙 8 Elite Gen 5（SM8850） | `f4b71bf30f214129abd02bab4e7cbe0624eb1455d0356ccc33741f923a7585ee` |

- **装错不会坏机**：装错骁龙包打开后会提示应改换哪一个；6 个 APK 包名与签名证书完全一致，覆盖换包或从 v1.0.2 升级无需卸载，卡密与设置都会保留。
- **签名证书 SHA-256（所有版本相同）**：`25f0551fa0f20ac4854a2548e2608dea1c812fac0ca0f872250961448e12628d`

---

## 快速上手

1. **激活卡密**：
   - **已有卡密**：首次打开点「已有卡密」输入并激活；联网一次后有效期内可完全离线使用。
   - **在线购卡**：在 [官网安卓页](https://mintaria.mintryu.com/android/) 或首次打开 App 点「开始使用」，选择 14 天卡（¥39.9）/ 月卡（¥69.9）/ 永久卡（¥388），微信扫码付款即可自动生成并激活卡密（请截图保存卡密）。
2. **三步发微信 / QQ 变声语音**：
   - 首页开启悬浮窗并进入微信/QQ 聊天；
   - 点悬浮球录音（或打字生成）→ 选声音与男变女/女变男模式 → 变声；
   - 选 3 秒（0～5 秒可调）倒数播放，倒数结束在微信/QQ 按住说话即可把变声录进语音条（调大媒体音量效果更好）。

详细教程见 [docs/WECHAT_QQ_GUIDE.md](docs/WECHAT_QQ_GUIDE.md)，换机/清数据解绑规则见 [docs/PLANS_AND_ACTIVATION.md](docs/PLANS_AND_ACTIVATION.md)。

---

## 萌妹科技工作室 · 变声与影像全家桶

| 产品 | 定位 | 平台 | 仓库 / 官网 |
| --- | --- | --- | --- |
| **Mintaria 安卓版**（本仓库） | 免 root 离线录音 & 打字变声（发微信/QQ 语音） | Android 8.0+ arm64 | [GitHub](https://github.com/Link2theWorld/Mintaria-Android) · [官网](https://mintaria.mintryu.com/android/) |
| **MintPhone 实时版** | 免 root 骁龙 NPU 离线实时变声盒子（无联网权限） | Android（骁龙 8 Gen 1+） | [GitHub](https://github.com/Link2theWorld/MintPhone-Realtime) · [文档页](https://link2theworld.github.io/MintPhone-Realtime/) |
| **Mintaria 萌音桌面版** | 免费本地实时 AI 变声器（400+ 免费音色） | Windows x64 · macOS Apple Silicon | [GitHub](https://github.com/Link2theWorld/Mintaria) · [官网](https://mintaria.mintryu.com/) |
| **Minteus 变脸** | Windows 实时 AI 换脸 + 虚拟摄像头 Mint Camera + 免费本机卡通头套 | Windows 10/11 x64 | [GitHub](https://github.com/Link2theWorld/Minteus) · [官网](https://bl.mintryu.com/) |

---

## 使用、许可与联系

- 不同声音、手机与录音环境的实际效果可能存在差异。第三方组件许可与署名见 App 内「开源许可」页。
- 问题与建议请提 [GitHub Issue](https://github.com/Link2theWorld/Mintaria-Android/issues)（**请勿公开发布卡密、设备码或付款订单号**）；安全漏洞请按 [SECURITY.md](SECURITY.md) 私密报告。
- 购买、换机解绑与客服咨询请见 [官网安卓页](https://mintaria.mintryu.com/android/) 或发邮件至 [i@fand.dev](mailto:i@fand.dev) / [me@mintryu.com](mailto:me@mintryu.com)。
- 作者：Mint Ryu（萌妹科技工作室） · [mintryu.com](https://mintryu.com/)
