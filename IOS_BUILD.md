# iOS 构建配置说明

## 📱 iOS 自动构建配置

本项目已配置了两种iOS构建方式：

### 1. 🔧 基础构建（无需证书）
- **文件**: `.github/workflows/ios-release.yml`
- **功能**: 构建iOS应用但不进行代码签名
- **输出**: `.app` 文件（可用于测试）
- **触发**: 推送到 `main` 分支时自动触发

### 2. 🔐 签名构建（需要Apple Developer账号）
- **文件**: `.github/workflows/ios-signed.yml`
- **功能**: 构建并签名iOS应用，生成可安装的IPA文件
- **输出**: `.ipa` 文件（可安装到设备）
- **触发**: 手动触发或推送到 `main` 分支时

## 🚀 使用方法

### 基础构建（推荐用于测试）
1. 推送代码到 `main` 分支
2. 访问 GitHub Actions 页面
3. 下载构建产物

### 签名构建（需要配置证书）
如果您有Apple Developer账号，可以配置以下GitHub Secrets：

#### 必需的Secrets：
- `CERTIFICATE_P12`: 开发者证书的P12文件（Base64编码）
- `CERTIFICATE_PASSWORD`: P12文件的密码
- `BUNDLE_ID`: 应用的Bundle ID（如：com.yourcompany.helloflutter）

#### 可选的Secrets（用于App Store发布）：
- `APPSTORE_ISSUER_ID`: App Store Connect API密钥的Issuer ID
- `APPSTORE_API_KEY_ID`: App Store Connect API密钥的Key ID
- `APPSTORE_API_PRIVATE_KEY`: App Store Connect API密钥的私钥

## 📋 配置步骤

### 1. 获取开发者证书
1. 登录 [Apple Developer Portal](https://developer.apple.com)
2. 创建iOS开发证书
3. 导出为P12格式
4. 转换为Base64编码

### 2. 配置GitHub Secrets
1. 进入GitHub仓库的Settings
2. 点击 "Secrets and variables" > "Actions"
3. 添加上述必需的Secrets

### 3. 更新Bundle ID
在 `ios/Runner.xcodeproj` 中更新Bundle ID以匹配您的开发者账号。

## 📦 构建产物

### 基础构建输出：
- `hello-flutter-ios-debug-build`: Debug版本的应用文件
- `hello-flutter-ios-release-build`: Release版本的应用文件

### 签名构建输出：
- `hello-flutter-ios-debug-signed`: 签名的Debug IPA文件
- `hello-flutter-ios-release-signed`: 签名的Release IPA文件

## ⚠️ 注意事项

1. **证书有效期**: 开发者证书通常有效期为1年，需要定期更新
2. **设备限制**: 开发证书有设备数量限制（通常100台）
3. **Bundle ID**: 必须与Apple Developer账号中注册的Bundle ID一致
4. **Provisioning Profile**: 签名构建需要有效的Provisioning Profile

## 🔧 故障排除

### 常见问题：
1. **证书过期**: 更新GitHub Secrets中的证书
2. **Bundle ID不匹配**: 检查iOS项目配置
3. **构建失败**: 检查Flutter和Xcode版本兼容性

### 调试步骤：
1. 查看GitHub Actions日志
2. 检查证书和Provisioning Profile
3. 验证Bundle ID配置
4. 确认Flutter版本兼容性

## 📚 相关文档

- [Flutter iOS部署指南](https://docs.flutter.dev/deployment/ios)
- [Apple Developer文档](https://developer.apple.com/documentation/)
- [GitHub Actions文档](https://docs.github.com/en/actions)
