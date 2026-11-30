# VLCnext（VLC for Android Next）1.0.0 修改版

基于 **VLC for Android 3.7.1 正式版**（git tag `3.7.1`，commit `baeb1ed`，2026-07-14 发布）源码的定制修改版，自 **v1.0.0** 起更名为 **VLCnext**、包名改为 **com.ricklou.vlc**。
适配 **arm64-v8a / armeabi-v7a（armhf）/ x86_64** 三种架构，支持 **Android 9 – 16**（minSdk 17 / targetSdk 36）。
除本清单列出的修改外，其余代码保持原样。

---

## 〇、最终版总览（正式发布版 v1.0.0，2026-11-30）

- **版本**：v1.0.0（正式发布版，此后不再添加新功能，仅修 bug）
- **应用名**：VLCnext；**包名**：`com.ricklou.vlc`（全新包名，可与官方版 / 旧定制版共存安装）
- **APK**：`VLCnext-1.0.0-all.apk`，三架构合一单包（arm64-v8a / armeabi-v7a / x86_64）
  - MD5：`19ce6d53cdf7464b6ee41ee3e5b8d086`；大小约 90.2 MB
  - 签名证书 SHA-256：`dd0795fc68ef95f73c3c53f45b26c940562f6c9a59b99fc5aed96dbee8de7e09`
  - 包名 `com.ricklou.vlc`，与官方版（org.videolan.vlc）互不冲突，可同时安装
- **交付物清单**（本 zip）：
  | 文件 | 说明 |
  |---|---|
  | `VLCnext-1.0.0-all.apk` | 最终版 APK（三架构合一，包名 com.ricklou.vlc） |
  | `VLCnext-1.0.0-Source.zip` | 完整修改后源码（可独立构建，含 v1.0.0 全部改动） |
  | `Native-Source/` | 自定义 native 层：`vlcchan2.c` 源码 + 三架构 `libaudio_channel.so` + 早期版本 + 编译说明 |
  | `README-MOD.md` / `README-MOD.html` | 本文档（Markdown / HTML 双版本） |
  | `修改版亮点图.jpg` | 亮点速览图（新增功能 + 修改的默认设置） |
  | `vlc_icon.jpg` | 应用图标图 |
  | `vlcmod.keystore` + `vlcmod-keystore.zip` + `KEYSTORE-INFO.txt` | 签名密钥文件与备份（alias/pwd：`vlcmod`/`vlcmod123`） |
  | `MD5.txt` | 各文件 MD5 校验清单 |
- **修改内容速览**：
  - 新增功能：全新品牌 VLCnext（com.ricklou.vlc / 1.0.0 / VLC for Android Next / 作者 RickLou）、声道切换、标题栏时间/电量、均衡器精确输入、分享/其他应用打开、完整播放统计、内嵌歌词 + .lrc（乱码修复）、文件全名显示、不保存视频播放进度、音频体验强化（重采样最高质量/焦点暂停）、多语言精简（简/繁/英）。
  - 修改的默认设置：10 项（归类为 6 组，见下文「一、修改清单总览」与「亮点图」）。
  - 已移除且不再提及的功能不列于此（详情见正文相关章节）。
- **构建方法**：见下文「三、构建方法」。

---

## 修复记录（v3.7.1.1）

- **菜单全覆盖**：任何文件（含 .swf/.mid 等非标准媒体）的长按菜单与播放菜单均增加"分享"与"其他应用打开"（BaseBrowserFragment / HeaderMediaListActivity 中 CTX_SHARE + CTX_OPEN_WITH 从媒体专用改为所有文件通用）。
- **多语言**：新增功能文案补全中文翻译（values-zh-rCN）：其他应用打开 / 没有找到可打开此文件的应用 / 立体声 / 左声道 / 右声道 / 已解码 / 已播放 / 丢失 / 块 / 缓冲区 / 帧 / 输入·读取 / 媒体数据大小 / 输入码率 / 解封装数据大小 / 内容码率 / 丢弃（损坏）/ 丢弃（不连续）。
- **音频沉浸修复**：AudioPlayerContainerActivity.hideStatusIfNeeded 不再隐藏状态栏，音频播放器任何状态都保持状态栏可见（不影响视频播放器沉浸）。
- **音频播放器状态栏避让**：AudioPlayer 展开时内容根（content_layout）顶部 padding = 状态栏高度（直接读 `status_bar_height` 资源，不依赖 insets 分发），标题/封面完整显示在状态栏下方；收起时自动清零，mini bar 顶部无空白条。
- **折叠条导航栏抬升**：AudioPlayer 收起（STATE_COLLAPSED）时整个播放器容器 `audio_player_container` 底部抬升一个导航栏高度（`navigation_bar_height` 资源兜底），进度条/控制按钮完整显示在导航栏上方。
- **展开态全屏回归**：AudioPlayer 展开（STATE_EXPANDED）时容器底部 margin 归零，播放器恢复全屏覆盖主界面 VLC 标题栏（不再露出 toolbar）。

## 一、修改清单总览

### 视频播放器
| 功能 | 说明 |
|---|---|
| 声道切换 | 在"音轨"弹窗的音频轨区域新增"声道"入口，支持 立体声 / 左声道 / 右声道 切换（交互参考 OPlayer）。通过 JNI 桥接 libvlc 的 `libvlc_audio_set_channel` / `libvlc_audio_get_channel`，无需重编译 libvlc |
| 标题下方显示时间与电量 | 播放器标题栏下方新增一行小字，每秒刷新显示系统时间与电池百分比（参考 OPlayer） |

### 音频播放器
| 功能 | 说明 |
|---|---|
| 关闭全部淡入淡出 | VLC 本身不存在音量淡入淡出机制（自动/手动切曲、交叉、播放暂停均无），无需修改，行为即为瞬时切换 |
| 重采样设为最高质量 | libvlc 参数新增 `--soxr-resampler-quality=4`（very high），配合默认 soxr 重采样器 |
| 音频焦点：短暂和永久变化都暂停 | 来电等 `AUDIOFOCUS_LOSS_TRANSIENT` 与 `AUDIOFOCUS_LOSS` 一律暂停；焦点恢复（GAIN）只恢复被降低的音量，**不自动恢复播放**（须手动按播放） |
| 取消音频播放器沉浸 | VLC 的沉浸（隐藏状态栏/导航栏）只存在于视频播放器，音频播放页本来就没有沉浸，无需修改，不影响视频 |
| 音频播放器顶部白条修复 | 展开态顶部避让由 content_layout padding 改为 progressBar marginTop：模糊封面铺满全屏直达状态栏下方，不再露出 content_layout 白色背景条 |

> 注：上一曲逻辑（播放 >5 秒跳回开头、5 秒内连按两次切曲）为 VLC 3.7.1 原版行为，已符合需求，保持原样。

### 均衡器
| 功能 | 说明 |
|---|---|
| 频段支持键盘输入数值 | 均衡器对话框每个频段的 dB 值标签可点击，弹出数字键盘输入精确增益（-20 ~ +20 dB），替代仅滑动调节 |

### 通用菜单
| 功能 | 说明 |
|---|---|
| 文件菜单增加"分享"与"其他应用打开" | 文件长按菜单（音频/视频/文件浏览器）统一增加 `CTX_SHARE` 与 `CTX_OPEN_WITH` 两项 |
| 播放菜单增加"分享文件"与"其他应用打开" | 音频播放菜单、视频播放菜单统一增加"分享文件"与"其他应用打开"入口 |

### 视频信息页
| 功能 | 说明 |
|---|---|
| 折线图下方完整统计信息（同 PC） | 播放信息面板在码率折线图下方新增三组完整统计，0.3 秒刷新：音频（解码块/播放缓冲/丢失）、视频（解码块/显示帧/丢失）、输入（媒体大小/输入码率/解封装大小/内容码率/丢包损坏/丢包不连续） |

### 默认设置调整（相对原版，10 项）

| 设置项 | 原版默认 | 修改后默认 |
|---|---|---|
| 视频-克隆优先 | 不勾选 | 勾选 |
| 视频播放-控制-启用「快放」 | 不勾选 | 勾选 |
| 视频播放-控制-抓取截图 | 关闭 | 三指轻按 |
| 视频播放-控制-音频增强 | 勾选 | 不勾选 |
| 视频播放-控制-锁定时接受传感器控制 | 勾选 | 不勾选 |
| 音频-继续播放音频 | 总是 | 不要（从不） |
| 音频播放-控制-背景封面模糊 | 勾选 | 不勾选 |
| 投屏-无线投屏 | 勾选 | 不勾选 |
| 高级-优先使用 SMB v1 协议 | 勾选 | 不勾选 |
| 高级-开发者偏好-详尽模式 | 勾选 | 不勾选 |

> "克隆优先"另在首次启动预写入 `enable_clone_mode=true`，不再每次播放弹"是否自动激活克隆"确认。

**与原版一致、并非定制改动（净变化 0）**：视频-使用自定义画中画弹窗、视频-匹配显示器帧率 —— 两项**原版默认即为不勾选**，中间版本曾改为勾选，后按要求回退，最终界面显示"不勾选"但不属于本版改动。

**新增设置项自带默认值（供参考）**：重采样和均衡器质量 = 很高（soxr 4，沿用原版硬编码行为）、混音到单声道 = 不勾选、短暂焦点变化暂停播放 = 勾选、不保存视频播放进度 = 不勾选。

> 自动更新功能已整体移除（无设置项、永不联网检查），详见"三.十五 B"。

> 屏幕方向：不改（保持 3.7.1 原版默认）。

---

## 二、具体更改了哪些代码

### 1. 视频播放器

**声道切换**
- `application/app/src/main/jniLibs/{arm64-v8a,armeabi-v7a,x86_64}/libaudio_channel.so`（新增）：JNI 桥 .so，`dlopen("libvlc.so")` + `dlsym` 调用 `libvlc_audio_set_channel` / `libvlc_audio_get_channel`
- `application/vlc-android/src/org/videolan/vlc/util/AudioChannelBridge.kt`（新增）：JNI 声明 + `AudioChannel` 常量（STEREO=1 / LEFT=3 / RIGHT=4）
- `application/vlc-android/src/org/videolan/vlc/PlaybackService.kt`：新增 `setAudioChannel(channel)` / `getAudioChannel()` 两个方法
- `application/vlc-android/src/org/videolan/vlc/gui/dialogs/VideoTracksDialog.kt`：音频轨区域新增"声道"选项项，`VideoTrackOption` 枚举加 `AUDIO_CHANNEL`
- `application/vlc-android/src/org/videolan/vlc/gui/video/VideoPlayerOverlayDelegate.kt`：新增 `showAudioChannelSelector()`（立体声/左/右单选框），`showTracks()` 处理 `AUDIO_CHANNEL` 分支
- 资源：`drawable/ic_audio_channel.xml`（新增）、`strings.xml` 加 `channels/audio_channel_stereo/audio_channel_left/audio_channel_right`

**标题下方时间与电量**
- `application/vlc-android/res/layout/player_hud_right.xml`：标题 `player_overlay_title` 下方新增 `player_overlay_time_battery` TextView
- `application/vlc-android/src/org/videolan/vlc/gui/video/VideoPlayerOverlayDelegate.kt`：新增 `clockHandler/clockRunnable/getBatteryLevel()/startClockAndBatteryUpdater()`，`setTitle()` 时启动，每秒刷新 "12:30 · 87%" 格式

### 2. 音频播放器
- `application/resources/src/main/java/org/videolan/resources/VLCOptions.kt`：libOptions 中 `--audio-resampler soxr` 之后新增 `--soxr-resampler-quality=4`
- `application/vlc-android/src/org/videolan/vlc/util/VLCAudioFocusHelper.kt`：`AUDIOFOCUS_GAIN` 分支改为只恢复音量、不自动恢复播放（`lossTransient = false`）

**系统栏适配（音频播放器，非沉浸式）**
- `AudioPlayer.kt`：新增 `applyStatusBarPadding(expanded)`——展开态给 `content_layout` 顶部加状态栏高度 padding，收起态清零；新增 `applyContainerBottomMargin(collapsed)`——收起态把 `audio_player_container` 底部抬升到导航栏之上（`bottomInset` 为 0 时用 `navigation_bar_height` 资源兜底），展开态归零恢复全屏覆盖工具栏
- `AudioPlayerContainerActivity.kt`：`hideStatusIfNeeded()` 改为任何状态都保持状态栏可见（`show(statusBars())`，不再隐藏）；展开态不再隐藏状态栏，因此配套上述内容避让

### 3. 均衡器
- `application/vlc-android/src/org/videolan/vlc/gui/view/EqualizerBar.kt`：新增 `onValueClick` 回调、`setValueLabelClickable()`、`formatDb()`
- `application/vlc-android/src/org/videolan/vlc/gui/dialogs/EqualizerFragmentDialog.kt`：`fillBands()` 中绑定频段标签点击；新增 `showValueInputDialog()` / `showBandValueInputDialog()`（数字键盘输入 -20~+20 dB，应用到对应频段并保存历史）

### 4. 通用菜单
- `application/vlc-android/src/org/videolan/vlc/util/ContextOption.kt`：枚举加 `CTX_OPEN_WITH`；`ContextOption.media(MediaWrapper)` 增加 `CTX_OPEN_WITH`
- `application/vlc-android/src/org/videolan/vlc/util/Kextensions.kt`：新增 `suspend fun AppCompatActivity.openWith(media)`（FileProvider 授权 + ACTION_VIEW 选择器）
- `application/vlc-android/src/org/videolan/vlc/gui/dialogs/ContextSheet.kt`：渲染 `CTX_OPEN_WITH` 菜单项
- `application/vlc-android/src/org/videolan/vlc/gui/HeaderMediaListActivity.kt`：文件项 flags 加 `CTX_OPEN_WITH`，处理分支跳 `openWith(media)`
- `application/vlc-android/src/org/videolan/vlc/gui/browser/BaseBrowserFragment.kt`：媒体项加 `CTX_SHARE` + `CTX_OPEN_WITH`，处理分支分享/打开
- `application/vlc-android/src/org/videolan/vlc/gui/helpers/PlayerOptionsDelegate.kt`：新增 `ID_SHARE_FILE` / `ID_OPEN_WITH` 两个播放菜单项（音频+视频播放菜单），处理分支分享文件/其他应用打开
- 资源：`drawable/ic_open_with.xml`（新增）、`strings.xml` 加 `open_with/no_app_found`

### 5. 视频信息页
- `application/vlc-android/res/layout/player_hud.xml`：码率折线图 `stats_graphs` 下方新增 `stats_full_info` 容器
- `application/vlc-android/src/org/videolan/vlc/gui/video/VideoStatsDelegate.kt`：新增 `setupFullStats()`（构建音频/视频/输入三组统计行）与 `updateFullStats(stats)`（每 tick 更新数值），在 `initPlotView()` 调用并接入 `runnable`
- `strings.xml`：新增 `stat_decoded/stat_played/stat_lost/stat_blocks/stat_buffers/stat_frames/stat_input_read/stat_media_size/stat_input_bitrate/stat_demuxed_size/stat_content_bitrate/stat_dropped_corrupted/stat_dropped_discontinuity`

### 6. 默认设置
- `res/xml/preferences_video.xml`：`enable_clone_mode` 默认值 `false` → `true`；`popup_force_legacy`、`video_match_frame_rate` 保持为 `false`（**原版 3.7.1 默认即 `false`，这两项相对原版净变化为 0**）
- `res/xml/preferences_video_controls.xml`：`audio_boost`、`lock_use_sensor` 默认值 → `false`；`enable_fastplay` → `true`；`screenshot_mode` → `"2"`（三指轻按）
- `res/xml/preferences_audio.xml`：`audio_confirm_resume` 默认值 → `"1"`（不要/从不）
- `res/xml/preferences_audio_controls.xml`：`blurred_cover_background` 默认值 → `false`
- `res/xml/preferences_casting.xml`：`enable_casting` 默认值 → `false`
- `res/xml/preferences_adv.xml`：`prefer_smbv1` 默认值 → `false`
- `application/app/src/main/java/org/videolan/mobile/app/AppSetupDelegate.kt`：首次启动（未设置过该 key）预写入 `enable_clone_mode=true`，杜绝"是否自动激活克隆"弹窗；用户之后可自行修改
- `application/vlc-android/src/org/videolan/vlc/gui/MainActivity.kt`：整块删除首次启动的自动更新检查逻辑（永不联网、永不弹窗、写死不更新）
- `application/vlc-android/src/org/videolan/vlc/gui/dialogs/WhatsNewDialog.kt`：`neverAgain`（不再提示）复选框默认勾选（注：自动更新已整体移除，该更新弹窗不再出现，此项无实际作用）

### 7. 构建配置（为三架构单包改造）
- `settings.gradle`：AGP 版本改为 `9.1.1`（兼容 Gradle 9.4）；移除 `libvlcjni:libvlc` / `medialibrary` 两个本地原生模块引用，native 库改由 Maven AAR 提供
- `application/vlc-android/build.gradle`：移除 `devApi project(':libvlcjni:libvlc')` / `devApi project(':medialibrary')` 两行
- `application/app/build.gradle`：`defaultConfig` 增加 `ndk.abiFilters = ['arm64-v8a','armeabi-v7a','x86_64']`；`splits.abi.enable = false`（关闭 ABI 拆分，产出三架构合一 universal 单包）
- `gradle.properties`：低内存构建参数（`-Xmx2g -XX:MaxMetaspaceSize=1g`、`kotlin.daemon.jvmargs=-Xmx2048m`、`org.gradle.workers.max=2`、`parallel=false`）

---

## 三、构建方法

### 环境要求
| 工具 | 版本/路径 |
|---|---|
| JDK | 17（`tools/jdk-17.0.20.1+1`） |
| Gradle | 9.4.0（`tools/gradle-9.4.0`，或项目自带 wrapper） |
| Android SDK | `tools/android-sdk`（compileSdk 36 / buildTools 36.0.0） |
| NDK | 21.4.7075529（app 模块 abiFilters 用；libvlc/medialibrary 不本地编译） |
| libvlc | Maven Central 自动下载 `org.videolan.android:libvlc-all:3.7.0` + `medialibrary-all:0.13.17`（首次构建联网） |
| 签名 | `tools/vlcmod.keystore`（alias/pwd：`vlcmod`/`vlcmod123`） |

### 构建命令（universal 三架构合一，签名 release）
```bash
export JAVA_HOME=/path/to/jdk-17.0.20.1+1
export PATH=$JAVA_HOME/bin:/path/to/gradle-9.4.0/bin:$PATH
export ANDROID_HOME=/path/to/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME

cd vlc-android
gradle --no-daemon :application:app:assembleSignedRelease \
  -PkeyStoreFile=/path/to/vlcmod.keystore \
  -Pstorealias=vlcmod \
  -Pstorepwd=vlcmod123
```

### 产物
```
application/app/build/outputs/apk/signedRelease/VLC-Android-1.0.0-all.apk（发布时重命名为 VLCnext-1.0.0-all.apk）
```
单包同时包含 arm64-v8a / armeabi-v7a（armhf）/ x86_64 三种 ABI，支持 Android 9–16。
签名验证：
```bash
$ANDROID_HOME/build-tools/36.0.0/apksigner verify --print-certs VLCnext-1.0.0-all.apk
# Signer #1 certificate SHA-256: dd0795fc68ef95f73c3c53f45b26c940562f6c9a59b99fc5aed96dbee8de7e09
```

> **构建中断/被杀进程时的稳妥命令**：在 8GB 内存环境反复全量构建时，进程可能在
> dex/打包（lintVital、mergeDex）阶段被系统回收。此时使用单 worker + 跳过 lintVital 重跑即可成功：
>
> ```bash
> gradle --no-daemon --max-workers=1 :application:app:assembleSignedRelease \
>   -PkeyStoreFile=/path/to/vlcmod.keystore -Pstorealias=vlcmod -Pstorepwd=vlcmod123 \
>   -x lintVitalSignedRelease
> ```
>
> 若构建被 OOM 杀进程，删除 `/home/user/.gradle/caches/journal-1/journal-1.lock` 后重跑即可。

---

## 三.五、v3.7.1.2 新增功能（2026-10-06）

本轮在 v3.7.1.1 基础上新增 6 项功能（用户确认清单后实施，libvlc 层不可行项已放弃）。

### 功能清单

| # | 功能 | 说明 |
|---|---|---|
| 1 | 轨道页 / 音频播放列表第一行显示原始文件名 | 列表主标题从媒体库标题改为原始文件名（含扩展名），如 `song.mp3` |
| 2 | 音频播放列表三点菜单增加"其他应用打开" | 播放列表项菜单与"分享"并列增加"其他应用打开" |
| 3 | 设置-音频新增"短暂焦点变化暂停播放"开关 | 默认勾选；勾选=短暂焦点变化暂停，取消=仅降低音量（duck） |
| 4 | 设置-高级-性能新增"重采样和均衡器质量"下拉 | 5 档：快速/低/中/高/很高（soxr 0-4），默认很高=4（原版硬编码值），界面样式同"音频输出" |
| 5 | "重采样和均衡器质量"下方新增"混音到单声道"开关 | 勾选后追加 `--audio-filter=mono`，立体声下混为单声道输出 |
| 6 | 音频信息页新增歌词静态显示 | 音频轨列表下方显示歌词全文：mp3/flac 内嵌歌词优先 → 同目录同名 `.lrc` → 无则显示"此曲无词" |

### 具体更改了哪些代码

1. **文件名显示**
   - `application/vlc-android/res/layout/audio_album_track_item.xml`：`android:text="@{item.title}"` → `"@{item.fileName}"`（轨道页标题绑定原始文件名）
   - `application/vlc-android/res/layout/playlist_item.xml`：`android:text="@{media.title}"` → `"@{media.fileName}"`（播放列表标题绑定原始文件名）
   - `MediaWrapper.getFileName()` 为既有 API，未新增。

2. **播放列表菜单"其他应用打开"**
   - `application/vlc-android/src/org/videolan/vlc/gui/audio/AudioPlayer.kt`：
     - import 增加 `ContextOption.CTX_OPEN_WITH` 与 `org.videolan.vlc.util.openWith`
     - `onPopupMenu()` 的 flags 行：`addAll(CTX_ADD_TO_PLAYLIST, CTX_SET_RINGTONE, CTX_SHARE)` → 追加 `CTX_OPEN_WITH`
     - `onContextAction()` 增加分支 `CTX_OPEN_WITH -> lifecycleScope.launch { (requireActivity() as AppCompatActivity).openWith(playlistAdapter.getItem(position)) }`

3. **短暂焦点变化暂停播放开关**
   - `application/vlc-android/res/xml/preferences_audio.xml`：`audio_task_removed` 后新增 `CheckBoxPreference`（key=`pause_on_transient_focus_loss`，defaultValue=true）
   - `application/vlc-android/src/org/videolan/vlc/util/VLCAudioFocusHelper.kt`：`AUDIOFOCUS_LOSS_TRANSIENT` 分支改为读开关——勾选 `pausePlayback()`，未勾选 `duckPlayback()`（新增私有方法，复用原 CAN_DUCK 降 1/3 音量逻辑）
   - `application/resources/src/main/res/values/{,values-zh-rCN,values-zh-rTW}/strings.xml`：新增 `pause_on_transient_focus_loss_title/summary`（中英繁三语）

4. **重采样和均衡器质量下拉**
   - `application/vlc-android/res/xml/preferences_adv.xml`：`aout` 之后新增 `ListPreference`（key=`resampling_quality`，defaultValue="4"）
   - `application/resources/src/main/res/values/arrays.xml`：新增 `resampling_quality_entries`（5 项，引用字符串）/ `resampling_quality_values`（0-4）
   - `application/resources/src/main/java/org/videolan/resources/VLCOptions.kt`：`--soxr-resampler-quality=4` 硬编码改为 `"--soxr-resampler-quality=" + pref.getString("resampling_quality", "4")`
   - 三语字符串：`resampling_quality` 系列 + 档位名称

5. **混音到单声道开关**
   - `application/vlc-android/res/xml/preferences_adv.xml`：`resampling_quality` 下方新增 `CheckBoxPreference`（key=`force_mono_mix`，defaultValue=false）
   - `application/resources/src/main/java/org/videolan/resources/VLCOptions.kt`：勾选时追加 `options.add("--audio-filter=mono")`（libvlc.so 内置 mono filter，已验证支持）
   - 三语字符串：`force_mono_mix_title/summary`

6. **音频信息页歌词**
   - `application/vlc-android/src/org/videolan/vlc/gui/InfoActivity.kt`：
     - onCreate 中：`item.type == MediaWrapper.TYPE_AUDIO` 时显示歌词区（IO 线程加载，主线程 setText），否则隐藏
     - 新增 `loadLyrics()`：内嵌 → 同目录同名 `.lrc` → null（显示"此曲无词"）；`readLrcFile()` 读 `同目录/同名.lrc`
   - 新增 `application/vlc-android/src/org/videolan/vlc/util/LyricsUtils.kt`：纯 Java 实现的歌词解析器——
     - MP3：ID3v2.3/2.4 `USLT` 帧（ISO-8859-1 / UTF-8 / UTF-16 带/不带 BOM，含 unsynchronisation 还原）
     - FLAC：Vorbis-comment `LYRICS` 键（大小写不敏感）
     - 最多扫描文件前 2MB
   - `application/vlc-android/res/layout/info_activity.xml`：轨道 RecyclerView（`@+id/list`）下方新增歌词 `TextView`（`@+id/lyrics_text`），list 底部约束改为 `toTopOf=lyrics_text`，歌词区默认 gone（仅音频显示）
   - 三语字符串：`no_lyrics`（英文 No lyrics for this song / 简中 此曲无词 / 繁中 此曲無詞）

### 说明
- 歌词显示格式：lrc 内容逐行原样显示（含 `[mm:ss]` 时间戳与歌词文字），不做时间同步，静态展示全文。
- flac 内嵌歌词读取依赖文件本身带 LYRICS 标签；无内嵌时自动回退同目录 `.lrc`。

## 三.六、v3.7.1.3 Bug 修复（2026-10-06）

用户实测 v3.7.1.2 后上报 7 个问题（含 2 个"功能不生效"），本轮全部修复并重新构建。APK MD5 见 `MD5.txt`。

### A. 信息页 lrc 歌词中文乱码
- **原因**：`readLrcFile()` 用 `readText()` 按 UTF-8 直读，用户 lrc 为 GBK/GB2312 编码 → 中文全乱码（英文正常）。
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/InfoActivity.kt`
  - `readLrcFile()`：改为 `readBytes()` → 先严格 UTF-8 解码（成功且不含 `\uFFFD` 替换符则用之），否则回退 **GB18030**（兼容 GBK/GB2312 全字符集）
  - 新增 `import java.nio.charset.Charset`
- **影响**：内嵌歌词（ID3 USLT 按帧内编码字段、FLAC Vorbis 为 UTF-8）不受影响。

### B. 专辑曲目列表双行：第一行文件全名 + 第二行曲目时长
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/audio/AudioAlbumTracksAdapter.kt`
  - 第 122 行 `binding.subtitle.text = MediaUtils.getMediaSubtitle(item)`（原"时长-歌手"混合）→ 改为 `if (item.length > 0) Tools.millisToText(item.length) else null`（第二行只显示时长）
  - 新增 `import org.videolan.medialibrary.Tools`，移除不再使用的 `MediaUtils` import
- 第一行标题上一轮已绑 `item.fileName`，无需改动。

### C. 音频浏览器"轨道"标签页双行：文件全名 + 曲目时长
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/audio/AudioBrowserAdapter.kt`
  - `onBindViewHolder` 的 `item is MediaWrapper` 分支内、仅对 `MediaItemViewHolder`（TYPE_MEDIA，即"轨道"tab 的列表项）生效：
    - 第一行：`binding.title.text = item.fileName`（覆盖布局绑定的 `item.title`，显示含扩展名的文件全名）
    - 第二行：`binding.subtitle.text = Tools.millisToText(item.length)`，无时长则 `View.GONE`（覆盖布局绑定的 `item.description`，原为"专辑-歌手"）
  - 新增 `import org.videolan.medialibrary.Tools`
- **影响**：布局 `audio_browser_item.xml` 未改，专辑/艺术家/流派/播放列表 tab 继续显示各自原有信息。

### D. 底部播放进度条（mini bar）只要一行文件全名
- **修改**（3 个文件）：
  1. `application/vlc-android/src/org/videolan/vlc/gui/view/AudioMediaSwitcher.kt`：`updateMedia` 非章节分支标题 `service.title` → `service.currentMediaWrapper?.fileName ?: service.title`（mini 条与展开页两个切换器共用此方法，一处生效）
  2. `application/vlc-android/src/org/videolan/vlc/gui/view/HeaderMediaSwitcher.kt`：`artistView.visibility = GONE`（隐藏副标题行，mini 条只剩一行）
  3. `application/vlc-android/src/org/videolan/vlc/gui/view/CoverMediaSwitcher.kt`：`artistView.visibility = GONE`（展开播放器封面旁同样只留一行文件名）

### E. 播放列表第二行只有时间
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/audio/PlaylistAdapter.kt`
  - 第 131 行 `holder.binding.subTitle = MediaUtils.getMediaSubtitle(media)` → `if (media.length > 0L) Tools.millisToText(media.length) else null`（第二行只显示时长，无时长自动隐藏该行）
  - 新增 `import org.videolan.medialibrary.Tools`，移除不再使用的 `MediaUtils` import

### F. 重采样质量 / 混音到单声道"不生效" → 重启机制
- **原因（已用 APK 内 libvlc.so strings 验证）**：参数本身有效——libvlc.so 含 mono 音频滤镜模块（`channel_mixer/mono`）与 soxr 重采样器（`soxr-resampler-quality`）；但 libvlc 选项在**播放服务启动时一次性快照**（`VLCOptions.getLibVlcOptions()`），运行中改设置不会作用于已启动实例 → 表现为"不管用"。
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/preferences/PreferencesAdvanced.kt`
  - `onSharedPreferenceChanged` 的 `when` 增加分支：
    ```kotlin
    "resampling_quality", "force_mono_mix" -> {
        lifecycleScope.launch { restartLibVLC() }   // 立即重启 libvlc 实例，新参数生效
        UiTools.restartDialog(requireActivity())    // 弹"重启 VLC / 稍后"对话框
    }
    ```
  - 完全复刻 midi 音色库选择后的处理模式；点"稍后"则本次不重启，下次启动自动生效。

### G. flac 内嵌歌词不显示 → 双路解析 + 键扩展
- **原因**：
  1. 带 ID3v2 前缀的 FLAC（mp3→flac 转换常见）被 `detectFormat` 判为 MP3，解析完 ID3（通常无 USLT 歌词帧）后直接返回空，**根本没去解析后面的 FLAC Vorbis 歌词块**；
  2. Vorbis-comment 歌词键只匹配 `LYRICS`，而常见工具写入的是 `UNSYNCEDLYRICS` / `SYNCEDLYRICS`。
- **修改**：`application/vlc-android/src/org/videolan/vlc/util/LyricsUtils.kt`
  - `readEmbeddedLyrics()`：改为**双路解析**——开头是 `ID3` 时先解析 ID3 USLT，再按 `id3End()` 跳过 ID3 标签、用 `findFlacMarker()` 找到 `fLaC` 标记后继续解析 FLAC Vorbis 歌词（两路都试，取第一个非空结果）
  - `parseFlacLyrics(b, startOffset)`：起始偏移参数化（支持从 `fLaC` 标记后开始，不再写死 `pos = 4`）
  - `parseVorbisComment()`：歌词键匹配扩展为 `LYRICS` / `UNSYNCEDLYRICS` / `SYNCEDLYRICS`（均忽略大小写）
  - 移除不再使用的 `detectFormat` 与 `FORMAT_MP3`/`FORMAT_FLAC` 常量

## 三.七、v3.7.1.4 功能与修复（2026-10-07）

本轮主线：**集成真正的 MediaInfoLib 原生库**（mpv / VLC 桌面版同款引擎），信息页"详细信息"显示 `inform()` 完整原始文本（不删减）；同时修复 flac/mp3 内嵌歌词乱码/不显示、轨道 tab 文件名仍非全名、信息页布局、视频菜单入口等遗留问题。APK MD5 见 `MD5.txt`。

### H. 内嵌歌词深水区修复（flac/mp3 乱码、不显示）——根因实锤
用 3 个用户实测文件（`_Overture - William_Tell_.flac`、`(萨克斯音乐) - 茉莉花.flac`、`(未知唱片集)-饭思思 - 蜜雪冰城(正式版).mp3`）逐字节核对，找到两处解析 bug：
- **G1 FLAC 元数据块长度是 3 字节**：旧代码用 4 字节大端读块长，`(萨克斯音乐) - 茉莉花.flac` 第二块 `00 00 22`（=34）被读成 8720 → 块边界错乱 → Vorbis 歌词块永远找不到。
- **G2 mp3 USLT UTF-16 描述符终止后只跳 1 字节应为 2**：`蜜雪冰城(正式版).mp3` 的 USLT `enc=1`（UTF-16），payload = `01 "XXX" 00 00 FF FE [正文]`，旧代码起点落在 BOM 的 `FF` 上 → 整段字节序错乱 → 乱码。
- **修改**：`application/vlc-android/src/org/videolan/vlc/util/LyricsUtils.kt`
  - 新增 3 字节 `flacBlockLength()` 读 FLAC 元数据块长
  - USLT / TXXX 的 UTF-16 分支正文起点改为 `descEnd + 2`
  - 新增 `TXXX:lyrics` 帧兼容
  - 新增 `decodeLatin1OrCjk()`：ISO-8859-1 标签但实为 GBK 的中文稿件用 GB18030 兜底
  - 新增 `import java.nio.charset.Charset`
- **验证**：修复后 3 个文件的内嵌歌词（UTF-8 中文 FLAC LYRICS、UTF-16 中文 mp3 USLT）全部正确解析。

### I. 轨道 tab 文件名仍非全名 → 异步绑定覆盖修复
- **原因**：`audio_browser_item.xml` / `audio_browser_card_item.xml` 的 title/subtitle 用 `vlc:asyncText="@{item.title}"` / `@{item}` **异步绑定**，执行晚于 onBindViewHolder 的代码赋值 → 把"文件全名+时长"覆盖回"媒体标题+专辑-歌手"；`.mid` 因无元数据（标题=文件名、description 空自动 GONE）碰巧正常。
- **修改**（4 个文件）：
  1. `application/vlc-android/res/layout/audio_browser_item.xml`、`audio_browser_card_item.xml`：title/subtitle 移除 asyncText/placeholder 绑定（subtitle 默认 `visibility="gone"` 防艺术家行闪烁）
  2. `application/vlc-android/src/org/videolan/vlc/gui/audio/AudioBrowserAdapter.kt`：onBind 扩展为同时覆盖 `MediaItemViewHolder`（列表）与 `MediaItemCardViewHolder`（卡片），第一行 `item.fullFileName()`、第二行 `Tools.millisToText(item.length)`
  3. 新增 `application/vlc-android/src/org/videolan/vlc/util/MediaWrapperExt.kt`：`fun MediaWrapper.fullFileName()`（file:// 取 `uri.lastPathSegment`，否则 `fileName`）
- 专辑曲目列表无需改——`MediaWrapper.getFileName()` 本身即 `uri.lastPathSegment`（文件全名），其布局同步绑定 `item.fileName` 不冲突。

### J. 信息页标题 + 歌词（MediaInfo 已移除）
- **布局**：`application/vlc-android/res/layout/info_activity.xml`
  - 音频信息页两个大标题（样式与"音频轨"条目 title 一致，18sp bold）：`track_info_title`（音频轨信息）、`lyrics_title`（歌词）；顺序链：音频轨信息标题 → 轨道列表 → 歌词标题 → 歌词正文 → 页面底部；视频页歌词区 GONE，只显示轨道信息
  - 歌词正文 `lyrics_text`（`?attr/list_subtitle` 样式，与音频轨参数文字一致）
- **代码**：`application/vlc-android/src/org/videolan/vlc/gui/InfoActivity.kt`
  - 歌词标题与歌词正文同步显隐（仅音频）；`LyricsUtils` 纯 Java 解析（mp3 ID3 USLT / flac Vorbis LYRICS / 同目录 .lrc，GB18030 回退），不依赖任何原生库
- **说明**：v3.7.1.4 曾集成 MediaInfoLib 显示"详细信息"（`detail_title` + `mediainfo_text` + `net/mediaarea/mediainfo/MediaInfo.kt` + 三 ABI `libmediainfo.so`），经多轮 Android 16 兼容修复后用户决定**整体移除**（见章节 V），信息页回归"轨道信息 + 歌词"两级结构。

### K. 视频播放器菜单新增"文件信息"
- **修改**：`application/vlc-android/src/org/videolan/vlc/gui/helpers/PlayerOptionsDelegate.kt`
  - 新增 `ID_FILE_INFO = 26L`；`setup()` 视频分支 `ID_VIDEO_STATS` 后追加 `PlayerOption(ID_FILE_INFO, R.drawable.ic_information, R.string.file_information)`
  - `when(id)` 新增分支：取当前播放媒体 → `Intent(activity, InfoActivity::class.java)` + `putExtra(TAG_ITEM, media)` 跳转信息页
  - 新增 import：`org.videolan.resources.TAG_ITEM`、`org.videolan.vlc.gui.InfoActivity`

### L. 多语言（中 / 英 / 繁）
- `application/resources/src/main/res/values/strings.xml`（英文）、`values-zh-rCN/strings.xml`（中文）、`values-zh-rTW/strings.xml`（繁体）新增：
  - `track_information`：Track information / 音频轨信息 / 音訊軌資訊
  - `lyrics`：Lyrics / 歌词 / 歌詞
  - `file_information`：File information / 文件信息 / 檔案資訊

## 三.八、v3.7.1.5 信息页修复（2026-10-07）

本轮修复文件信息页 4 个验收问题：部分文件不显示音频轨/字幕轨、部分音频轨被挡住、"歌词"与原有信息间隔过大、"详细信息"被挤出屏幕无法读取。APK MD5 见 `MD5.txt`。

### R. 轨道保持 VLC 原有（libvlc）解析（最终口径）
- **最终决定**：音频轨/视频轨/字幕轨**不改动**，维持官方 VLC 原有行为（libvlc `IMedia.parse()` + `getAllTracks()` 展示）。曾尝试改用 MediaInfoLib 结构化轨道，按用户要求整体回滚——轨道数据源、`MediaInfoAdapter`、`InfoModel.parseTracks` 全部恢复 v3.7.1.4 原样，`MediaInfoTrackReader.kt` 已删除。

### S. 布局修复（轨道挤压 / 间距过大 / 详细信息不可见）
- **原因**：`info_activity.xml` 中轨道 RecyclerView `@+id/list` 高度为 `0dp`（上下约束 Top=track_info_title、Bottom=lyrics_title），ConstraintLayout 强行拉满——轨道只有 1 条时，歌词标题被推到屏幕中下段、歌词与"音频轨信息"之间出现大段空白、"详细信息"整段被挤出屏幕。
- **修改**：`application/vlc-android/res/layout/info_activity.xml`——`list` 高度 `0dp` → `wrap_content`（内容多高就多高，歌词标题紧贴轨道列表）。间距因此统一：轨道信息标题/歌词标题/详细信息标题三者 marginTop 均为 24dp（音频页"歌词与原有信息间隔 = 歌词与详细信息间隔"；视频页"详细信息与原有内容间隔"同理）。
- **效果**：歌词/详细信息回到可读位置；页面整体高度由内容决定，NestedScrollView 正常滚动。
### T. 歌词支持 content:// 打开方式（Android 16 修复，MediaInfo 部分已随库移除）
- **歌词修复（保留）**：`LyricsUtils` 新增 `readEmbeddedLyrics(InputStream)` 重载；`InfoActivity.readEmbeddedLyrics` 对 `content://` 走 `contentResolver.openInputStream(uri)` 读流解析（mp3 USLT / flac Vorbis 内嵌歌词在 SAF 打开方式下同样可用）。整体 try/catch，打不开静默（页面不闪退）。
- **MediaInfo 部分（已移除）**：原 `loadMediaInfo()` 中 content:// 走 `openFileDescriptor` + `OpenFd(fd) == 0` 判断的修复，随 MediaInfoLib 整体删除（见章节 V）。

### U. Android 16（16KB 页）支持：libaudio_channel 重编对齐
- **根因**：Android 15/16 的 16KB 页设备（部分新机型）**拒绝加载 4KB 对齐的 .so**（`dlopen` 失败）。此前 `libaudio_channel.so` 用 NDK r21 默认链接为 4KB 对齐（LOAD Align=0x1000）→ 这些设备上声道切换桥接库加载失败。
- **修改**：`libaudio_channel.so`（声道切换桥接）用 NDK clang 重编三 ABI，加 `-Wl,-z,max-page-size=16384`，LOAD Align=0x4000（16KB）；**向后兼容 4KB 设备**（0x4000 是 0x1000 的整数倍，4KB 页设备照常加载）。
- **效果**：Android 16（16KB 页）设备上声道切换功能正常；4KB 设备行为不变。
- **注**：原本轮还含 `libmediainfo.so` 16KB 对齐重编，随 MediaInfo 整体移除（见章节 V），不再需要。

### V. 删掉 MediaInfo 支持（最终版，2026-10-07）
- **决定**：按用户要求将 MediaInfoLib（"详细信息"功能）**删干净**，信息页恢复不依赖 MediaInfo 的状态。
- **删除内容**：
  1. `application/app/src/main/jniLibs/{arm64-v8a,armeabi-v7a,x86_64}/libmediainfo.so`（3 个，约 30 MB）；
  2. `application/vlc-android/src/net/mediaarea/mediainfo/MediaInfo.kt`（JNI 封装整包）；
  3. `InfoActivity.kt`：`loadMediaInfo()` 函数、`import net.mediaarea.mediainfo.MediaInfo` / `android.os.ParcelFileDescriptor`、onCreate 中 mediainfo report 加载块；
  4. `info_activity.xml`：`detail_title` + `mediainfo_text` 两个 TextView，`lyrics_text` 底部约束改回 `layout_constraintBottom_toBottomOf="parent"`；
  5. 三语 `detailed_information` 字符串（values / values-zh-rCN / values-zh-rTW）；
  6. `tools/mediainfo-src/`、`tools/mediainfo-out/`、`tools/mediainfo-out-16k/`、`tools/mediainfo/`、`tools/build-mediainfo.sh`、`tools/build-mediainfo-16k.sh`。
- **保留**：轨道信息维持 VLC 原版 libvlc 解析；歌词（LyricsUtils 纯 Java）；视频播放器菜单"文件信息"入口（跳转信息页，不再有"详细信息"区块）；`libaudio_channel.so`（16KB 对齐，声道切换）；三语 `track_information` / `lyrics` / `file_information` / `no_lyrics`。
- **APK 体积**：105.2 MB → 93.6 MB。

## 三.九、v3.7.1.7 文件全名与分享修复（2026-10-07）
- **背景**：用户反馈三点弹窗与"分享轨道信息"的文本仍是元数据标题（如 `Overture - William Tell`），要求统一显示**原始文件名（含扩展名）**；并要求分享/信息图标统一用 VLC 自带图标（"其他应用打开"图标**不改动**）；同时给"开始记录日志"崩溃加兜底。
### A. 三点弹窗标题 → 文件全名
- **文件**：`application/vlc-android/src/org/videolan/vlc/gui/dialogs/ContextSheet.kt`（`onViewCreated`）
- **改动**：弹窗标题由 `media.title` 改为——当条目为 `MediaWrapper` 时用 `media.fullFileName()`（URI 末段原始文件名，含扩展名，如 `_Overture - William_Tell_.flac`）；专辑 / 艺人 / 播放列表等非文件条目保持原标题。覆盖音频播放器队列三点、音频 / 视频浏览器三点等所有 ContextSheet 弹窗。
- **涉及代码**：新增 import `org.videolan.vlc.util.fullFileName`；`onViewCreated` 中 `val title = if (media is MediaWrapper) media.fullFileName() else media.title`，`ctxCoverTitle` / `ctxTitle` 同时使用。
### B. 分享轨道信息文本 → 文件全名
- **文件**：`application/vlc-android/src/org/videolan/vlc/gui/helpers/PlayerOptionsDelegate.kt`（`ID_SHARE` 分支）
- **改动**：生成文本 `正在欣赏 {标题} · {专辑} · {艺人}` 中的标题由 `media.title` 改为 `media.fullFileName()`，分享内容显示完整文件名。
- **涉及代码**：新增 import `org.videolan.vlc.util.fullFileName`；`trackInfo` 构建中 `val displayTitle = media.fullFileName()` 替代 `media.title`。
### C. 分享 / 信息图标核对（VLC 自带，无代码改动）
- 分享轨道信息 = `ic_share`、分享 = `ic_share`、文件信息 = `ic_information` —— 均为 VLC 自带图标，维持不变。
- **"其他应用打开"图标不改动**：保持 `ic_open_with`（含自定义 drawable 一并保留，未删除）。
### D. "开始记录日志"崩溃兜底
- **文件**：`application/vlc-android/src/org/videolan/vlc/DebugLogService.kt`
- **改动**：
  1. `start()` 整体 try/catch：日志采集 / 前台服务启动任一环节失败时不再崩溃，记录 `Log.w(TAG, ...)`、安全停止 logcat、回调 `MSG_STOPPED`（DebugLogActivity 按钮自动恢复可点）；
  2. `stop()` 中 `logcat?.stop()` 加 null 保护与 try/catch，避免停止时崩溃；
  3. 新增 `import android.util.Log` 与 `TAG = "VLC/DebugLogService"`。
- **说明**：官方配置（`foregroundServiceType="dataSync"` + `FOREGROUND_SERVICE_DATA_SYNC` 权限、Logcat exec try/catch）齐全；本轮为防崩溃兜底，崩溃真因定位需抓取一次崩溃栈（失败时会输出 `VLC/DebugLogService` 的 Log.w）。
- **已知未决**：VCD 光盘 `.dat` 文件"打不开 / 个别被当成音频"问题未在本轮处理（`MediaUtils` 与官方一致，需用户提供打开 .dat 时的日志 / 错误截图后再对症修）。

## 三.十、v3.7.1.8 分享清理 / 视频信息页还原 / 播放进度开关 / 语言裁剪（2026-10-07）
- **背景**：用户要求——分享轨道信息只显示"正在欣赏 文件全名"；视频信息页恢复官方默认；设置新增"不保存视频播放进度"开关；"详尽模式"默认不勾选；语言裁剪为简体 / 繁体 / 英文（zh-SG 归简体）。
### A. 分享轨道信息 → 只显示"正在欣赏 {文件全名}"
- **文件**：`application/vlc-android/src/org/videolan/vlc/gui/helpers/PlayerOptionsDelegate.kt`（`ID_SHARE` 分支）
- **改动**：删除专辑 / 艺人拼接，`trackInfo` 只保留 `media.fullFileName()`；分享文本 = `正在欣赏 (萨克斯音乐)-茉莉花.flac`（三语 `share_track` 格式不变）；移除不再使用的 `TextUtils` import。
### B. 视频信息页恢复官方默认
- **根因**：`track_info_title`（"音频轨信息"大标题）原绑定 `item.itemType == MediaLibraryItem.TYPE_MEDIA`，而 `MediaWrapper.getItemType()` 恒返回 32（`TYPE_MEDIA` 值），导致**视频页也显示该音频专用标题**；轨道列表 `list` 的 bottom 约束指向歌词标题（视频页 GONE），ConstraintLayout 把列表**强制拉伸**到歌词位置 → 大片空白。
- **改动**：
  1. `info_activity.xml`：`track_info_title` 默认 `visibility="gone"`（删除数据绑定表达式）；`list` 删除 `layout_constraintBottom_toTopOf="@+id/lyrics_title"`（`lyrics_title` 的 top 约束仍指向 `list`，音频页歌词照常紧贴列表下方，视频页列表不再拉伸）；
  2. `InfoActivity.kt`：`if (item is MediaWrapper)` 块内 `binding.trackInfoTitle.visibility = if (item.type == MediaWrapper.TYPE_AUDIO) View.VISIBLE else View.GONE`（与歌词同一判断，音频页显示标题，视频页隐藏）。
- **效果**：视频信息页 = 官方默认（文件名 / 长度 / 大小 + 轨道列表）；音频页"音频轨信息 → 列表 → 歌词"不变。
### C. 设置新增"不保存视频播放进度"开关
- **设置项**：`preferences.xml`「历史」分类最上方（"播放历史"上面）；key=`no_video_resume`，默认不勾选；三语标题 / 摘要新增（en / 简 / 繁，zh-rSG 同步简体）。
- **保存侧**：`PlaylistManager.kt` `saveMediaMeta`——`media.type == TYPE_VIDEO` 且开关开启时跳过 `setLastTime`（音频进度不受影响）。
- **恢复侧**：`VideoPlayerActivity.kt` 两处——① 媒体库视频 `media.time` 恢复（`startTime = media.time`）前判断开关；② 外部 / 非库视频 `VIDEO_RESUME_TIME` 恢复前判断开关。勾选后一律从头播放。
- **附带**：勾选可绕开"视频 CD 的 DAT 文件闪退"疑点（若闪退与进度恢复有关）。
### D. "详尽模式"默认不勾选
- **文件**：`preferences_adv.xml`（高级设置 → 开发者偏好）与 `preferences_dev.xml` 两处 `enable_verbose_mode` `android:defaultValue` `"true"` → `"false"`；繁体标题 `Verbose` → `詳盡模式`。
### E. 语言裁剪：只保留 简体 / 繁体 / 英文（zh-SG 归简体）
- **删除**：`application/resources/src/main/res/` 下 74 个语言目录（ar / de / fr / ja / ko / ru …… 及 `values-en-rGB` 等），仅保留 `values`（英文默认）、`values-zh-rCN`（简）、`values-zh-rTW`（繁）；配置限定符目录（`values-land`、`values-sw600dp`、`values-v19`、`values-ldrtl` 等）**全部保留**。
- **zh-SG 归简体**：新建 `values-zh-rSG`，内容 = 简体中文（复制 `values-zh-rCN`）→ 新加坡中文设备直接显示简体。
- **后果**：今后新增 / 修改字符串需同步 4 份（en / 简 / 繁 / zh-rSG）；其他语言设备一律英文。APK 体积 -3.4 MB（93.6 → 90.2 MB）。

## 三.十一、v3.7.1.9 忘掉播放进度 / 删媒体权限 / 引导页两选项 / 信息页标题间距（2026-10-07）
- **背景**：用户确认清单后实施——"不保存播放进度"升级为"忘掉已存进度，再次播放与全新一样"；系统权限页删掉"照片和视频""音乐和音频"两项；首次引导页删掉"仅有常规媒体权限"选项（保留两选项，默认完整访问权限）；信息页大标题改名并统一两组间距。
### A. "不保存视频播放进度" → 开启后"忘掉"旧进度
- **文件**：`application/vlc-android/src/org/videolan/vlc/gui/video/VideoPlayerActivity.kt`
- **改动**：
  1. 外部视频恢复点（`VIDEO_RESUME_TIME`）：无论开关是否开启，恢复时一律把存储的进度写回 `-1`（一次性消费并忘掉）；开关开启时不再用它作为起点；
  2. 媒体库视频恢复点：开关开启时把 `media.time` 清零（内存中忘掉旧进度），使任何入口再次播放都与全新文件一致；开关关闭时保持官方恢复行为。
- **说明**：保存侧（`PlaylistManager.kt` 视频跳过 `setLastTime`）在 v3.7.1.8 已实施，本轮不动。
### B. 删掉系统权限"照片和视频""音乐和音频"
- **文件**：`application/vlc-android/AndroidManifest.xml`
- **改动**：删除 `READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO` / `READ_MEDIA_IMAGES` 三个 `<uses-permission>` 声明。
- **影响**：Android 13+ 系统"应用权限"页不再出现这两项（仅剩 通知 + 所有文件访问权限）；已核实 `Permissions.kt`——Android 13+ 的读写判断以"完整访问权限（`isExternalStorageManager()`）"为主，删掉旧媒体权限后功能不受影响；`Permissions.kt` 中相关 `checkSelfPermission` 调用保留（未声明权限恒返回拒绝，走 `isExternalStorageManager()` 分支）。
### C. 首次引导页：删掉"仅有常规媒体权限"选项
- **文件**：`application/vlc-android/res/layout/onboarding_permission.xml` + `src/org/videolan/vlc/gui/onboarding/OnboardingPermissionFragment.kt`
- **改动**：
  1. 布局：删除 `permMedia`（仅有常规媒体权限）卡片，`permNone`（没有文件权限）与 `permAll`（完整访问权限）两端重新约束居中（`permNone.end↔permAll.start` 互链，`permAll` 承接原 `permMedia` 的 margin / 顶部 / 底部约束）；`permDescription` 说明文字改挂在 `permAll` 下方；
  2. 代码：删除 `permMedia` / `permMediaImage` 字段、`findViewById`、点击监听与 `onClick` 分支；`onResume` 恢复选中逻辑只处理 `NONE` / 其余（`ALL`）。
- **默认**：完整访问权限保持默认选中（`PermissionType.ALL` + `currentlySelected = permAllImage`）。
- **残留说明**：`PermissionType.MEDIA` 枚举与 `ic_perm_media` drawable 保留（`PermissionListDialog` 的"部分授权"图标仍用），但引导流程中已无任何入口能选到 MEDIA；`OnboardingActivity.askPermission` 的 MEDIA 分支（申请 `READ_MEDIA_*`）成为不可达代码。
### D. 信息页：大标题改名 + 两组间距统一
- **改名**：`track_information` 字符串四语同步——简体 `音频轨信息 → 音频轨`、繁体 `音訊軌資訊 → 音訊軌`、英文 `Track information → Audio tracks`、zh-rSG 同步简体。
- **间距**（`info_activity.xml`）：
  1. 歌词标题 `lyrics_title` marginTop `24dp → 8dp`（歌词↔轨道列表间距 = 大标题↔轨道列表现有 8dp，两组一致）；
  2. 歌词正文 `lyrics_text` marginTop `8dp → 4dp`（歌词↔正文间距 = 小节"音频轨"↔详情现有 4dp，两组一致）。
- 大标题↔列表（8dp）、小节↔详情（4dp）为官方既有间距，未改动。
### E. 多语言同步
- `track_information` 已同步 4 份：英文 / 简体 / 繁体 / zh-rSG（复制简体）。其余无新增字符串。

## 三.十二、v3.7.1.10 修复：歌词间距未生效 / 播放进度未忘净 / 开关重启对话框（2026-10-07）
- **背景**：v3.7.1.9 验收反馈——D 歌词间距仍过大；A 播放进度"没忘干净"；设置里"不保存视频播放进度"开关需与"混音到单声道"一样弹重启对话框。
### D1. 歌词间距未生效 → 根因与修复
- **根因**：`info_activity.xml` 歌词区存在**双向互链**（`lyrics_title.bottom→lyrics_text.top` 且 `lyrics_text.top→lyrics_title.bottom`，另 `lyrics_text.bottom→parent`）。ConstraintLayout 将互引视图视为**隐式 spread 链**，把 `list` 底部到页面底部的剩余空间**均分到各间隙**——marginTop 值（24 或 8）因此完全不生效，歌词标题/正文被推到页面中部（截图可见歌词标题距轨道详情约 140dp 空白）。
- **修复**：删除 `lyrics_title` 的 bottom 约束、`lyrics_text` 的 bottom 约束与双向引用，改为**纯单向约束**：`lyrics_title.top→list.bottom`（marginTop 8dp）、`lyrics_text.top→lyrics_title.bottom`（marginTop 4dp）。间距现在严格由 margin 决定。
### A1. 播放进度"没忘干净" → 两处遗漏
- **根因**：v3.7.1.9 只处理了 `media.time` 与 `VIDEO_RESUME_TIME` 恢复点，但 `VideoPlayerActivity` 自身还有两条进度路径未受开关控制：
  1. `savedTime`（活动暂停/旋转时保存的播放位置）：恢复逻辑 `startTime = savedTime` 不读开关 → 旋转/切后台后仍续播；
  2. 退出保存 `settings.putSingle(VIDEO_RESUME_TIME, savedTime)`（onStop）无条件写回 → 勾选后旧进度仍可能被写回。
- **修复**：`VideoPlayerActivity.kt` 两处加 `no_video_resume` 判断——① 恢复：开关开启时跳过 `savedTime`；② 保存：开关开启时强制写回 `-1`（忘掉）。
### F. 设置开关 → 弹重启对话框（与"混音到单声道"一致）
- **文件**：`application/vlc-android/src/org/videolan/vlc/gui/preferences/PreferencesFragment.kt`
- **改动**：`onSharedPreferenceChanged` 新增 `"no_video_resume"` 分支——`VLCInstance.restart() + restartMediaPlayer()`（立即重启 libvlc 使开关生效）并 `UiTools.restartDialog(activity)`（弹"重启 VLC？"对话框，确定则杀进程完全重启、稍后则不重启）；新增 `lifecycleScope` / `kotlinx.coroutines.launch` / `VLCInstance` / `restartMediaPlayer` imports。
- **行为**：勾选或取消勾选"不保存视频播放进度"都会立即弹重启对话框。

## 三.十三、v3.7.1.11 修复：重复音频轨大标题 / 播放列表补"其他应用打开" / 去掉 TV 自动检测 / TV 界面设置置灰（2026-10-07）
### A. 删除音频信息页重复的"音频轨"大标题
- **现象**：音频信息页出现两个"音频轨"字样（大标题 + 轨道列表项内小标题），用户要求删掉上面的大标题。
- **修复**：`info_activity.xml` 删除 `track_info_title` TextView 节点；`list` 顶部约束从 `track_info_title` 改为直接 `extra_icon`（marginTop 24dp 保持与文件大小行的间距）；`InfoActivity.kt` 同步删除 `binding.trackInfoTitle.visibility` 引用。页面现在：文件信息 → 小节"音频轨" → 歌词。
### B. 视频播放器播放列表三点菜单补"其他应用打开"
- **现象**：播放器内播放列表（多选/三点菜单）只有"添加到播放列表/收藏夹/移除/当前曲目后停止播放/分享"，缺"其他应用打开"。
- **修复**：`VideoPlayerActivity.kt` `onPopupMenu` flags 在非 content uri 分支补 `CTX_OPEN_WITH`；`ctxReceiver` 增加 `CTX_OPEN_WITH -> lifecycleScope.launch { openWith(...) }`；补充 `CTX_OPEN_WITH` 与 `openWith` imports。
### C. 去掉自动检测电视设备开启 TV 模式
- **修复**（3 处）：
  1. `AndroidDevices.kt`：`isAndroidTv = pm.hasSystemFeature("android.software.leanback")` → 恒 `false`（不再按 leanback 特性自动判定）；
  2. `AndroidDevices.kt`：`hasToForceTV()` 恒返回 `false`（不再按机型强制 TV UI）；
  3. `StartActivity.kt`：`showTvUi()` 迁移逻辑不再用 `isAndroidTv / 无触摸屏` 自动判断。
### D. 设置-界面"Android TV 界面"置灰禁用
- **修复**：`preferences_ui.xml` 的 `tv_ui` 开关加 `android:enabled="false"`（灰色不可点）；`tv_ui_summary` 四语改为"此版本不支持TV界面"；`StartActivity.showTvUi()` 恒返回 `false`（彻底写死，旧数据 `tv_ui=true` 也不会进入 TV UI）。
- 四语同步：en "This version does not support the TV interface" / 简繁 "此版本不支持TV界面 / 此版本不支援TV介面" / zh-rSG 复制简体。

## 三.十四、v3.7.1.12 最终版收尾：权限项彻底清理 + 两处默认值调整（2026-10-08）

### A. 设置-权限对话框彻底删除"仅有常规媒体权限"
- **现象**：v3.7.1.9 只删了首次引导页的"仅有常规媒体权限"，设置-权限对话框（`PermissionListDialog`）仍残留该项。
- **修复**：
  1. `res/layout/dialog_permissions.xml`：删除 `manage_media_perms_check` 单选行（"仅有常规媒体权限"）及 `manage_media_audio` / `manage_media_video` 两个图标；`manage_all_perms_check` 约束改直连 `no_access_check`；
  2. `PermissionListDialog.kt`：删除全部相关引用（radio 数组、选中逻辑、点击监听、图标设置、旧版本可见性 setGone），只剩"无访问权限 / 完整访问权限"两项；
  3. 无代码残留（仅保留无害的 strings 定义）。
### B. 音频-继续播放音频 → 默认"不要"
- `preferences_audio.xml`：`audio_confirm_resume` 默认值 `"0"`（总是）→ `"1"`（不要/从不）。相对原版 tag 的净变化为 0→1（中间版本曾设为 `"2"` 要求确认，最终定为 `"1"`）。
### C. 视频-匹配显示器帧率 → 回到原版默认（不勾选）
- `preferences_video.xml`：`video_match_frame_rate` 由中间版本的 `true` 回退为 `false`。
- 说明：**原版 3.7.1 默认即为 `false`**，本项相对原版净变化为 0，仅是把中间版本的改动撤销。


## 三.十五、v1.0.0 品牌改名与更新移除（2026-11-30）

### A. 全新品牌 VLCnext
- 根 `build.gradle`：`appId` → `com.ricklou.vlc`（全新包名，与官方版 `org.videolan.vlc` 互不冲突、可共存安装）；`versionName` → `'1.0.0'`（versionCode 不变）。
- `strings.xml`：`app_name` → `VLCnext`（主界面左上角、桌面图标名、任务卡同步）；`app_name_full` → `VLC for Android Next`（en / zh-rCN / zh-rTW / zh-rSG 四语同步）。
- `res/raw/authors.json`：作者列表末尾新增 `RickLou`（共 31 人），关于 → 作者页显示。
- `PlaybackService.kt`：媒体会话广播 `putExtra("package", ...)` → `com.ricklou.vlc`。

### B. 移除更新相关设置项并写死不更新
- `res/xml/preferences_adv.xml`：删除「安装每日构建版」（nightly_install）与「自动更新」（show_update）两个入口。
- `MainActivity.kt`：整块删除首次启动自动更新检查（AutoUpdate.clean / checkUpdate / UpdateDialog 弹窗），并清理相关 import —— 永不联网检查更新。
- `PreferencesAdvanced.kt`（手机版 + TV 版源码）：删除 nightly_install 点击分支及 AutoUpdate / UpdateDialog / NEW_INSTALL 相关 import。

### C. 默认设置调整（撤销中间版本改动）
- `preferences_video.xml`：`popup_force_legacy`（使用自定义画中画弹窗）由中间版本的 `true` 回退为 `false`（使用系统画中画）。
- 说明：**原版 3.7.1 默认即为 `false`**，本项相对原版净变化为 0。

## 四、备注## 四、备注
- 本修改版基于官方 **3.7.1 正式版** tag，不含 3.7.2 Beta 及后续测试版功能。
- 未修改 libvlc 原生库本身（使用官方预编译 AAR），声道切换通过 dlopen/dlsym 运行时桥接，无需本地编译 C 库。
- 均衡器 0.5 dB 步进等其余设置未做改动，保持 VLC 官方行为。
