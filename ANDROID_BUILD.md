# 🤖 Android 远程打包指南

## 📋 方法一：使用 GitHub Actions（推荐 ⭐）

### ✅ 优点
- ✨ 完全免费
- 🚀 自动化构建
- ☁️ 无需本地环境
- 📦 自动保存 APK 文件
- 🔄 支持持续集成

### 📝 使用步骤

#### 1. 将项目推送到 GitHub

```bash
# 初始化 Git 仓库（如果还没有）
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit: 梦想清单 Flutter App"

# 在 GitHub 创建仓库后，关联远程仓库
git remote add origin https://github.com/你的用户名/hello_flutter_web.git

# 推送到 GitHub
git push -u origin main
```

#### 2. 触发构建

有两种方式触发构建：

**方式 A：自动触发**
- 每次推送代码到 `main` 或 `master` 分支
- 自动开始构建

**方式 B：手动触发**
1. 访问你的 GitHub 仓库
2. 点击顶部的 `Actions` 标签
3. 选择左侧的 `🤖 Android Release Build` 工作流
4. 点击右侧的 `Run workflow` 按钮
5. 点击绿色的 `Run workflow` 确认

#### 3. 下载 APK

1. 构建完成后（大约 3-5 分钟）
2. 在 Actions 页面找到对应的构建记录
3. 点击进入构建详情
4. 滚动到底部的 `Artifacts` 区域
5. 下载 `android-debug-apk` 或 `android-release-apk`

---

## 🎯 方法二：使用 Codemagic（更专业）

### ✅ 优点
- 🎨 可视化界面
- 📱 支持 iOS/Android 同时构建
- 🔐 自动签名和发布
- 📊 详细的构建日志
- 🎁 免费版：每月 500 分钟构建时间

### 📝 使用步骤

#### 1. 注册 Codemagic

1. 访问 [codemagic.io](https://codemagic.io)
2. 使用 GitHub 账号登录
3. 授权访问你的仓库

#### 2. 配置项目

1. 点击 `Add application`
2. 选择你的 Flutter 项目
3. 选择 `Flutter App` 类型
4. 点击 `Finish: Add application`

#### 3. 设置构建配置

1. 在项目设置中，选择 `Android` 平台
2. 设置构建配置：
   - Build mode: `Release`
   - Build type: `APK`
3. 保存配置

#### 4. 开始构建

1. 点击 `Start new build` 按钮
2. 选择分支
3. 点击 `Start new build` 确认
4. 等待构建完成（大约 5-10 分钟）
5. 下载生成的 APK 文件

---

## 🔑 方法三：使用 App Center（微软提供）

### ✅ 优点
- 🏢 企业级服务
- 📈 包含分析和崩溃报告
- 🔄 支持 OTA 更新
- 👥 团队协作功能
- 🎁 免费版可满足基本需求

### 📝 使用步骤

#### 1. 注册 App Center

1. 访问 [appcenter.ms](https://appcenter.ms)
2. 使用 GitHub/Microsoft 账号登录

#### 2. 创建应用

1. 点击 `Add new` → `Add new app`
2. 填写应用信息：
   - App name: `Hello Flutter Web`
   - OS: `Android`
   - Platform: `Java`
3. 点击 `Add new app`

#### 3. 配置构建

1. 点击左侧的 `Build` 菜单
2. 连接 GitHub 仓库
3. 选择分支
4. 配置构建脚本（使用 `appcenter-post-clone.sh`）

#### 4. 创建构建脚本

在项目根目录创建 `appcenter-post-clone.sh`：

```bash
#!/usr/bin/env bash
# 安装 Flutter
git clone https://github.com/flutter/flutter.git -b stable
export PATH=`pwd`/flutter/bin:$PATH

# 获取依赖
flutter pub get

# 构建 APK
flutter build apk --release
```

---

## 📱 APK 签名（生产环境推荐）

### 为什么需要签名？
- ✅ 可以发布到 Google Play
- 🔒 验证应用来源
- 🔐 防止应用被篡改

### 创建签名密钥

```bash
# 使用 keytool 创建密钥
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload

# 记住密码和别名！
```

### 配置 GitHub Secrets（用于 GitHub Actions）

1. 将 `upload-keystore.jks` 转换为 base64：
   ```bash
   base64 upload-keystore.jks > keystore.base64
   ```

2. 在 GitHub 仓库设置中添加 Secrets：
   - Settings → Secrets and variables → Actions
   - 添加以下 secrets：
     - `KEYSTORE_BASE64`: keystore.base64 的内容
     - `KEYSTORE_PASSWORD`: 密钥库密码
     - `KEY_ALIAS`: 密钥别名
     - `KEY_PASSWORD`: 密钥密码

3. 修改 `android/app/build.gradle`：

```gradle
// 在 android 块前添加
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    ...
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

---

## 🎯 比较三种方案

| 特性 | GitHub Actions | Codemagic | App Center |
|------|----------------|-----------|------------|
| 💰 价格 | 免费 | 免费 500min/月 | 免费基础版 |
| 🚀 构建速度 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 🎨 易用性 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 📱 多平台 | ✅ | ✅ | ✅ |
| 🔧 自定义性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 📊 分析功能 | ❌ | ✅ | ✅ |

---

## 🐛 常见问题

### Q1: 构建失败怎么办？
- 查看构建日志，找到错误信息
- 检查 Flutter 版本是否兼容
- 确保 `pubspec.yaml` 没有语法错误

### Q2: APK 太大怎么办？
```bash
# 使用拆分 APK
flutter build apk --split-per-abi

# 或构建 App Bundle（推荐用于 Google Play）
flutter build appbundle
```

### Q3: 如何测试 APK？
- 下载 APK 到 Android 手机
- 启用"未知来源"安装
- 或使用 Android 模拟器测试

### Q4: 如何发布到 Google Play？
1. 注册 Google Play 开发者账号（$25 一次性费用）
2. 使用签名的 App Bundle
3. 填写应用信息和截图
4. 提交审核

---

## 📚 相关资源

- [Flutter 官方文档](https://flutter.dev/docs)
- [Android 打包指南](https://flutter.dev/docs/deployment/android)
- [GitHub Actions 文档](https://docs.github.com/actions)
- [Codemagic 文档](https://docs.codemagic.io/flutter-configuration/flutter-projects/)

---

## 🎉 快速开始

**最简单的方式（推荐新手）：**

1. 推送代码到 GitHub
2. 等待 GitHub Actions 自动构建
3. 下载 APK 文件
4. 安装到手机测试

就这么简单！🚀

