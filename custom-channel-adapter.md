
# 自定义渠道 Adapter 开发

## 概述

本专题指导在 ToBid Android SDK 集成中，为第三方广告网络实现自定义渠道 Adapter。适用于渠道尚无可用官方适配器、需要定制渠道行为，或需核对 Bidding 与广告回调映射的场景。

整体流程：
1. 读取并分析 SDK 文档
2. 提取初始化、广告加载、展示、回调等关键 API
3. 创建 Gradle 模块并生成 Java 适配器代码
4. 编译验证
5. 输出测试指引

## 工作流

### Phase 1: 文档分析

用户请求创建或修改自定义渠道适配器时，通常会提供一个或多个第三方 SDK 文档链接。按以下步骤处理：

1. **使用 WebFetch 读取文档**
   - 若用户提供了 URL，通过 WebFetch 获取文档内容
   - 若用户粘贴了文档文本，直接分析文本
   - 若文档需要登录或 WebFetch 失败，告知用户并请求关键 API 信息

2. **提取关键信息清单**

   从文档中提取以下结构化信息，整理为笔记：

   | 类别 | 需要提取的内容 |
   |------|----------------|
   | 初始化 | SDK 初始化类名、方法签名、必填参数（appId/appKey 等）、初始化回调接口 |
   | 版本号 | 获取 SDK 版本的方法 |
   | 隐私合规 | GDPR / CCPA / 个性化广告开关的 API |
   | Bidding | 是否支持 bidding、获取 token 的方法、Client Bidding 价格获取方式、竞胜/竞败通知接口 |
   | 开屏 | 请求类、加载方法、展示方法、就绪判断、回调接口（加载成功/失败、展示、点击、关闭、跳过） |
   | Banner | 请求类、加载方法、获取 View 方法、回调接口（展示、点击、关闭） |
   | 激励视频 | 请求类、加载方法、展示方法、就绪判断、回调接口（加载成功/失败、展示、点击、关闭、播放完成、奖励、跳过） |
   | 插屏 | 请求类、加载方法、展示方法、就绪判断、回调接口 |
   | 原生 | 请求类、加载方法、返回广告数据对象、广告数据字段（title/desc/icon/image/cta/video）、回调接口 |

3. **缺失信息确认**
   - 若文档中缺少上述某类信息，使用 AskUserQuestion 向用户确认该广告类型是否需要接入
   - 若 SDK 不支持某广告类型，在后续代码生成中跳过

### Phase 2: API 映射设计

基于提取的信息，设计三方 SDK API 到 ToBid `WMCustom` 接口的映射：

| ToBid 接口 | 三方 SDK 对应 API | 备注 |
|------------|-------------------|------|
| `WMCustomAdapterProxy.initializeADN()` | 三方 SDK 初始化方法 | 需调用 `callInitBefore()` 和 `callInitSuccess()`/`callInitFail()` |
| `WMCustomAdapterProxy.getNetworkSdkVersion()` | 三方 SDK 版本号方法 | 直接代理返回 |
| `WMCustomAdapterProxy.getBiddingToken()` | 三方 bidding token 方法 | Server Bidding 时实现 |
| `WMCustomXxxAdapter.loadAd()` | 三方广告加载方法 | 需处理三种 bidding 类型分支 |
| `WMCustomXxxAdapter.showAd()` | 三方广告展示方法 | 需在展示前设置竞胜价格（C2S） |
| `WMCustomXxxAdapter.isReady()` | 三方广告就绪判断 | 通常直接代理 `isReady()` 或 `isLoaded()` |
| `WMCustomXxxAdapter.destroyAd()` | 三方广告销毁方法 | 必须释放资源并置空引用 |
| `WMCustomXxxAdapter.notifyBiddingResult()` | 三方 win/loss 通知 | 通过 `castBiddingInfo` 构造回传信息 |
| 回调映射 | 三方 Listener 各方法 | 详见 [custom-channel-adapter-reference.md](custom-channel-adapter-reference.md) 中各广告类型的回调映射表 |

### Phase 3: 代码生成

#### 3.1 模块创建

在项目根目录创建模块：

```
<ChannelName>/
├── build.gradle
├── src/main/java/com/windmill/<channel>/
│   ├── <Ch>AdapterProxy.java
│   ├── <Ch>SplashAdAdapter.java      # 如需开屏
│   ├── <Ch>BannerAdAdapter.java      # 如需 Banner
│   ├── <Ch>RewardAdAdapter.java      # 如需激励视频
│   ├── <Ch>InterstitialAdapter.java  # 如需插屏
│   ├── <Ch>NativeAdAdapter.java      # 如需原生
│   └── <Ch>AdapterTools.java         # 可选辅助类
```

**命名规范**：
- 渠道名首字母大写，作为模块名（如 `Pangle`、`Baidu`）
- Java 类名为渠道前缀 + 广告类型 + Adapter（如 `PangleRewardAdAdapter`）
- 包名为 `com.windmill.<channel>`（channel 全小写）

#### 3.2 build.gradle 模板

```gradle
project.version = '1.0.0'
apply from: '../shared-build-cn.gradle'

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    compileOnly project(path: ':windmill-sdk')
    compileOnly project(path: ':common')
    compileOnly project(path: ':logger')

    if (project.hasProperty('buildVersion')) {
        compileOnly fileTree(include: ['*.aar'], dir: "../AdNetworks/${project.name.toLowerCase()}")
    } else {
        api fileTree(include: ['*.aar'], dir: "../AdNetworks/${project.name.toLowerCase()}")
    }
}
```

**重要**：将渠道 SDK 的 AAR 文件放入 `AdNetworks/<channel-name>/` 目录。

#### 3.3 代码生成原则

生成代码时遵循以下原则：

1. **Proxy 类**（继承 `WMCustomAdapterProxy`）
   - 必须实现 `initializeADN`、`getNetworkSdkVersion`、`baseOnToBidCustomAdapterVersion`、`notifyPrivacyStatusChange`
   - 若支持 Server Bidding，实现 `getBiddingToken`
   - 提供 `castBiddingInfo` 静态工具方法供各广告类型共用
   - 初始化时通过 `callInitBefore()` 通知 ToBid，成功后 `callInitSuccess()`，失败后 `callInitFail(code, msg)`

2. **广告类型适配器**
   - 每个广告类型独立一个类，继承对应的 `WMCustomXxxAdapter`
   - `loadAd()` 中必须区分三种 bidding 类型：`AD_TYPE_NORMAL`、`AD_TYPE_SERVER_BIDING`、`AD_TYPE_CLIENT_BIDING`
   - `AD_TYPE_CLIENT_BIDING` 时：设置底价 -> 加载 -> 预加载成功回调中 `callLoadBiddingSuccess(BidPrice)` -> 加载成功 `callLoadSuccess()`
   - `AD_TYPE_SERVER_BIDING` 时：使用 `getHbResponseStr()` 作为加载参数
   - `showAd()` 中 C2S 场景需读取 `serverExtra.get(WMConstants.E_CPM)` 设置竞胜价格
   - `notifyBiddingResult()` 中使用 `WMBidUtil.getBidInfoToOut()` 和 `WMBidUtil.getBidInfoWithChannel()` 构造回传信息

3. **回调映射**
   - 将三方 SDK 的 Listener 回调精确映射到 ToBid 的 `callXxx()` 方法
   - 加载成功/失败只能调用一次
   - 展示、点击、关闭等回调需在展示后触发

4. **异常处理**
   - 所有 `loadAd` 和 `showAd` 方法必须用 try-catch 包裹
   - 异常时调用 `callLoadFail(...)` 或对应的展示错误回调
   - 错误码使用 `WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode()` 或渠道自身错误码

各广告类型详细代码模板参见 [custom-channel-adapter-reference.md](custom-channel-adapter-reference.md)；典型输入场景见 [custom-channel-adapter-examples.md](custom-channel-adapter-examples.md)。

### Phase 4: 编译验证

1. 在根目录 `settings.gradle` 中添加 `include ':<ChannelName>'`
2. 运行 `./gradlew :<ChannelName>:assembleRelease`
3. 检查编译产物是否生成在 `build/outputs/aar/` 下
4. 检查产物是否自动复制到 `adapterLibs/` 和 `AdNetworks/<channel-name>/`

### Phase 5: 测试指引

编译通过后，生成测试检查清单：

1. **初始化测试**
   - [ ] 启动 App，确认 `initializeADN` 被调用
   - [ ] 确认 `callInitSuccess()` 回调触发
   - [ ] 检查 `getNetworkSdkVersion()` 返回非空版本号

2. **广告加载测试（每种广告类型）**
   - [ ] 普通广告加载成功，回调正常
   - [ ] Client Bidding 广告加载成功，先触发 bidding 成功再触发加载成功
   - [ ] Server Bidding 广告加载成功
   - [ ] 加载失败时正确回调 `callLoadFail`

3. **广告展示测试**
   - [ ] 展示成功，各展示回调（show/click/close 等）正常触发
   - [ ] 未就绪时调用展示，触发对应错误回调

4. **Bidding 测试（如支持）**
   - [ ] `getBiddingToken()` 返回有效 token
   - [ ] Client Bidding 返回正确价格
   - [ ] `notifyBiddingResult` win/loss 正常回传到渠道 SDK

5. **销毁测试**
   - [ ] `destroyAd()` 后再次加载正常
   - [ ] 无内存泄漏（重复加载/展示/销毁）

## 输出规范

完成代码生成后，向用户呈现：
1. 生成的文件列表及路径
2. 各文件的核心逻辑说明
3. 编译命令及预期结果
4. 测试检查清单

## 关键注意事项

1. `callLoadSuccess()` / `callLoadFail()` 只能调用一次，禁止重复回调
2. 所有自定义 adapter 方法均在主线程调用，禁止进行耗时操作
3. `loadAd` 之前确保 `WMCustomAdapterProxy` 已完成初始化并成功回调 `callInitSuccess()`
4. 及时更新 `baseOnToBidCustomAdapterVersion()` 返回的版本号（当前为 `WMConstants.TO_BID_CUSTOM_ADAPTER_VERSION_2`）
5. Banner 需要禁用渠道自身的轮播（ToBid 已处理轮播逻辑）
6. 自定义 Adapter 支持频次控制、广告间隔、AB 测试；不支持 show 时预加载、Service bidding、多阶底价
7. 回调顺序：加载回调 -> 展示回调 -> 点击/关闭回调
8. `getChannelObject()` 返回渠道广告对象，供上层统计或调试使用
9. `getSaasChannelInfo()` 返回渠道 SaaS 扩展信息，需在广告加载成功后提供
10. Client Bidding 广告加载时，先在预加载成功回调中调用 `callLoadBiddingSuccess(BidPrice)`，再在最终加载成功回调中调用 `callLoadSuccess()`
11. 若渠道 SDK 需要 `AndroidManifest.xml` 声明 Activity 或 Permission，在模块 `src/main/AndroidManifest.xml` 中配置
