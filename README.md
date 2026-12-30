# AppSideload

[English](README.md) | [简体中文](README_CN.md)

Generate an iOS development provisioning profile with Xcode, re-sign an unencrypted IPA with a new bundle ID, and optionally install it on a device.

## Installation

Install Xcode on macOS, open it, and sign in to your Apple account. AppSideload uses `/usr/bin/python3`.

### Homebrew

```sh
brew install xiaozhuai/tap/appsideload
```

If Homebrew asks for trust, review the [formula](https://github.com/xiaozhuai/homebrew-tap/blob/master/Formula/appsideload.rb) and approve it. For non-interactive installs, run `brew trust --formula xiaozhuai/tap/appsideload` first.

Homebrew installs `zsign` and `ios-deploy` as dependencies. Run `AppSideload --help` to check the installation.

### From source

Clone this repository, install the tools, and run the script from the project directory.

```sh
brew install zsign ios-deploy
./AppSideload --help
```

When running from source, use `./AppSideload` in the examples below.

## Usage

### Sign and install an IPA

Connect your device and run

```sh
AppSideload --ipa MyApp.ipa --install
```

Choose a team if prompted, then select a bundle ID from local profiles or enter a new one. If several devices are connected, choose one before signing. A single device is selected automatically.

The original IPA stays intact. The signed copy is saved as `MyApp-signed.ipa` beside it. Omit `--install` to sign without installing.

### Specify the bundle ID and output path

```sh
AppSideload --ipa MyApp.ipa --id com.example.myapp --ipa-output signed.ipa
```

Use `--team TEAM_ID` and `--device UDID` to skip the corresponding prompts. AppSideload uses `codesign` and your macOS keychain by default. To sign with `zsign`, add `--pkey developer.p12`. For apps with extensions, use the default keychain signing method.

### Save a provisioning profile

```sh
AppSideload --id com.example.myapp --provision-output MyApp.mobileprovision
```

Without `--provision-output`, AppSideload removes the temporary profile on exit. The signed IPA still contains its embedded profile.

Use `--offline` to rely on local signing assets without updating your developer account or registering devices. Run `AppSideload --help` for all options.
