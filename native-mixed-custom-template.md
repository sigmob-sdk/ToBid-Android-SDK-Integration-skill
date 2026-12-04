# 原转自定义模板

## 概述

ToBid Android SDK v5.0.0 及以上支持将 Native 自渲染素材混出到开屏、激励视频、插屏和 Banner 广告，并使用 SDK 内置模板或应用提供的自定义 View。该专题覆盖多个广告格式，与 Native 自身的 Express 模板渲染是不同功能。

启用原转混出前，须在 ToBid 后台为对应广告位开启 Native 自渲染混出策略。使用自定义模板时，应用还需实现 `IWMCustomMixedAdView`，并在目标广告对象上调用 `setCustomMixedAdView(...)` 注册；只注册 View 而未配置后台策略不会启用该功能。

## 支持范围

| 广告对象 | 目标格式 | 注册自定义模板的方法 |
|---|---|---|
| `WMSplashAd` | 开屏 | `setCustomMixedAdView(IWMCustomMixedAdView)` |
| `WMRewardAd` | 激励视频 | `setCustomMixedAdView(IWMCustomMixedAdView)` |
| `WMInterstitialAd` | 插屏 | `setCustomMixedAdView(IWMCustomMixedAdView)` |
| `WMBannerView` | Banner | `setCustomMixedAdView(IWMCustomMixedAdView)` |

Native 自身广告仍按 `WMNativeAdData.isExpressAd()` 区分 Express 模板与 Draw 自渲染；原转能力使用 Native 自渲染素材，目标格式为上表所列广告类型。

## 自定义 View 协议

```java
public interface IWMCustomMixedAdView {
    View getView(Context context, WMNativeAdData data,
                 IWMCustomViewConfig config, IWMMixedAdViewListener listener);
    void destroy();
}
```

- `getView(...)` 根据原生素材 `WMNativeAdData` 和模板配置创建并返回目标广告 View。
- `destroy()` 释放自定义模板持有的资源。
- 通过 `IWMMixedAdViewListener` 通知混出 View 中发生的展示、关闭、跳过或错误等事件；事件处理按对应广告格式的集成要求实现。

`IWMMixedAdViewListener` 提供以下方法：

| 方法 | 作用 |
|---|---|
| `onAdSkip()` | 用户跳过广告时通知 SDK |
| `onAdClose()` | 混出广告 View 关闭或倒计时结束时通知 SDK |
| `showAdError(WindMillError error)` | 自定义模板创建或展示失败时回传错误 |

## 示例：实现并注册开屏模板

下面示例用代码创建一个简单模板，填充标题、描述和按钮文案，并向 SDK 注册可点击区域。正式接入时可将布局替换为自己的 XML，并按需要添加倒计时、关闭控件、图片或视频素材绑定。

```java
import android.content.Context;
import android.view.View;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

import com.windmill.sdk.base.WMAdapterError;
import com.windmill.sdk.WindMillError;
import com.windmill.sdk.mix.custom.IWMCustomMixedAdView;
import com.windmill.sdk.mix.custom.IWMCustomViewConfig;
import com.windmill.sdk.mix.custom.IWMMixedAdViewListener;
import com.windmill.sdk.natives.WMNativeAdData;

import java.util.Collections;

public final class SimpleSplashMixedTemplate implements IWMCustomMixedAdView {
    private LinearLayout root;
    private IWMMixedAdViewListener mixedListener;

    @Override
    public View getView(Context context, WMNativeAdData data,
                        IWMCustomViewConfig config, IWMMixedAdViewListener listener) {
        if (context == null || data == null || config == null) {
            if (listener != null) {
                listener.showAdError(new WMAdapterError(1003, "Invalid context, data or config"));
            }
            return null;
        }
        mixedListener = listener;

        root = new LinearLayout(context);
        root.setOrientation(LinearLayout.VERTICAL);

        TextView title = new TextView(context);
        title.setText(data.getTitle());
        root.addView(title);

        TextView description = new TextView(context);
        description.setText(data.getDesc());
        root.addView(description);

        Button callToAction = new Button(context);
        callToAction.setText(data.getCTAText());
        root.addView(callToAction);

        Button skip = new Button(context);
        skip.setText("跳过");
        root.addView(skip);
        skip.setOnClickListener(v -> {
            IWMMixedAdViewListener callback = mixedListener;
            if (callback != null) {
                callback.onAdSkip();
                callback.onAdClose();
            }
        });

        data.bindViewForInteraction(context, root,
                Collections.<View>singletonList(callToAction),
                Collections.<View>singletonList(callToAction), null);
        return root;
    }

    @Override
    public void destroy() {
        mixedListener = null;
        if (root != null) {
            root.removeAllViews();
            root = null;
        }
    }
}
```

示例中模板创建参数非法时通过 `showAdError(...)` 回报失败；用户点击跳过时依次通知 `onAdSkip()` 和 `onAdClose()`。如果模板使用倒计时自动结束，也应在结束时调用 `onAdClose()`；若自定义模板中的展示逻辑失败，同样回调 `showAdError(...)`。

在创建 `WMSplashAd` 后、调用 `loadAdAndShow(...)` 或 `loadAdOnly()` 前注册：

```java
WMSplashAd splashAd = new WMSplashAd(activity, request);
splashAd.setCustomMixedAdView(new SimpleSplashMixedTemplate());
splashAd.setSplashAdListener(listener);
splashAd.loadAdAndShow(container);
```

`WMRewardAd`、`WMInterstitialAd` 与 `WMBannerView` 也可在加载前用相同方式注册；各格式的展示和生命周期仍按对应接入章节处理。

## 注册方式

实现 `IWMCustomMixedAdView` 后，在发起广告加载前设置到目标广告实例：

```java
IWMCustomMixedAdView customTemplate = new MyNativeMixedTemplate();
splashAd.setCustomMixedAdView(customTemplate);
```

激励视频、插屏和 Banner 对象也提供同名 `setCustomMixedAdView(...)` 方法。SDK 未配置自定义 View 时可使用 SDK 内置模板，具体由后台混出策略决定。

## 接入检查

1. 确认集成的 SDK 为 v5.0.0 或以上，并且实际 AAR 包含对应广告对象的 `setCustomMixedAdView(...)`。
2. 确认 ToBid 后台已为目标广告位打开 Native 自渲染混出策略。
3. 自定义模板场景下，确认 `getView(...)` 返回有效 View，并正确处理传入素材与 listener 回调。
4. 在广告加载前注册模板实现；按页面和广告对象生命周期调用 `destroy()` 释放模板资源。
5. 错误码 800101 表示混出场景中的原生广告渲染类型不匹配，应检查后台广告位和渲染类型配置。

## 官方接口依据

SDK Android 文档《高级设置 → 原转自定义模板》；应用侧使用的公开 API 为 `IWMCustomMixedAdView`、`WMSplashAd`、`WMRewardAd`、`WMInterstitialAd` 和 `WMBannerView`。Banner 的原转自定义模板通过 `WMBannerView.setCustomMixedAdView(...)` 注册。
