# ✨ 梦想清单 - Flutter Todo App

一个美观、现代化的待办事项应用，使用 Flutter 开发，支持 Web、Android、iOS 多平台。

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-3.24.5-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.5.4-0175C2?logo=dart)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ 特性

- 🎨 **美观的 UI** - 渐变背景、柔和阴影、流畅动画
- 🎯 **直观操作** - 点击完成、滑动删除
- 🌈 **多彩设计** - 每个任务都有独特的颜色标识
- 📊 **进度追踪** - 实时显示完成进度
- 💫 **流畅动画** - 添加、完成、删除都有精美动画
- 🌐 **多平台支持** - Web、Android、iOS 三端通用

---

## 📱 截图

> 待办列表、添加任务、完成动画

---

## 🚀 快速开始

### 本地运行

#### 前置要求
- Flutter SDK 3.24.5 或更高版本
- Dart 3.5.4 或更高版本

#### 运行步骤

```bash
# 克隆项目
git clone https://github.com/你的用户名/hello_flutter_web.git
cd hello_flutter_web

# 获取依赖
flutter pub get

# 运行 Web 版本
flutter run -d chrome

# 运行 Android 版本（需要连接设备或模拟器）
flutter run -d android

# 运行 iOS 版本（仅 macOS）
flutter run -d ios
```

---

## 📦 打包发布

### 🌐 Web 版本

```bash
# 构建 Web 版本
flutter build web

# 输出目录：build/web/
# 可以直接部署到任何静态网站托管服务
```

部署选项：
- [GitHub Pages](https://pages.github.com/)
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [Firebase Hosting](https://firebase.google.com/docs/hosting)

### 🤖 Android 版本

#### 方式一：远程打包（推荐 ⭐）

我们已经配置好了 GitHub Actions 自动构建！

**只需 3 步：**

1. **推送代码到 GitHub**
   ```bash
   git add .
   git commit -m "🎉 首次提交"
   git push origin main
   ```

2. **等待自动构建**（约 3-5 分钟）
   - 访问仓库的 `Actions` 标签查看进度

3. **下载 APK**
   - 在 Actions 页面找到构建记录
   - 下载 `Artifacts` 中的 APK 文件

📖 **详细指南：** [BUILD_QUICK_START.md](./BUILD_QUICK_START.md)

#### 方式二：本地打包

```bash
# 构建 Debug APK
flutter build apk --debug

# 构建 Release APK
flutter build apk --release

# 构建拆分架构的 APK（更小）
flutter build apk --split-per-abi

# 构建 App Bundle（用于 Google Play）
flutter build appbundle
```

输出位置：
- APK: `build/app/outputs/flutter-apk/`
- App Bundle: `build/app/outputs/bundle/release/`

### 🍎 iOS 版本

```bash
# 构建 iOS 应用（需要 macOS + Xcode）
flutter build ios

# 或使用 Xcode 打开项目
open ios/Runner.xcworkspace
```

---

## 🛠️ 技术栈

- **框架**: Flutter 3.24.5
- **语言**: Dart 3.5.4
- **UI**: Material Design 3
- **状态管理**: StatefulWidget
- **动画**: TweenAnimationBuilder

---

## 📂 项目结构

```
hello_flutter_web/
├── lib/
│   └── main.dart              # 主应用代码
├── android/                   # Android 平台代码
├── ios/                       # iOS 平台代码
├── web/                       # Web 平台代码
├── .github/
│   └── workflows/
│       └── android-release.yml # GitHub Actions 配置
├── pubspec.yaml               # 项目配置
├── README.md                  # 项目说明
├── BUILD_QUICK_START.md       # 快速构建指南
└── ANDROID_BUILD.md           # Android 详细构建指南
```

---

## 🎯 功能说明

### 核心功能

1. **添加任务**
   - 在顶部输入框输入任务
   - 按回车或点击 ➕ 按钮添加

2. **完成任务**
   - 点击任务卡片切换完成状态
   - 完成的任务会显示删除线和变灰

3. **删除任务**
   - 向左滑动任务卡片
   - 松手后自动删除

4. **查看进度**
   - 右上角显示 `已完成/总数`
   - 实时更新

### UI 特性

- 🎨 渐变背景（紫色-蓝色-粉色）
- 🌈 8 种任务卡片颜色
- 💫 添加任务的缩放动画
- ✨ 完成状态的过渡动画
- 🗑️ 滑动删除的交互反馈

---

## 🔧 自定义配置

### 修改应用名称

编辑 `android/app/src/main/AndroidManifest.xml`：

```xml
<application
    android:label="你的应用名称"  <!-- 修改这里 -->
    android:icon="@mipmap/ic_launcher">
```

### 修改应用图标

替换 `android/app/src/main/res/mipmap-*/ic_launcher.png` 文件

或使用 [flutter_launcher_icons](https://pub.dev/packages/flutter_launcher_icons) 包：

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.13.1

flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icon/icon.png"
```

### 修改颜色主题

编辑 `lib/main.dart` 中的 `_colors` 数组：

```dart
final List<Color> _colors = [
  const Color(0xFFFF6B6B),  // 红色
  const Color(0xFF4ECDC4),  // 青色
  // 添加更多颜色...
];
```

---

## 🐛 问题排查

### 常见问题

**Q: 构建失败怎么办？**
- 检查 Flutter 版本：`flutter --version`
- 清理并重新获取依赖：`flutter clean && flutter pub get`
- 查看错误日志获取详细信息

**Q: APK 无法安装？**
- 确保 Android 版本 ≥ 5.0
- 启用"未知来源"安装
- 卸载旧版本后重新安装

**Q: Web 版本显示异常？**
- 清除浏览器缓存
- 使用 `flutter run -d chrome` 本地测试
- 确保使用现代浏览器（Chrome、Safari、Edge 等）

---

## 📚 相关资源

- [Flutter 官方文档](https://flutter.dev/docs)
- [Dart 语言指南](https://dart.dev/guides)
- [Material Design 3](https://m3.material.io/)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

MIT License

---

## 👨‍💻 作者

由 Flutter 爱好者开发 ❤️

---

## 🎉 致谢

感谢 Flutter 团队提供如此优秀的跨平台框架！

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给个 Star！⭐**

Made with ❤️ and Flutter

</div>
#hellow_flutter
