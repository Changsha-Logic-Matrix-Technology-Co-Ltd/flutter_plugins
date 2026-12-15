# Fork 说明

- 上游：[oddbit/flutter_facebook_app_events](https://github.com/oddbit/flutter_facebook_app_events) 0.31.0（pub.dev 发布包）
- 许可：Apache-2.0，见 LICENSE、NOTICE。本目录相对上游有修改。

## 改动

- 删除 `android/` 目录，`pubspec.yaml` 只声明 iOS 平台：Android 构建不再注册该插件，也不会引入 `com.facebook.android:facebook-android-sdk`。
- 删除 `example/`、`test/` 及仓库协作文档，`publish_to: none`。
- Dart API 与 iOS 原生代码未改动。

## 注意

- Android 上调用任何方法都会抛 `MissingPluginException`，调用方需按平台判断后再调用。

## 同步上游

1. 取上游新版本发布包，覆盖除 `android/`、`example/`、`test/` 以外的文件。
2. 重新删去 `pubspec.yaml` 中的 `android:` 平台声明并保留 `publish_to: none`。
3. 更新本文件的上游版本，打标签 `facebook_app_events-v<上游版本>+fork.1`。
