# MobileDefender 🛡️

[English](#english) | [中文](#中文)

---

## 中文

MobileDefender 是一款专为 Android 终端设计的轻量级物理文件与应用安全扫描工具。本项目由一名 15 岁的独立开发者使用 Kotlin 语言自主开发，旨在深度审计手机中的潜在安全威胁与恶意行为特征。

### ✨ 核心功能
* **全盘物理扫描**：递归深度遍历手机外部存储（`/sdcard`），通过哈希指纹动态比对全球已知勒索、远控特征数据库。
* **应用行为审计**：深度扫描已安装应用的底层权限特征，精准识别具备“开机自启”且“全局悬浮窗覆盖”的潜在锁屏勒索软件行为。
* **白名单豁免机制**：内置针对常用知名社交与工具应用的合规白名单及主流开发者签名认证，大幅降低日常软件的误报率。
* **丝滑 UI 滚动查看**：扫描结果采用全新的 `ScrollView` 滚动架构，支持大量风险项结果的顺畅滑动阅览。

### 🚀 怎么下载与安装
1. 前往本仓库右侧的 **Releases** 页面。
2. 下载最新编译生成的 `app-debug.apk` 安装包到手机。
3. **重要提示**：
   * 本应用为本地调试版本（Debug），安装时如遇系统风险弹窗，请选择 **“仍然安装”**。
   * 打开应用后，请务必手动授予 **“所有文件管理权限”**（`MANAGE_EXTERNAL_STORAGE`），否则全盘深度物理文件扫描功能将因缺少系统权限而无法工作。

### 🛠️ 开发环境
* **IDE**: CodeAssist (Android 移动端开发环境)
* **语言**: Kotlin
* **最低支持版本**: Android 9.0 (API 28) 以上

---

## English

MobileDefender is a lightweight security scanner engineered for Android terminals, designed to inspect physical files and application behaviors. Developed independently by a 15-year-old developer using Kotlin, this project aims to audit potential security threats and malicious characteristics deep within the system.

### ✨ Key Features
* **Full Storage Physical Scan**: Recursively traverses the external storage (`/sdcard`) to dynamically match file hashes against a global signature database of known ransomware and trojans.
* **App Behavior Auditing**: Scans permissions of installed packages to detect suspicious patterns, such as combining `RECEIVE_BOOT_COMPLETED` and `SYSTEM_ALERT_WINDOW` (potential indicators of screen-locking ransomware).
* **Smart Whitelisting**: Integrates built-in package exemptions for popular social and utility apps to significantly eliminate false positives for daily-use software.
* **Smooth Scrollable UI**: Built with a modern `ScrollView` layout, allowing users to scroll smoothly through dense security scan results.

### 🚀 How to Download & Install
1. Navigate to the **Releases** section on the right side of this repository.
2. Download the latest compiled `app-debug.apk` onto your Android device.
3. **Crucial Notice**:
   * As this is a locally built Debug APK, please bypass any system warnings by clicking **"Install Anyway"**.
   * Upon launching the application, you must manually grant the **"All Files Access Permission"** (`MANAGE_EXTERNAL_STORAGE`). Otherwise, the deep recurring file scanning engine will fail due to lack of standard system clearance.

### 🛠️ Development Environment
* **IDE**: CodeAssist (On-device Android IDE)
* **Language**: Kotlin
* **Min SDK**: Android 9.0 (API 28) or higher
* 用于测试