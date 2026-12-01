# 听界 Music — Android 本地音乐播放器工程

当前工程版本：0.2.0（开发版）

## 本次开发增量
- 收藏歌曲改为 SharedPreferences 持久保存，应用重启后仍保留
- 播放器加入上一首/下一首控制
- 播放结束后按随机模式或顺序播放下一曲
- 单曲循环开关保留
- 尝试绑定 Android 系统 Equalizer 音效效果；设备支持且歌曲播放时可调节频段
- 设置页新增睡眠定时：15/30/45/60/90 分钟及取消定时

## 当前已有
- Kotlin + Jetpack Compose 深色紫色 UI
- MediaStore 本地音乐扫描
- 首页、搜索、音乐库、设置页
- 本地播放、暂停、迷你播放器、展开播放页
- 收藏、随机、循环、上一首/下一首
- 均衡器控制面板（设备音效支持取决于硬件）
- 睡眠定时


## 尚未完成（开发路线）
- Media3 ExoPlayer + MediaSessionService 后台播放与锁屏/通知控制
- 完整播放队列、播放进度和拖动定位
- LRC 读取/歌词同步、翻译歌词接口
- Room/DataStore 数据层（歌单、播放记录、偏好设置）
- 在线音乐服务接口接入（需使用合法授权 API；部分服务需用户提供凭证）
- 封面艺术提取、主题个性化、缓存管理、完善错误处理
- Android Studio 编译测试、签名和 Release APK

## Build
使用 Android Studio 打开本文件夹，Gradle Sync 后构建 Debug APK。建议安装 Android SDK Platform 35。

- Application ID: `com.tingjie.music`
- Min Android: 8.0 / API 26
- Compile SDK: 35
- Version: 0.2.0 development

## 0.3.0 (Media3 playback groundwork)
- Playback is now hosted by `MusicPlaybackService`, an Android `MediaSessionService`, so the playback engine is no longer owned by the activity UI lifecycle.
- Switched foreground playback from `MediaPlayer` to Media3 `ExoPlayer` through a `MediaController` connection.
- Media metadata (title, artist, album) is supplied to Media3 for session/notification presentation.
- Repeat-one and shuffle are applied to the Media3 player; app UI follows player callbacks.
- Added media-playback foreground service declaration in the manifest.


## Build status
This source increment has not been compiled in this environment: Android SDK/Gradle are not available here. Open in Android Studio and run Gradle Sync/build to validate.

## 0.4.0 source additions
- PlaylistStore helper for local custom playlists (create/list/add/remove/delete).
- LrcParser helper for timestamped LRC lyric parsing.
- PlayerPreferenceStore helper for preferred quality and resume-position persistence.
- UI wiring, automatic LRC file discovery, resume seek integration, and stream-quality enforcement are still pending.

## 0.5.0 integration pass

- Integrated user-created playlist UI into the Library tab: create, delete, inspect, add songs, and remove songs.
- Added persisted playback-speed setting (0.5x–2.0x) and wired it to Media3 playback in the settings and full-player screens.
- Added persistent quality preference selection (data preference only; actual stream quality requires an online provider).
- Connected player seek bar to Media3 duration/current position and periodically saved per-song resume position.
- Version bumped to 0.5.0 / versionCode 5.

Build note: Android SDK/Gradle are not available in this environment. Kotlin source was checked for parser-level errors only; Android compilation and runtime behavior remain unverified.


## 0.6.0 development update
- Manual LRC import per track using Android document picker; lyric text is saved locally and can be reopened with that song.
- Synchronized lyric line follows playback position.
- Parser supports multiple timestamps on one line, fractional seconds, UTF-8 BOM, and ignores metadata-only/blank lines.
- This is a source update; build/install verification still requires Android SDK and Gradle.

## 0.7.0 更新
- 从 MediaStore 读取专辑 ID，并尝试显示设备内嵌专辑封面；缺失封面时使用图标占位。
- 首页歌曲列表、迷你播放器、全屏播放页共用封面组件。
- 全屏播放页歌词改为可滚动歌词段落，并按当前播放进度突出显示对应歌词行。
- 版本号更新为 0.7.0（versionCode 7）。

> 当前工作环境未配置 Android SDK/Gradle，因此本次完成源码更新和静态检查，尚未执行 Android 编译，也未生成 APK。

## 0.7.0 更新
- 从 MediaStore 读取专辑 ID，并尝试显示设备内嵌专辑封面；缺失封面时使用图标占位。
- 首页歌曲列表、迷你播放器、全屏播放页共用封面组件。
- 全屏播放页歌词改为可滚动歌词段落，并按当前播放进度突出显示对应歌词行。
- 版本号更新为 0.7.0（versionCode 7）。

> 当前工作环境未配置 Android SDK/Gradle，因此本次完成源码更新和静态检查，尚未执行 Android 编译，也未生成 APK。
