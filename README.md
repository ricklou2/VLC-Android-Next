# VLC-Android-Next (VLCnext)

A customized, enhanced build of **VLC for Android 3.7.1**.
Languages: **[English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文)**

---

# English

**VLCnext** is a customized, enhanced build of the official [VLC for Android 3.7.1](https://code.videolan.org/videolan/vlc-android) (tag `3.7.1` / commit `baeb1ed`).

- App name: **VLCnext** · Package: `com.ricklou.vlc` · Version: **1.0.0**
- A brand-new package name, so it can be installed side by side with the official VLC without overwriting it.
- Licensed under **GPLv2**.

## Highlights / Modifications

### 1. Audio channel switching (signature feature)

A new **Channel** entry is added inside the audio-track area of the player's **Audio Track** dialog, offering **Stereo / Left / Right** (interaction inspired by OPlayer).

- Implemented through a self-built JNI bridge `libaudio_channel.so`: it uses `dlopen("libvlc.so")` + `dlsym` to call `libvlc_audio_set_channel` / `libvlc_audio_get_channel`, so **libvlc itself does not need to be recompiled**.
- The bridge ships for three ABIs (`arm64-v8a`, `armeabi-v7a`, `x86_64`) under `application/app/src/main/jniLibs/`.
- Rebuilt with 16 KB page alignment (`-Wl,-z,max-page-size=16384`) for Android 15/16, while staying backward compatible with 4 KB-page devices.

**Example — playing a VCD / karaoke disc:** VCDs and older karaoke videos often put different content on the two channels — for example Mandarin on the left and Cantonese on the right, or the lead vocal on one side and the instrumental accompaniment on the other. Switching to **Left** or **Right** lets you choose the language; for karaoke, selecting a single channel removes the lead vocal and leaves only the accompaniment. This is a typical use case for channel selection and does not change container-format support.

### 2. Player interface

- System **time and battery percentage** shown under the player title bar, refreshed every second.
- Equalizer band dB labels are clickable for precise numeric input from **-20 to +20 dB**.
- Complete video statistics: audio/video decode blocks, buffers, dropped frames, plus input size, bitrate, demuxer size, content bitrate and packet loss.
- A **File Info** entry in the playback menu jumps straight to the current file's information page.

### 3. Lyrics

- Embedded lyrics (MP3 **ID3v2 USLT** / FLAC Vorbis **LYRICS**) take priority, with a same-name `.lrc` fallback; otherwise "No lyrics for this track" is shown.
- A self-built pure-Java lyrics parser covering ISO-8859-1 / UTF-8 / UTF-16 (with BOM and unsynchronisation), with a **GB18030 fallback that fixes garbled Chinese text**.

### 4. Audio

- Resampling/equalizer quality in **5 levels** (soxr 0–4).
- Downmix to mono via `--audio-filter=mono`.
- Audio-focus policy: pause on transient or permanent focus loss; playback does not auto-resume. A separate option controls whether a transient loss pauses or only ducks the volume.

### 5. Files and menus

- **Share** and **Open with another app** work for every file, not just media.
- The three-dot dialog, track page and playlist show the full original file name; album tracks and playlist rows show two lines (file name + duration).

### 6. Defaults, languages and system adaptation

- **10 default-setting changes** versus the official build (e.g. clone-first and fast-play enabled, three-finger screenshot, audio enhancement and sensor lock disabled, no audio auto-resume, cover blur / casting / SMBv1 / verbose mode disabled).
- Removed the auto-update check and the daily-build entry; TV auto-detection removed and the TV-interface switch disabled.
- Languages trimmed to **English / Simplified Chinese / Traditional Chinese** (74 other language directories removed).
- Android 16 (16 KB-page) adaptation for the channel-switching bridge.

## Building

| Item | Version |
|---|---|
| JDK | 17 |
| Gradle | 9.4.0 |
| Android build-tools | 36.0.0 |
| Android Gradle Plugin | 9.1.1 |
| Minimum Android | 9 (API 28) |

> This public repository contains a subset of the project's modules and resources. It does **not** include the Gradle Wrapper, the root `settings.gradle`, or some internal modules (`vlc-android`, `television`), so it cannot be compiled standalone out of the box; build it inside the full project. No signing key is included — provide your own keystore.

The build command used by the full project:

```bash
gradle :application:app:assembleSignedRelease \
  -PkeyStoreFile=/path/to/your.keystore \
  -Pstorealias=your_alias \
  -Pstorepwd=your_password \
  -x lintVitalSignedRelease
```

Output: `application/app/build/outputs/apk/signedRelease/VLC-Android-1.0.0-all.apk`

## License and upstream

- **GPLv2 or later**, see [LICENSE](LICENSE). Upstream: <https://code.videolan.org/videolan/vlc-android>.
- The original upstream README is kept in [README-VLC-UPSTREAM.md](README-VLC-UPSTREAM.md); the full Chinese modification notes are in [README-MOD.md](README-MOD.md).
- VLC and its logos are trademarks of the VideoLAN non-profit organization. This is an **unofficial modification** and is not affiliated with VideoLAN.

---

# 简体中文

**VLCnext** 是基于官方 [VLC for Android 3.7.1](https://code.videolan.org/videolan/vlc-android)（tag `3.7.1` / commit `baeb1ed`）的定制增强版。

- 应用名：**VLCnext** · 包名：`com.ricklou.vlc` · 版本：**1.0.0**
- 采用全新包名，可与官方 VLC 共存安装，互不覆盖。
- 许可证：**GPLv2**。

## 亮点 / 修改点

### 1. 声道切换（核心功能）

在播放器「音轨」弹窗的音频轨区域新增「声道」入口，提供 **立体声 / 左声道 / 右声道** 三选（交互参考 OPlayer）。

- 通过自编 JNI 桥 `libaudio_channel.so` 实现：`dlopen("libvlc.so")` + `dlsym` 调用 `libvlc_audio_set_channel` / `libvlc_audio_get_channel`，**无需重编 libvlc**。
- 桥接库覆盖三架构（`arm64-v8a`、`armeabi-v7a`、`x86_64`），位于 `application/app/src/main/jniLibs/`。
- 已用 `-Wl,-z,max-page-size=16384` 重编为 16 KB 页对齐，适配 Android 15/16，同时向后兼容 4 KB 页设备。

**举例——播放 VCD / 卡拉OK 光盘：** VCD 与老卡拉OK 片源常把不同内容放在左右声道，例如左声道国语、右声道粤语，或一侧人声、一侧伴奏。切到「左声道」或「右声道」即可选择语言；卡拉OK 时切到单声道可消去人声，只保留伴奏。这是声道选择的典型使用场景，不改变容器格式的支持范围。

### 2. 播放界面

- 播放器标题栏下方实时显示系统时间与电量百分比，每秒刷新。
- 均衡器各频段 dB 标签可点击，支持 **-20 ~ +20 dB** 数字精确输入。
- 视频信息页完整统计：音频/视频解码块、缓冲、丢帧，以及输入大小、码率、解封装大小、内容码率、丢包。
- 播放菜单新增「文件信息」入口，可直接跳转当前文件的信息页。

### 3. 歌词

- 优先使用内嵌歌词（MP3 **ID3v2 USLT** / FLAC Vorbis **LYRICS**），回退同目录同名 `.lrc`；无歌词时显示「此曲无词」。
- 自研纯 Java 歌词解析器，覆盖 ISO-8859-1 / UTF-8 / UTF-16（含 BOM、unsynchronisation），并以 **GB18030 回退解决中文乱码**。

### 4. 音频

- 重采样/均衡器质量 **5 档**可选（soxr 0–4）。
- 「混音到单声道」通过 `--audio-filter=mono` 下混输出。
- 音频焦点策略：短暂/永久失焦一律暂停，恢复后不自动续播；另有开关控制短暂失焦是暂停还是仅降音量。

### 5. 文件与菜单

- 所有文件均可使用「分享」与「其他应用打开」，不再局限于媒体文件。
- 三点弹窗、轨道页、播放列表显示原始文件全名；专辑曲目与轨道列表双行显示（文件名 + 时长）。

### 6. 默认设置、语言与系统适配

- 相对官方版本调整 **10 项默认设置**（如克隆优先、快放开启、三指截图，关闭音频增强与传感器锁定、音频不自动续播、关闭封面模糊/投屏/SMBv1/详尽模式）。
- 移除自动更新检查与「安装每日构建版」入口；移除 TV 自动检测，TV 界面开关置灰。
- 语言精简为 **英文 / 简体中文 / 繁体中文**（移除其余 74 个语言目录）。
- 声道切换桥接库完成 Android 16（16 KB 页）适配。

## 构建

| 项目 | 版本 |
|---|---|
| JDK | 17 |
| Gradle | 9.4.0 |
| Android build-tools | 36.0.0 |
| Android Gradle Plugin | 9.1.1 |
| 最低 Android | 9 (API 28) |

> 本公开仓库为工程模块与资源的子集，**未包含** Gradle Wrapper、根 `settings.gradle` 以及部分内部模块（`vlc-android`、`television`），无法开箱即用地独立编译，需在完整工程中构建。仓库不含任何签名密钥，请自备 keystore。

完整工程使用的构建命令：

```bash
gradle :application:app:assembleSignedRelease \
  -PkeyStoreFile=/path/to/your.keystore \
  -Pstorealias=your_alias \
  -Pstorepwd=your_password \
  -x lintVitalSignedRelease
```

产物：`application/app/build/outputs/apk/signedRelease/VLC-Android-1.0.0-all.apk`

## 许可与上游

- **GPLv2 或更高版本**，见 [LICENSE](LICENSE)。上游：<https://code.videolan.org/videolan/vlc-android>。
- 上游原始 README 保留于 [README-VLC-UPSTREAM.md](README-VLC-UPSTREAM.md)；完整中文修改清单见 [README-MOD.md](README-MOD.md)。
- VLC 及相关标识为 VideoLAN 非营利组织的商标。本项目为**非官方修改版**，与 VideoLAN 无隶属关系。

---

# 繁體中文

**VLCnext** 是基於官方 [VLC for Android 3.7.1](https://code.videolan.org/videolan/vlc-android)（tag `3.7.1` / commit `baeb1ed`）的客製增強版。

- 應用程式名稱：**VLCnext** · 套件名稱：`com.ricklou.vlc` · 版本：**1.0.0**
- 採用全新套件名稱，可與官方 VLC 並存安裝，互不覆蓋。
- 授權條款：**GPLv2**。

## 亮點 / 修改重點

### 1. 聲道切換（核心功能）

在播放器「音軌」彈窗的音訊軌區域新增「聲道」入口，提供 **立體聲 / 左聲道 / 右聲道** 三選（互動參考 OPlayer）。

- 透過自製 JNI 橋接程式 `libaudio_channel.so` 實作：以 `dlopen("libvlc.so")` + `dlsym` 呼叫 `libvlc_audio_set_channel` / `libvlc_audio_get_channel`，**無需重新編譯 libvlc**。
- 橋接程式涵蓋三種 ABI（`arm64-v8a`、`armeabi-v7a`、`x86_64`），位於 `application/app/src/main/jniLibs/`。
- 已使用 `-Wl,-z,max-page-size=16384` 重新編譯為 16 KB 分頁對齊，支援 Android 15/16，同時回溯相容 4 KB 分頁裝置。

**範例——播放 VCD / 卡拉OK 光碟：** VCD 與舊式卡拉OK 影片常把不同內容放在左右聲道，例如左聲道國語、右聲道粵語，或一側人聲、一側伴奏。切換至「左聲道」或「右聲道」即可選擇語言；卡拉OK 時切換至單一聲道可消去人聲，僅保留伴奏。這是聲道選擇的典型使用情境，並不會改變容器格式的支援範圍。

### 2. 播放介面

- 播放器標題列下方即時顯示系統時間與電量百分比，每秒重新整理。
- 等化器各頻段 dB 標籤可點擊，支援 **-20 ~ +20 dB** 數值精確輸入。
- 影片資訊頁完整統計：音訊/視訊解碼區塊、緩衝、掉格，以及輸入大小、位元率、解多工器大小、內容位元率、封包遺失。
- 播放選單新增「檔案資訊」入口，可直接跳轉至目前檔案的資訊頁。

### 3. 歌詞

- 優先使用內嵌歌詞（MP3 **ID3v2 USLT** / FLAC Vorbis **LYRICS**），再退回同名 `.lrc`；無歌詞時顯示「此曲無詞」。
- 自製純 Java 歌詞剖析器，涵蓋 ISO-8859-1 / UTF-8 / UTF-16（含 BOM、unsynchronisation），並以 **GB18030 退回機制解決中文亂碼**。

### 4. 音訊

- 重新取樣/等化器品質提供 **5 段**可選（soxr 0–4）。
- 「混音至單聲道」透過 `--audio-filter=mono` 向下混音輸出。
- 音訊焦點策略：短暫或永久失去焦點一律暫停，恢復後不自動續播；另有開關控制短暫失去焦點時要暫停或僅降低音量。

### 5. 檔案與選單

- 所有檔案皆可使用「分享」與「以其他應用程式開啟」，不再限於媒體檔案。
- 三點彈窗、軌道頁、播放清單顯示原始檔案全名；專輯曲目與軌道清單以雙列顯示（檔案名稱 + 長度）。

### 6. 預設值、語言與系統支援

- 相較官方版本調整 **10 項預設設定**（例如克隆優先、快速播放開啟、三指截圖，關閉音訊增強與感應器鎖定、音訊不自動續播、關閉封面模糊/投屏/SMBv1/詳盡模式）。
- 移除自動更新檢查與「安裝每日建置版」入口；移除 TV 自動偵測，TV 介面開關停用。
- 語言精簡為 **英文 / 簡體中文 / 繁體中文**（移除其餘 74 個語言目錄）。
- 聲道切換橋接程式已完成 Android 16（16 KB 分頁）支援。

## 建置

| 項目 | 版本 |
|---|---|
| JDK | 17 |
| Gradle | 9.4.0 |
| Android build-tools | 36.0.0 |
| Android Gradle Plugin | 9.1.1 |
| 最低 Android | 9 (API 28) |

> 本公開 repository 為專案模組與資源的子集，**未包含** Gradle Wrapper、根 `settings.gradle` 以及部分內部模組（`vlc-android`、`television`），無法開箱即用獨立編譯，需於完整專案中建置。repository 不含任何簽章金鑰，請自備 keystore。

完整專案使用的建置指令：

```bash
gradle :application:app:assembleSignedRelease \
  -PkeyStoreFile=/path/to/your.keystore \
  -Pstorealias=your_alias \
  -Pstorepwd=your_password \
  -x lintVitalSignedRelease
```

產物：`application/app/build/outputs/apk/signedRelease/VLC-Android-1.0.0-all.apk`

## 授權與上游

- **GPLv2 或更新版本**，見 [LICENSE](LICENSE)。上游：<https://code.videolan.org/videolan/vlc-android>。
- 上游原始 README 保留於 [README-VLC-UPSTREAM.md](README-VLC-UPSTREAM.md)；完整中文修改清單見 [README-MOD.md](README-MOD.md)。
- VLC 及相關標識為 VideoLAN 非營利組織的商標。本專案為**非官方修改版**，與 VideoLAN 無隸屬關係。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
