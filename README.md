# ToBid Android SDK Integration

面向 Android 接入方的 ToBid（WindMill）聚合广告 SDK Skill，覆盖 SDK 配置、初始化、广告样式、隐私合规、错误排查和版本迁移。

## Skill 信息

- 显示名称：ToBid Android SDK Integration
- SkillHub 标识：`ToBid-Android-SDK-Integration`
- Skill 版本：1.1.2
- 入口文件：[SKILL.md](SKILL.md)

## 内容模块

- 集成配置与初始化：依赖、Manifest、混淆、`init()` / `start()` 流程
- 广告样式：开屏、激励视频、插屏、Banner、原生信息流
- 原转自定义模板：原生自渲染素材混出开屏、激励视频、插屏及 Banner
- 自定义渠道 Adapter：依据第三方广告 SDK 文档实现 ToBid WMCustom 渠道适配器，含分广告类型代码参考
- 隐私合规：个性化与程序化开关、年龄状态、设备信息控制
- 排查参考：ToBid 聚合错误码、三方渠道错误码、日志诊断
- 版本变化：5.5.6、5.6.0、5.6.3 接口变化及 5.x 迁移摘要

从 `SKILL.md` 的模块索引进入相应主题。具体 API 可用性以实际接入的 SDK AAR 版本为准。
