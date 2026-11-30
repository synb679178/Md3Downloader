# MD3 文件下载器（Android · Compose Material 3）

一个基于 **Jetpack Compose + Material Design 3** 的 HTTP 文件下载 Demo，使用 OkHttp + 协程实现，支持多任务、进度/速度实时展示、暂停/继续（HTTP Range 断点续传）、取消、失败重试。

## 功能

- 粘贴 http/https 文件直链即可入队下载
- 多任务并发，列表实时刷新进度、已下载大小、实时速度
- 暂停保留 `.part` 临时文件，继续时按 Range 断点续传
- 取消并清理临时文件；失败可一键重试；完成后可从列表移除
- MD3 动态取色（Android 12+ 跟随系统配色），深浅色自适应
- 文件保存到应用私有下载目录：`getExternalFilesDir(DIRECTORY_DOWNLOADS)`，无需存储权限

## 技术栈

- Kotlin + Jetpack Compose（material3）
- OkHttp 4.12 + kotlinx-coroutines
- ViewModel + StateFlow，UI 状态驱动 Compose 重组
- minSdk 26 / targetSdk 34 / compileSdk 34

## 目录结构

```
app/src/main/java/com/md3/downloader/
├── MainActivity.kt                 # 入口，setContent 挂载主题与界面
├── download/
│   ├── DownloadModels.kt            # 任务状态机与不可变快照
│   └── DownloadManager.kt          # OkHttp 协程下载、续传、暂停/取消/重试/移除
└── ui/
    ├── DownloaderViewModel.kt       # 持有 DownloadManager，暴露任务流
    ├── DownloaderScreen.kt          # MD3 主界面 + 任务卡片 + 状态标签
    ├── Format.kt                    # 字节 / 速度 / 进度格式化
    └── theme/Theme.kt               # MD3 深浅色配色与动态取色
```

## 构建与运行

1. 安装 Android Studio（Ladyfish 或更新），用「Open」打开本目录 `Md3Downloader`。
2. 等待 Gradle Sync 完成（首次会下载 Gradle 8.9 与依赖）。
3. 连接真机或启动模拟器，点击 Run（▶️）安装调试。

命令行构建（已配置 Android SDK 环境后）：

```bash
./gradlew assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

> 说明：仓库未内置 `gradlew` 脚本与 `gradle-wrapper.jar`，用 Android Studio 打开会自动生成并补全 wrapper；若需纯命令行，可在装有 Gradle 8.9 的环境执行 `gradle wrapper --gradle-version 8.9` 生成。

## 云端自动打包（GitHub Actions，本机无需装 SDK）

仓库已附带 `.github/workflows/build.yml`：

1. 在 GitHub 新建仓库，把 `Md3Downloader` 目录内容（含 `.github/`）推到 `main` 或 `master` 分支。
2. 打开仓库 **Actions** 页面，推送后会自动触发 `Build Debug APK`；也可手动 `Run workflow`。
3. 构建完成后，在该次运行页面底部 **Artifacts** 里下载 `md3-downloader-debug-apk`（zip，内含 `app-debug.apk`，debug 签名可直接安装）。

> CI 使用 Gradle 8.9 + JDK 17 + Android SDK 34，不依赖本地 `gradlew`；产物保留 14 天。

## 关键实现说明

- **断点续传**：暂停只取消协程、不删 `.part`；继续时读取已下载字节数，请求头带 `Range: bytes=已下载-`。服务器返回 `206` 则追加写，返回 `200` 则从头覆盖。
- **进度回调**：IO 协程每 300ms 通过 `StateFlow` 更新一次下载量与速度，避免过度刷新。
- **线程模型**：下载全程在 `Dispatchers.IO`，UI 收集在主线程。
- **文件名推断**：优先解析 `Content-Disposition`，否则从 URL 末段提取并清洗非法字符。

## 后续可扩展

- 下载队列并发数限制、优先级
- 通知栏前台服务下载（应用退到后台继续下）
- 完成后媒体库扫描 / 打开文件
- 下载历史持久化（Room）
