# Fork 说明

- 上游：[aboutyou/dart_packages](https://github.com/aboutyou/dart_packages/tree/master/packages/sign_in_with_apple) sign_in_with_apple 8.2.0（pub.dev 发布包）
- 许可：MIT，见 LICENSE。

## 改动

- 删除 `android/` 目录，`pubspec.yaml` 不再声明 Android 平台：Android 构建不再注册该插件及其网页登录 Activity、`androidx.browser` 依赖。iOS、macOS、Web 不变。
- 删除 `example/`、`test/`，`publish_to: none`。
- Dart API 与 Darwin 原生代码未改动。

## 注意

- Android 上调用 `SignInWithApple` 的方法会抛 `MissingPluginException`，调用方需只在 Apple 平台提供 Apple 登录入口。

## 同步上游

1. 取上游新版本发布包，覆盖除 `android/`、`example/`、`test/` 以外的文件。
2. 重新删去 `pubspec.yaml` 中的 `android:` 平台声明并保留 `publish_to: none`。
3. 更新本文件的上游版本，打标签 `sign_in_with_apple-v<上游版本>+fork.1`。
