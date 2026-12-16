# flutter_plugins

公司各 App 共用的 Flutter 插件修改版合集。每个包基于上游某一发布版本，按需裁剪或修补，包名保持不变，App 引用处无需改动 Dart 代码。

| 包 | 上游 | 改动 |
|---|---|---|
| [appsflyer_sdk](packages/appsflyer_sdk) | 7.0.2+2-rc1（MIT） | 去掉 iOS 端，iOS 包不再引入 AppsFlyer SDK |
| [facebook_app_events](packages/facebook_app_events) | 0.31.0（Apache-2.0） | 去掉 Android 端，Android 包不再引入 Meta SDK |
| [sign_in_with_apple](packages/sign_in_with_apple) | 8.2.0（MIT） | 去掉 Android 端，Android 包不再引入网页登录模块 |
| [alice_lightweight](packages/alice_lightweight) | 组织内 alice_lightweight v3.11.0（基于 pub.dev 3.10.0，Apache-2.0） | 原样迁入，依赖升级见 FORK.md；原仓库保留 |

## 引用方式

按包打标签 `<包名>-v<pubspec 版本>+fork.<n>`，App 锁定标签：

```yaml
dependencies:
  facebook_app_events:
    git:
      url: https://github.com/Changsha-Logic-Matrix-Technology-Co-Ltd/flutter_plugins.git
      path: packages/facebook_app_events
      ref: facebook_app_events-v0.31.0+fork.1
```

## 维护约定

- 每个包的 `FORK.md` 记录上游来源、改动点与同步方法；改动后递增 `+fork.<n>` 并打新标签，不移动已有标签。
- 保留上游 LICENSE / NOTICE；Apache-2.0 的包在 `FORK.md` 中注明已修改。
- 不放任何业务配置或密钥（如 Meta 应用 ID），这些留在各 App 内。
