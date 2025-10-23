# 🔐 Android 应用签名指南

## 📋 为什么需要签名？

- ✅ 发布到 Google Play Store 必需
- 🔒 验证应用开发者身份
- 🛡️ 防止应用被篡改
- 🔄 支持应用更新

> **注意：** 如果只是测试使用，可以跳过签名步骤，使用 debug 版本即可。

---

## 🔑 方式一：本地签名（推荐新手）

### 第 1 步：生成密钥库

```bash
# 在项目目录外创建密钥库（避免误提交）
cd ~

# 使用 keytool 生成密钥
keytool -genkey -v -keystore upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload

# 按提示输入信息：
# - 密钥库密码（记住它！）
# - 姓名
# - 组织单位
# - 组织名称
# - 城市
# - 省份
# - 国家代码（CN 表示中国）
# - 密钥密码（可以与密钥库密码相同）
```

### 第 2 步：创建配置文件

在项目的 `android` 目录下创建 `key.properties` 文件：

```bash
cd /Users/chengjuanjuan/bsk-admin/hello_flutter_web/android
nano key.properties
```

内容如下（替换为你的实际信息）：

```properties
storePassword=你的密钥库密码
keyPassword=你的密钥密码
keyAlias=upload
storeFile=/Users/你的用户名/upload-keystore.jks
```

**⚠️ 重要：** 将 `key.properties` 添加到 `.gitignore`，避免泄露密码！

```bash
# 编辑 android/.gitignore
echo "key.properties" >> android/.gitignore
```

### 第 3 步：配置 build.gradle

编辑 `android/app/build.gradle`，在 `android {` 之前添加：

```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    ...
```

在 `android {` 块内添加签名配置：

```gradle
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
            // 可选：启用代码混淆
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### 第 4 步：构建签名的 APK

```bash
# 构建签名的 Release APK
flutter build apk --release

# 或构建 App Bundle（推荐用于 Google Play）
flutter build appbundle --release
```

输出位置：
- APK: `build/app/outputs/flutter-apk/app-release.apk`
- AAB: `build/app/outputs/bundle/release/app-release.aab`

---

## 🤖 方式二：GitHub Actions 远程签名

如果你使用 GitHub Actions 构建，需要配置 GitHub Secrets。

### 第 1 步：准备密钥文件

```bash
# 将密钥库转换为 base64
base64 -i ~/upload-keystore.jks -o keystore.base64

# 复制 keystore.base64 的内容
cat keystore.base64
```

### 第 2 步：配置 GitHub Secrets

1. 访问 GitHub 仓库
2. 进入 `Settings` → `Secrets and variables` → `Actions`
3. 点击 `New repository secret`
4. 添加以下 secrets：

| Name | Value |
|------|-------|
| `KEYSTORE_BASE64` | keystore.base64 的内容 |
| `KEYSTORE_PASSWORD` | 密钥库密码 |
| `KEY_ALIAS` | upload |
| `KEY_PASSWORD` | 密钥密码 |

### 第 3 步：更新 GitHub Actions 工作流

编辑 `.github/workflows/android-release.yml`，在构建 APK 之前添加：

```yaml
      # 解码密钥库
      - name: 🔐 配置签名密钥
        run: |
          echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 --decode > android/app/keystore.jks
          echo "storePassword=${{ secrets.KEYSTORE_PASSWORD }}" > android/key.properties
          echo "keyPassword=${{ secrets.KEY_PASSWORD }}" >> android/key.properties
          echo "keyAlias=${{ secrets.KEY_ALIAS }}" >> android/key.properties
          echo "storeFile=keystore.jks" >> android/key.properties
```

修改构建步骤，移除 `--debug`：

```yaml
      - name: 🔨 构建已签名的 APK
        run: flutter build apk --release
```

---

## 🌐 方式三：使用 Codemagic 签名

### 在 Codemagic 配置签名

1. 登录 [Codemagic](https://codemagic.io)
2. 选择你的项目
3. 进入 `Code signing identities`
4. 上传 `upload-keystore.jks`
5. 填写密钥信息：
   - Keystore password
   - Key alias
   - Key password
6. 保存配置

Codemagic 会自动使用这个密钥签名你的应用。

---

## 📦 发布到 Google Play

### 准备工作

1. **注册开发者账号**
   - 访问 [Google Play Console](https://play.google.com/console)
   - 支付 $25 一次性注册费

2. **准备应用资源**
   - 应用图标（512x512 PNG）
   - 功能图片（1024x500）
   - 至少 2 张截图
   - 应用描述
   - 隐私政策（必需）

### 上传应用

1. **创建应用**
   - 在 Play Console 点击 `Create app`
   - 填写应用信息

2. **上传 App Bundle**
   ```bash
   flutter build appbundle --release
   ```
   
   上传 `build/app/outputs/bundle/release/app-release.aab`

3. **设置定价和分发**
   - 选择免费或付费
   - 选择发布国家/地区

4. **提交审核**
   - 完成所有必填项
   - 提交审核（通常 1-3 天）

---

## 🔒 安全最佳实践

### ✅ 应该做的

1. **妥善保管密钥**
   - 备份密钥库到安全位置
   - 记录密码（使用密码管理器）
   - 不要与他人分享

2. **使用 .gitignore**
   ```gitignore
   # Android 签名文件
   *.jks
   *.keystore
   key.properties
   ```

3. **定期备份**
   - 将密钥库备份到云存储（加密）
   - 或保存到安全的离线位置

### ❌ 不应该做的

1. ❌ 将密钥库提交到 Git
2. ❌ 在公开渠道分享密钥信息
3. ❌ 使用弱密码
4. ❌ 丢失密钥（无法恢复！）

---

## 🆘 常见问题

### Q1: 忘记密钥密码怎么办？

**无法恢复！** 你需要：
1. 生成新的密钥
2. 发布为新应用
3. 或联系 Google Play 支持（可能需要重新上架）

**预防措施：**
- 使用密码管理器
- 保存密码到多个安全位置

### Q2: 密钥库文件丢失怎么办？

**无法恢复！** 影响：
- 无法更新现有应用
- 必须发布为新应用
- 用户需要卸载重装

**预防措施：**
- 定期备份到云存储
- 保存多个副本

### Q3: 如何验证 APK 已签名？

```bash
# 使用 jarsigner 验证
jarsigner -verify -verbose -certs app-release.apk

# 使用 apksigner（推荐）
apksigner verify --print-certs app-release.apk
```

### Q4: Debug 和 Release 版本的区别？

| 特性 | Debug | Release |
|------|-------|---------|
| 签名 | 自动（debug keystore） | 需要手动配置 |
| 性能 | 较慢（包含调试信息） | 优化后（更快） |
| 大小 | 较大 | 较小 |
| 用途 | 开发测试 | 正式发布 |

---

## 📚 相关资源

- [Android 应用签名官方文档](https://developer.android.com/studio/publish/app-signing)
- [Flutter 部署指南](https://flutter.dev/docs/deployment/android)
- [Google Play 发布流程](https://support.google.com/googleplay/android-developer)

---

## 🎯 快速检查清单

构建发布版本前检查：

- [ ] 已生成密钥库
- [ ] 已创建 `key.properties` 文件
- [ ] 已添加到 `.gitignore`
- [ ] 已配置 `build.gradle`
- [ ] 已备份密钥库
- [ ] 已记录密码
- [ ] 已测试构建

---

**🔐 记住：密钥是你应用的身份证，丢失后无法找回！**

