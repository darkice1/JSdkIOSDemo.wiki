# SDK使用文档

1. 导入SDK

```objective-c
#import <JyAdFramework/JyAdFramework.h>
```

2. 初始化广告：

```objective-c
 JyAdManager *adManager = [[JyAdManager alloc] initWithAdType:self.adType adPlaceID:placeID adWidth:adWidth adheight:adHeight delegate:self showView:self.view showRect:elf.view .bounds closebtn:YES];
```

3. 加载广告：

```objective-c
[adManager loadAd];
```

4. 在代理中接收广告状态：

```objective-c
/// 广告加载成功
/// @param manager 广告管理器
- (void)jyAdManagerOnAdReceive:(JyAdManager *)manager {
  // 显示广告
  [manager showAd];
}

/// 广告加载失败
/// @param manager 广告管理器
/// @param error 错误信息
- (void)jyAdManager:(JyAdManager *)manager onAdError:(NSError *) error {
  
}

/// 广告开始展示
/// @param manager 广告管理器
- (void)jyAdManagerOnAdExposure:(JyAdManager *)manager {
  
}

/// 广告被点击
/// @param manager 广告管理器
- (void)jyAdManagerOnAdClicked:(JyAdManager *)manager {
  
}

/// 广告被关闭
/// @param manager 广告管理器
- (void)jyAdManagerOnAdClosed:(JyAdManager *)manager {
  
}
```

5. 广告加载成功后显示广告：

```objc
[manager showAd];
```