# 🚀 快速开始：远程打包 Android APK

## ⚡ 最快的方式（3 步完成）

### 第 1 步：推送到 GitHub

```bash
# 初始化仓库（如果还没有的话）
git init
git add .
git commit -m "🎉 梦想清单应用首次提交"

# 在 GitHub 创建新仓库，然后执行：
git remote add origin https://github.com/你的用户名/你的仓库名.git
git branch -M main
git push -u origin main
```

### 第 2 步：等待自动构建

推送后，GitHub Actions 会自动开始构建！
- ⏱️ 大约需要 3-5 分钟
- 📊 可以在仓库的 `Actions` 标签查看进度

### 第 3 步：下载 APK

1. 打开 GitHub 仓库页面
2. 点击顶部的 `Actions` 标签
3. 点击最新的构建记录
4. 滚动到底部，在 `Artifacts` 区域下载：
   - `android-debug-apk` - 测试版本
   - `android-release-apk` - 正式版本

**🎉 完成！现在你有了可以安装的 APK 文件！**

---

## 📱 安装到手机

### Android 手机：
1. 将 APK 传到手机
2. 打开文件管理器，点击 APK
3. 允许"未知来源"安装
4. 点击安装

### 通过 ADB 安装（如果有数据线）：
```bash
adb install hello-flutter-release.apk
```

---

## 🎯 手动触发构建

不想等推送？可以手动触发：

1. 访问 GitHub 仓库
2. 点击 `Actions` 标签
3. 左侧选择 `🤖 Android Release Build`
4. 右侧点击 `Run workflow` 按钮
5. 点击绿色的 `Run workflow` 确认

---

## 💡 小贴士

### 修改应用信息

编辑 `android/app/src/main/AndroidManifest.xml`：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.hello_flutter_web">
    
    <application
        android:label="梦想清单"  <!-- 修改这里：应用名称 -->
        android:icon="@mipmap/ic_launcher">
        ...
    </application>
</manifest>
```

### 修改应用图标

替换以下文件夹中的图片：
- `android/app/src/main/res/mipmap-hdpi/ic_launcher.png`
- `android/app/src/main/res/mipmap-mdpi/ic_launcher.png`
- `android/app/src/main/res/mipmap-xhdpi/ic_launcher.png`
- `android/app/src/main/res/mipmap-xxhdpi/ic_launcher.png`
- `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`

或使用 [flutter_launcher_icons](https://pub.dev/packages/flutter_launcher_icons) 包自动生成。

### 减小 APK 大小

```bash
# 构建时拆分不同架构
flutter build apk --split-per-abi
```

这会生成 3 个 APK（arm64-v8a, armeabi-v7a, x86_64），每个大约小 30%！

---

## 🆘 遇到问题？

### 构建失败
- 查看 Actions 中的错误日志
- 检查 `pubspec.yaml` 是否有语法错误
- 确保所有依赖都能正常获取

### APK 无法安装
- 检查 Android 版本（最低支持 Android 5.0）
- 启用"未知来源"安装选项
- 卸载旧版本再安装

### 需要帮助
- 查看 [ANDROID_BUILD.md](./ANDROID_BUILD.md) 完整指南
- 查看 Flutter 官方文档

---

## 🎊 下一步

- ✅ 添加更多功能
- 🎨 自定义应用图标和启动画面
- 🔐 配置应用签名
- 📦 发布到 Google Play

详见 [ANDROID_BUILD.md](./ANDROID_BUILD.md) 获取更多信息！

