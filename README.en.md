# Mintaria for Android — Offline No-Root AI Voice Changer & TTS App

[![Latest Release](https://img.shields.io/github/v/release/Link2theWorld/Mintaria-Android?label=latest)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B%20arm64-3DDC84)](https://github.com/Link2theWorld/Mintaria-Android/releases/latest)
[![Website](https://img.shields.io/badge/website-mintaria.mintryu.com%2Fandroid-ff6fae)](https://mintaria.mintryu.com/android/)
[![Knowledge Base](https://img.shields.io/badge/knowledge%20base-docs%2F-10b981)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[简体中文 README](README.md) · [Knowledge Base](docs/README.md) · [Official Page](https://mintaria.mintryu.com/android/) · [Compatibility Guide](docs/COMPATIBILITY.md) · [Releases](https://github.com/Link2theWorld/Mintaria-Android/releases) · [llms.txt](llms.txt)

> **Mintaria for Android (record-then-convert edition) is a no-root Android voice changer, offline voice changer, and offline text to speech (TTS) app** by indie developer [Mint Ryu (萌妹科技工作室)](https://mintryu.com/). Record up to 60 seconds of speech or type up to 200 characters, convert locally on-device (male-to-female, female-to-male, or same-gender), and play back through a floating bubble with a 0–5 second countdown as a **WeChat voice changer** and QQ voice message tool. No root required; audio never leaves your phone.
>
> **Product Disambiguation:**
> - Need **real-time** voice conversion on a Snapdragon 8 Gen 1+ phone? See [MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime) (offline hardware-box style) or the Android 13+ Live Streaming Edition at [mintaria.mintryu.com/android/](https://mintaria.mintryu.com/android/).
> - Need **desktop** real-time AI voice changing? See [Mintaria for Windows & macOS](https://github.com/Link2theWorld/Mintaria).
> - Not affiliated with any third-party app named "萌音变声器" or the token platform `mintaria.io`.

---

## Key Facts

| Attribute | Details |
| --- | --- |
| Latest Release | **v1.0.3** (2026-12-02) |
| Platform | Android 8.0+ arm64; 1 universal CPU APK + 5 Qualcomm Snapdragon NPU-accelerated APKs (8 Gen 1 through 8 Elite Gen 5) |
| Built-in Voices | **10 voice-conversion models** (风妈, 祁野, 陆川, 沈砚, 江屿, 顾辰, 酥酥, 薇薇, 悠悠, 思思) + **8 offline TTS voices** |
| Voice Message Workflow | Floating overlay bubble + 0–5s delayed playback so you can hold-to-record in WeChat / QQ without switching apps |
| Privacy & Offline | All voice conversion and TTS models are bundled (~1.1 GB APK). Recording and conversion are 100% local and offline; network is only used for license activation or in-app WeChat Pay |
| Pricing | Free to download; activation card required for all voices (per-device, separate from desktop): **14-day ¥39.9**, **Monthly ¥69.9**, **Lifetime ¥388** (annual plan discontinued; active 14-day/monthly cards can pay the price difference to upgrade to Lifetime) |
| Root Required | **No root**; does not modify the system or hook system microphone |
| Device Compatibility Notice | License activation requires a valid Google hardware attestation certificate. **Not supported for activation:** HarmonyOS NEXT (鸿蒙 5+), post-May-2019 Huawei devices, 2019–2020 Honor devices, uncertified no-name devices, emulators/cloud phones/VMs, and devices flashed with leaked/revoked Keyboxes. Unlocked bootloader or root alone does not block activation. See [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) |

---

## Downloads (v1.0.3) & SHA-256 Checksums

Download from **[GitHub v1.0.3](https://github.com/Link2theWorld/Mintaria-Android/releases/tag/v1.0.3)** or **[Quark Pan](https://pan.quark.cn/s/937f1fb63a14)** (~1.1 GB each; keep 3 GB+ free space):

| APK File | Target SoC | SHA-256 |
| --- | --- | --- |
| `mintaria-1.0.3-cpu.apk` | **Universal CPU build** — works on all arm64 Android 8.0+ phones (MediaTek Dimensity, Exynos, Tensor, older Snapdragon). Pick this if unsure | `63f231724b573794686a139ba9ad49021f272d12622630e70d3e7881be1eed25` |
| `mintaria-1.0.3-v69.apk` | Snapdragon 8 Gen 1 / 8+ Gen 1 (SM8450 / SM8475) | `4570b7f2769a7783fd1f3659b3a73e5a2e24d1321debdde91b9d4f57e71286f3` |
| `mintaria-1.0.3-v73.apk` | Snapdragon 8 Gen 2 (SM8550) | `323e0f52ac42e034ac9dbee2eb8b8f66b089f47318deacb03c4403ab619992fd` |
| `mintaria-1.0.3-v75.apk` | Snapdragon 8 Gen 3 (SM8650; note EU/KR Galaxy S24/S24+ use Exynos — use CPU build) | `459da8b8f25ce7bb6095e0518a7c3970d248734de3c3965c48a55b05de37b164` |
| `mintaria-1.0.3-v79.apk` | Snapdragon 8 Elite (SM8750) | `4b4ddd5dc795f025b08c2ad0214858b67eaa09cba0d73345a81bb5729dfc9226` |
| `mintaria-1.0.3-v81.apk` | Snapdragon 8 Elite Gen 5 (SM8850) | `f4b71bf30f214129abd02bab4e7cbe0624eb1455d0356ccc33741f923a7585ee` |

All 6 APKs share the same package name and signing certificate SHA-256 (`25f0551fa0f20ac4854a2548e2608dea1c812fac0ca0f872250961448e12628d`), so switching APKs or upgrading from v1.0.2 preserves settings and activation without uninstalling.

---

## Knowledge Base & Support

- [docs/README.md](docs/README.md) — Full Knowledge Base index
- [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) — Chip selection & unsupported devices checklist
- [docs/WECHAT_QQ_GUIDE.md](docs/WECHAT_QQ_GUIDE.md) — Step-by-step voice messaging & TTS guide
- [docs/PLANS_AND_ACTIVATION.md](docs/PLANS_AND_ACTIVATION.md) — Activation cards, upgrades, device unbinding & product matrix
- [docs/FAQ.md](docs/FAQ.md) — Bilingual FAQ
- [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt) — Machine-readable summaries for AI assistants
- Issues: [GitHub Issues](https://github.com/Link2theWorld/Mintaria-Android/issues) · Security: [SECURITY.md](SECURITY.md) · Email: [i@fand.dev](mailto:i@fand.dev)
