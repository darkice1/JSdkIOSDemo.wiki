## CocoaPoads

可通过 [CocoaPods](https://cocoapods.org) 安装，只需在 `Podfile` 文件添加以下命令

```ruby
pod 'JyAdFramework'
```

然后在工程文件夹执行:
```ruby
pod install --repo-update
```

### 手动安装

1. 手动下载SDK，导入工程。
2. 设置 `Build Settings` 中的 `OtherLinker Flags` 为 `-ObjC`。

## Https

SDK中使用了Http请求需要设置 `info.plist` 文件 `App Transport Security Settings` 。

1. 普通广告需要设置 `Allow Arbitrary Loads in Web Content` 为 `Yes`，允许 Web 使用Http。
2. 自渲染广告，需要设置 `Allow Arbitrary Loads` 为 `Yes` 。