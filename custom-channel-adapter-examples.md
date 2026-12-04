# 使用示例

## 示例 1：用户提供单一 SDK 文档链接

**用户输入**：
> 请帮我为 XYZAds 创建一个 ToBid 适配器，SDK 文档在这里：https://doc.xyzads.com/android/integration

**处理流程**：

1. 使用 `WebFetch` 读取文档内容
2. 从文档中提取：
   - 初始化：`XYZAds.init(context, appId, options)`
   - 开屏：`XYZSplashAd(context, placementId)`，listener 有 `onLoadSuccess`、`onLoadFail`、`onShow`、`onClick`、`onClose`
   - 激励视频：`XYZRewardAd(context, placementId)`，listener 有 `onLoadSuccess`、`onShow`、`onReward`、`onClose`
3. 确认用户只需接入开屏和激励视频
4. 生成模块 `XyzAds/` 及以下文件：
   - `XyzAdapterProxy.java`
   - `XyzSplashAdAdapter.java`
   - `XyzRewardAdAdapter.java`
   - `build.gradle`
5. 更新 `settings.gradle`
6. 运行 `./gradlew :XyzAds:assembleRelease`
7. 输出测试检查清单

## 示例 2：用户未提供文档链接但提供了 API 信息

**用户输入**：
> 我要给 ABCNetwork 做适配，他们 SDK 初始化是 `ABCNetwork.init(context, appKey)`，激励视频是 `ABCRewardVideoAd`，接口有 load/show/isReady，回调有 onLoadSuccess/onLoadFail/onShow/onClick/onClose/onReward。

**处理流程**：

1. 直接使用用户提供的信息，无需 WebFetch
2. 若信息完整，直接生成代码
3. 若缺少必要信息（如 bidding 支持、原生广告字段等），通过 AskUserQuestion 确认

## 示例 3：文档需要登录无法访问

**用户输入**：
> 这是 DMENetwork 的适配文档：https://internal.dme.com/sdk-doc （需要登录）

**处理流程**：

1. WebFetch 返回失败或内容为空
2. 向用户说明无法访问文档
3. 请求用户提供以下信息之一：
   - 文档的公开镜像链接
   - 直接粘贴文档中初始化、各广告类型的 API 说明
   - 提供 SDK 的 AAR 及 javadoc

## 示例 4：用户要求接入全部广告类型

**用户输入**：
> PQRAds 支持开屏、Banner、激励视频、插屏、原生，文档在 https://doc.pqrads.com

**处理流程**：

1. 读取文档，按广告类型分类提取 API
2. 生成完整模块，含 5 个广告类型 + Proxy + Tools
3. 代码量较大时，分批次向用户展示：
   - 第一批：Proxy + build.gradle + settings.gradle
   - 第二批：开屏 + Banner
   - 第三批：激励视频 + 插屏
   - 第四批：原生广告
4. 每批生成后询问用户是否确认，再继续下一批

## 示例 5：编译失败排查

**场景**：用户报告 `./gradlew :NewChannel:assembleRelease` 编译失败

**处理流程**：

1. 请求用户提供完整的编译错误日志
2. 分析错误类型：
   - **类找不到**：检查 `AdNetworks/<channel>/` 下是否有 AAR，检查 `build.gradle` 依赖是否正确
   - **方法签名不匹配**：检查 SDK 版本与文档是否一致，可能需要反射或版本兼容处理
   - **WMCustom 接口不匹配**：检查 `baseOnToBidCustomAdapterVersion()` 返回值
   - **ProGuard/R8 混淆错误**：检查 `consumer-rules.pro` 是否需要保留 SDK 类
3. 修复后重新编译，直至通过
