# AppSideload

[English](README.md) | [简体中文](README_CN.md)

AppSideload 使用 Xcode 生成 iOS 开发描述文件，可以修改未加密 IPA 的 Bundle ID 并重新签名，也可以在签名后将应用安装到设备上。

## 安装

在 macOS 上安装并打开 Xcode，登录 Apple 账户。AppSideload 使用 `/usr/bin/python3`。

### 使用 Homebrew 安装

```sh
brew install xiaozhuai/tap/appsideload
```

如果 Homebrew 提示需要信任，请先查看[配方](https://github.com/xiaozhuai/homebrew-tap/blob/master/Formula/appsideload.rb)，再确认信任。非交互安装时，可先运行 `brew trust --formula xiaozhuai/tap/appsideload`。

Homebrew 会自动安装依赖工具 `zsign` 和 `ios-deploy`。运行 `AppSideload --help` 检查安装结果。

### 从源码运行

克隆本仓库后，在项目目录中安装依赖并运行脚本。

```sh
brew install zsign ios-deploy
./AppSideload --help
```

从源码运行时，请将下方示例中的 `AppSideload` 替换为 `./AppSideload`。

## 使用方法

### 签名并安装 IPA

连接设备后运行以下命令。

```sh
AppSideload --ipa MyApp.ipa --install
```

按提示选择开发团队，再从本机描述文件中选择已有的 Bundle ID，或直接输入新的 Bundle ID。连接多台设备时，脚本会在签名前列出设备供你选择。只有一台时会自动选中。

脚本会保留原始 IPA，并在同一目录下生成 `MyApp-signed.ipa`。如果只想签名，省略 `--install` 即可。

### 指定 Bundle ID 和输出路径

```sh
AppSideload --ipa MyApp.ipa --id com.example.myapp --ipa-output signed.ipa
```

使用 `--team TEAM_ID` 和 `--device UDID` 可以跳过对应的选择步骤。默认使用系统的 `codesign` 和 macOS 钥匙串签名。要使用 `zsign` 签名，请添加 `--pkey developer.p12`。如果应用包含扩展，请使用默认的钥匙串签名方式。

### 保存描述文件

```sh
AppSideload --id com.example.myapp --provision-output MyApp.mobileprovision
```

省略 `--provision-output` 时，脚本会在退出时清理临时描述文件。已签名的 IPA 仍保留内嵌的描述文件。

使用 `--offline` 可仅使用本机签名资源，跳过开发者账户更新和设备注册。运行 `AppSideload --help` 查看全部选项。
