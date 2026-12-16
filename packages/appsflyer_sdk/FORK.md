# Fork 说明

- 上游：[AppsFlyerSDK/flutter_appsflyer_sdk](https://github.com/AppsFlyerSDK/flutter_appsflyer_sdk) 7.0.2+2-rc1（pub.dev 发布包）
- 许可：MIT，见 LICENSE。本目录相对上游有修改。

## 改动

- 删除 `ios/` 目录，`pubspec.yaml` 只声明 Android 平台：iOS 构建不再注册该插件，也不会引入 `AppsFlyerFramework`、`AppsFlyerRPC` 及其隐私清单。
- 删除 `example/`、`test/`、`doc/`、`assets/`，dev_dependencies 去掉仅测试使用的 `test`、`mockito`，`publish_to: none`。
- Dart API 与 Android 原生代码未改动。

## 注意

- iOS 上调用任何方法都会抛 `MissingPluginException`，调用方需按平台判断后再调用。

## 同步上游

1. 取上游新版本发布包，覆盖除 `ios/`、`example/`、`test/`、`doc/`、`assets/` 以外的文件。
2. 重新删去 `pubspec.yaml` 中的 `ios:` 平台声明并保留 `publish_to: none`。
3. 更新本文件的上游版本，打标签 `appsflyer_sdk-v<上游版本>+fork.1`。
