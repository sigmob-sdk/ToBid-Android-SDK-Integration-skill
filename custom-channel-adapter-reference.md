# 广告类型适配器详细模板

## 目录

- [开屏广告](#开屏广告)
- [Banner 广告](#banner-广告)
- [激励视频](#激励视频)
- [插屏广告](#插屏广告)
- [原生广告](#原生广告)

---

## 开屏广告

继承 `WMCustomSplashAdapter`。

```java
public class <Ch>SplashAdAdapter extends WMCustomSplashAdapter implements ThirdPartySplashListener {

    private ThirdPartySplashAd splashAd;

    @Override
    public Object getChannelObject() { return splashAd; }

    @Override
    public void loadAd(Context context, ViewGroup viewGroup,
                       Map<String, Object> localExtra, Map<String, Object> serverExtra) {
        try {
            String placementId = (String) serverExtra.get(WMConstants.PLACEMENT_ID);
            splashAd = new ThirdPartySplashAd(context, placementId);

            int biddingType = getBiddingType();
            if (biddingType == WMConstants.AD_TYPE_SERVER_BIDING) {
                splashAd.loadAd(getHbResponseStr());
            } else if (biddingType == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object bidFloor = serverExtra.get(WMConstants.BID_FLOOR);
                if (bidFloor != null) splashAd.setBidFloor((Integer) bidFloor);
                splashAd.loadAd();
            } else {
                splashAd.loadAd();
            }
        } catch (Exception e) {
            callLoadFail(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode(), e.getMessage()));
        }
    }

    @Override
    public void showAd(Activity activity, ViewGroup viewGroup, Map<String, Object> serverExtra) {
        try {
            if (splashAd == null || !splashAd.isReady()) {
                callSplashAdShowError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), "not ready"));
                return;
            }
            if (getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object eCPM = serverExtra.get(WMConstants.E_CPM);
                if (eCPM != null) splashAd.setBidEcpm(WMBidUtil.parseInt(eCPM));
            }
            splashAd.show(viewGroup);
        } catch (Throwable th) {
            callSplashAdShowError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), th.getMessage()));
        }
    }

    @Override
    public boolean isReady() { return splashAd != null && splashAd.isReady(); }

    @Override
    public void notifyBiddingResult(boolean isWin, String price, Map<String, Object> referBidInfo) {
        if (splashAd == null) return;
        Map<String, String> bidInfoToOut = WMBidUtil.getBidInfoToOut(isWin, referBidInfo);
        Map<String, String> bidInfoWithChannel = WMBidUtil.getBidInfoWithChannel(getChannelId(), isWin, referBidInfo, bidInfoToOut);
        Map<String, Object> map = bidInfoWithChannel == null
                ? <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoToOut)
                : <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoWithChannel);
        if (isWin) splashAd.sendWinNotificationWithInfo(map);
        else splashAd.sendLossNotificationWithInfo(map);
    }

    @Override
    public void destroyAd() {
        if (splashAd != null) { splashAd.destroy(); splashAd = null; }
    }

    @Override
    public Map<String, String> getSaasChannelInfo() {
        return splashAd != null ? splashAd.getSaasOptions() : null;
    }

    // ---- 渠道回调映射 ----
    public void onSplashAdLoadSuccess() {
        if (splashAd != null && getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
            callLoadBiddingSuccess(new BidPrice(splashAd.getEcpm()));
        }
        callLoadSuccess();
    }
    public void onSplashAdLoadFail(int code, String msg) { callLoadFail(new WMAdapterError(code, msg)); }
    public void onSplashAdShow() { callSplashAdShow(); }
    public void onSplashAdShowError(int code, String msg) { callSplashAdShowError(new WMAdapterError(code, msg)); }
    public void onSplashAdClick() { callSplashAdClick(); }
    public void onSplashAdClose() { callSplashAdClosed(); }
    public void onSplashAdSkip() { callSplashAdSkipped(); }
}
```

---

## Banner 广告

继承 `WMCustomBannerAdapter`。

```java
public class <Ch>BannerAdAdapter extends WMCustomBannerAdapter implements ThirdPartyBannerListener {

    private ThirdPartyBannerView bannerView;

    @Override
    public Object getChannelObject() { return bannerView; }

    @Override
    public void loadAd(Context context, Map<String, Object> localExtra, Map<String, Object> serverExtra) {
        try {
            String placementId = (String) serverExtra.get(WMConstants.PLACEMENT_ID);
            bannerView = new ThirdPartyBannerView(context);

            int biddingType = getBiddingType();
            if (biddingType == WMConstants.AD_TYPE_SERVER_BIDING) {
                bannerView.loadAd(placementId, getHbResponseStr());
            } else if (biddingType == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object bidFloor = serverExtra.get(WMConstants.BID_FLOOR);
                if (bidFloor != null) bannerView.setBidFloor((Integer) bidFloor);
                bannerView.loadAd(placementId);
            } else {
                bannerView.loadAd(placementId);
            }
        } catch (Throwable th) {
            callLoadFail(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode(), th.getMessage()));
        }
    }

    @Override
    public View getBannerView() { return bannerView; }

    @Override
    public boolean isReady() { return bannerView != null && bannerView.isReady(); }

    @Override
    public void notifyBiddingResult(boolean isWin, String price, Map<String, Object> referBidInfo) {
        if (bannerView == null) return;
        try {
            Map<String, String> bidInfoToOut = WMBidUtil.getBidInfoToOut(isWin, referBidInfo);
            Map<String, String> bidInfoWithChannel = WMBidUtil.getBidInfoWithChannel(getChannelId(), isWin, referBidInfo, bidInfoToOut);
            Map<String, Object> map = bidInfoWithChannel == null
                    ? <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoToOut)
                    : <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoWithChannel);
            if (isWin) bannerView.sendWinNotificationWithInfo(map);
            else bannerView.sendLossNotificationWithInfo(map);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void destroyAd() {
        if (bannerView != null) { bannerView.destroy(); bannerView = null; }
    }

    // ---- 渠道回调映射 ----
    public void onBannerAdLoadSuccess() {
        if (bannerView != null && getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
            callLoadBiddingSuccess(new BidPrice(bannerView.getEcpm()));
        }
        callLoadSuccess();
    }
    public void onBannerAdShow() { callBannerAdShow(); }
    public void onBannerAdClick() { callBannerAdClick(); }
    public void onBannerAdClose() { callBannerAdClosed(); }
    public void onBannerAdLoadFail(int code, String msg) { callLoadFail(new WMAdapterError(code, msg)); }
}
```

---

## 激励视频

继承 `WMCustomRewardAdapter`。

```java
public class <Ch>RewardAdAdapter extends WMCustomRewardAdapter implements ThirdPartyRewardListener {

    private ThirdPartyRewardVideoAd rewardAd;

    @Override
    public Object getChannelObject() { return rewardAd; }

    @Override
    public void loadAd(Context context, Map<String, Object> localExtra, Map<String, Object> serverExtra) {
        try {
            String placementId = (String) serverExtra.get(WMConstants.PLACEMENT_ID);
            rewardAd = new ThirdPartyRewardVideoAd(context, placementId);

            int biddingType = getBiddingType();
            if (biddingType == WMConstants.AD_TYPE_SERVER_BIDING) {
                rewardAd.loadAd(getHbResponseStr());
            } else if (biddingType == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object bidFloor = serverExtra.get(WMConstants.BID_FLOOR);
                if (bidFloor != null) rewardAd.setBidFloor((Integer) bidFloor);
                rewardAd.loadAd();
            } else {
                rewardAd.loadAd();
            }
        } catch (Throwable th) {
            callLoadFail(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode(), th.getMessage()));
        }
    }

    @Override
    public void showAd(Activity activity, HashMap<String, String> localExtra, Map<String, Object> serverExtra) {
        try {
            if (rewardAd == null || !rewardAd.isReady()) {
                callVideoAdPlayError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), "not ready"));
                return;
            }
            if (getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object eCpm = serverExtra.get(WMConstants.E_CPM);
                if (eCpm != null) rewardAd.setBidEcpm(WMBidUtil.parseInt(eCpm));
            }
            rewardAd.show(activity);
        } catch (Throwable e) {
            callVideoAdPlayError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), e.getMessage()));
        }
    }

    @Override
    public boolean isReady() { return rewardAd != null && rewardAd.isReady(); }

    @Override
    public void notifyBiddingResult(boolean isWin, String price, Map<String, Object> referBidInfo) {
        if (rewardAd == null) return;
        Map<String, String> bidInfoToOut = WMBidUtil.getBidInfoToOut(isWin, referBidInfo);
        Map<String, String> bidInfoWithChannel = WMBidUtil.getBidInfoWithChannel(getChannelId(), isWin, referBidInfo, bidInfoToOut);
        Map<String, Object> map = bidInfoWithChannel == null
                ? <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoToOut)
                : <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoWithChannel);
        if (isWin) rewardAd.sendWinNotificationWithInfo(map);
        else rewardAd.sendLossNotificationWithInfo(map);
    }

    @Override
    public void destroyAd() {
        if (rewardAd != null) { rewardAd.destroy(); rewardAd = null; }
    }

    @Override
    public Map<String, String> getSaasChannelInfo() {
        return rewardAd != null ? rewardAd.getSaasOptions() : null;
    }

    // ---- 渠道回调映射 ----
    public void onRewardAdPreLoadSuccess() {
        if (rewardAd != null && getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
            callLoadBiddingSuccess(new BidPrice(rewardAd.getEcpm()));
        }
    }
    public void onRewardAdLoadSuccess() { callLoadSuccess(); }
    public void onRewardAdLoadFail(int code, String msg) { callLoadFail(new WMAdapterError(code, msg)); }
    public void onRewardAdShow() { callVideoAdShow(); }
    public void onRewardAdClick() { callVideoAdClick(); }
    public void onRewardAdClose() { callVideoAdClosed(); }
    public void onRewardAdComplete() { callVideoAdPlayComplete(); }
    public void onRewardAdRewarded(boolean isReward) { callVideoAdReward(isReward); }
    public void onRewardAdSkip() { callVideoAdSkipped(); }
    public void onRewardAdPlayError(int code, String msg) { callVideoAdPlayError(new WMAdapterError(code, msg)); }
}
```

---

## 插屏广告

继承 `WMCustomInterstitialAdapter`。

```java
public class <Ch>InterstitialAdapter extends WMCustomInterstitialAdapter implements ThirdPartyInterstitialListener {

    private ThirdPartyInterstitialAd interstitialAd;

    @Override
    public Object getChannelObject() { return interstitialAd; }

    @Override
    public void loadAd(Context context, Map<String, Object> localExtra, Map<String, Object> serverExtra) {
        try {
            String placementId = (String) serverExtra.get(WMConstants.PLACEMENT_ID);
            interstitialAd = new ThirdPartyInterstitialAd(context, placementId);

            int biddingType = getBiddingType();
            if (biddingType == WMConstants.AD_TYPE_SERVER_BIDING) {
                interstitialAd.loadAd(getHbResponseStr());
            } else if (biddingType == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object bidFloor = serverExtra.get(WMConstants.BID_FLOOR);
                if (bidFloor != null) interstitialAd.setBidFloor((Integer) bidFloor);
                interstitialAd.loadAd();
            } else {
                interstitialAd.loadAd();
            }
        } catch (Throwable e) {
            callLoadFail(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode(), e.getMessage()));
        }
    }

    @Override
    public void showAd(Activity activity, HashMap<String, String> localExtra, Map<String, Object> serverExtra) {
        try {
            if (interstitialAd == null || !interstitialAd.isReady()) {
                callVideoAdPlayError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), "not ready"));
                return;
            }
            if (getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object eCpm = serverExtra.get(WMConstants.E_CPM);
                if (eCpm != null) interstitialAd.setBidEcpm(WMBidUtil.parseInt(eCpm));
            }
            interstitialAd.show(activity);
        } catch (Throwable th) {
            callVideoAdPlayError(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_PLAY.getErrorCode(), th.getMessage()));
        }
    }

    @Override
    public boolean isReady() { return interstitialAd != null && interstitialAd.isReady(); }

    @Override
    public void notifyBiddingResult(boolean isWin, String price, Map<String, Object> referBidInfo) {
        if (interstitialAd == null) return;
        try {
            Map<String, String> bidInfoToOut = WMBidUtil.getBidInfoToOut(isWin, referBidInfo);
            Map<String, String> bidInfoWithChannel = WMBidUtil.getBidInfoWithChannel(getChannelId(), isWin, referBidInfo, bidInfoToOut);
            Map<String, Object> map = bidInfoWithChannel == null
                    ? <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoToOut)
                    : <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoWithChannel);
            if (isWin) interstitialAd.sendWinNotificationWithInfo(map);
            else interstitialAd.sendLossNotificationWithInfo(map);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void destroyAd() {
        if (interstitialAd != null) { interstitialAd.destroy(); interstitialAd = null; }
    }

    @Override
    public Map<String, String> getSaasChannelInfo() {
        return interstitialAd != null ? interstitialAd.getSaasOptions() : null;
    }

    // ---- 渠道回调映射 ----
    public void onInterstitialAdPreLoadSuccess(String price) {
        if (interstitialAd != null && getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
            callLoadBiddingSuccess(new BidPrice(price));
        }
    }
    public void onInterstitialAdLoadSuccess() { callLoadSuccess(); }
    public void onInterstitialAdShow() { callVideoAdShow(); }
    public void onInterstitialAdClick() { callVideoAdClick(); }
    public void onInterstitialAdClose() { callVideoAdClosed(); }
    public void onInterstitialAdComplete() { callVideoAdPlayComplete(); }
    public void onInterstitialAdSkip() { callVideoAdSkipped(); }
    public void onInterstitialAdLoadFail(int code, String msg) { callLoadFail(new WMAdapterError(code, msg)); }
    public void onInterstitialAdPlayError(int code, String msg) { callVideoAdPlayError(new WMAdapterError(code, msg)); }
}
```

---

## 原生广告

继承 `WMCustomNativeAdapter`。

```java
public class <Ch>NativeAdAdapter extends WMCustomNativeAdapter implements ThirdPartyNativeListener {

    private ThirdPartyNativeAd nativeAd;
    private List<WMNativeAdData> nativeAdDataList;

    @Override
    public void loadAd(Context context, Map<String, Object> localExtra, Map<String, Object> serverExtra) {
        try {
            String placementId = (String) serverExtra.get(WMConstants.PLACEMENT_ID);
            nativeAd = new ThirdPartyNativeAd(context, placementId);
            nativeAd.setAdCount(getAdCount());

            int biddingType = getBiddingType();
            if (biddingType == WMConstants.AD_TYPE_SERVER_BIDING) {
                nativeAd.loadAd(getHbResponseStr());
            } else if (biddingType == WMConstants.AD_TYPE_CLIENT_BIDING) {
                Object bidFloor = serverExtra.get(WMConstants.BID_FLOOR);
                if (bidFloor != null) nativeAd.setBidFloor((Integer) bidFloor);
                nativeAd.loadAd();
            } else {
                nativeAd.loadAd();
            }
        } catch (Throwable th) {
            callLoadFail(new WMAdapterError(WindMillError.ERROR_AD_ADAPTER_LOAD.getErrorCode(), th.getMessage()));
        }
    }

    @Override
    public List<WMNativeAdData> getNativeAdDataList() { return nativeAdDataList; }

    @Override
    public boolean isReady() { return nativeAdDataList != null && !nativeAdDataList.isEmpty(); }

    @Override
    public void notifyBiddingResult(boolean isWin, String price, Map<String, Object> referBidInfo) {
        if (nativeAd == null) return;
        Map<String, String> bidInfoToOut = WMBidUtil.getBidInfoToOut(isWin, referBidInfo);
        Map<String, String> bidInfoWithChannel = WMBidUtil.getBidInfoWithChannel(getChannelId(), isWin, referBidInfo, bidInfoToOut);
        Map<String, Object> map = bidInfoWithChannel == null
                ? <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoToOut)
                : <Ch>AdapterProxy.castBiddingInfo(isWin, bidInfoWithChannel);
        if (isWin) nativeAd.sendWinNotificationWithInfo(map);
        else nativeAd.sendLossNotificationWithInfo(map);
    }

    @Override
    public void destroyAd() {
        if (nativeAdDataList != null) {
            for (WMNativeAdData adData : nativeAdDataList) {
                if (adData != null) adData.destroy();
            }
            nativeAdDataList.clear();
            nativeAdDataList = null;
        }
        if (nativeAd != null) { nativeAd.destroy(); nativeAd = null; }
    }

    // ---- 渠道回调映射 ----
    public void onNativeAdLoadSuccess(List<ThirdPartyNativeData> list, String price) {
        nativeAdDataList = new ArrayList<>();
        for (ThirdPartyNativeData data : list) {
            nativeAdDataList.add(new <Ch>NativeAdDataWrapper(data));
        }
        if (getBiddingType() == WMConstants.AD_TYPE_CLIENT_BIDING) {
            callLoadBiddingSuccess(new BidPrice(price));
        }
        callLoadSuccess(nativeAdDataList);
    }
    public void onNativeAdLoadFail(int code, String msg) { callLoadFail(new WMAdapterError(code, msg)); }
}
```

### 原生广告数据包装器

原生广告需要实现 `WMNativeAdData` 接口，将三方 SDK 的原生广告数据映射到 ToBid 标准字段：

```java
public class <Ch>NativeAdDataWrapper implements WMNativeAdData {

    private ThirdPartyNativeData nativeData;

    public <Ch>NativeAdDataWrapper(ThirdPartyNativeData nativeData) {
        this.nativeData = nativeData;
    }

    @Override
    public String getTitle() { return nativeData.getTitle(); }

    @Override
    public String getDesc() { return nativeData.getDescription(); }

    @Override
    public String getCTAText() { return nativeData.getCallToAction(); }

    @Override
    public String getIconUrl() { return nativeData.getIconUrl(); }

    @Override
    public List<String> getImageUrlList() { return nativeData.getImageUrls(); }

    @Override
    public int getAdPatternType() {
        // 根据三方数据返回对应类型
        if (nativeData.isVideo()) return WMNativeAdDataType.NATIVE_VIDEO_AD;
        if (nativeData.getImageCount() >= 3) return WMNativeAdDataType.NATIVE_GROUP_IMAGE_AD;
        return WMNativeAdDataType.NATIVE_BIG_IMAGE_AD;
    }

    @Override
    public boolean isExpressAd() { return nativeData.isTemplateAd(); }

    @Override
    public int getInteractionType() {
        return nativeData.isDownloadAd()
                ? WMConstants.INTERACTION_TYPE_DOWNLOAD
                : WMConstants.INTERACTION_TYPE_BROWSER;
    }

    @Override
    public int getNetworkId() { return getChannelId(); }

    @Override
    public View getExpressAdView() { return nativeData.getAdView(); }

    @Override
    public void render() { nativeData.render(); }

    @Override
    public void connectAdToView(Activity activity, WMNativeAdContainer adContainer, WMNativeAdRender adRender) {
        // 自渲染广告：创建 View 并绑定素材
    }

    @Override
    public void bindViewForInteraction(Context context, View view, List<View> clickableViews,
                                       List<View> creativeViewList, View disLikeView) {
        nativeData.registerViewForInteraction(view, clickableViews);
    }

    @Override
    public void bindImageViews(Context context, List<ImageView> imageViews, int defaultImageRes) {
        // 加载图片到 ImageView
    }

    @Override
    public void bindMediaView(Context context, ViewGroup mediaLayout) {
        nativeData.bindVideoView(mediaLayout);
    }

    @Override
    public void setInteractionListener(NativeAdInteractionListener listener) {
        nativeData.setInteractionListener(new ThirdPartyInteractionListener() {
            public void onAdShow() { callNativeAdShow(<Ch>NativeAdDataWrapper.this); }
            public void onAdClick() { callNativeAdClick(<Ch>NativeAdDataWrapper.this); }
        });
    }

    @Override
    public void setMediaListener(NativeADMediaListener listener) {
        nativeData.setMediaListener(listener);
    }

    @Override
    public void setDislikeInteractionCallback(Activity activity, DislikeInteractionCallback callback) {
        nativeData.setDislikeCallback(callback);
    }

    @Override
    public void setDownloadListener(AppDownloadListener listener) {
        nativeData.setDownloadListener(listener);
    }

    @Override
    public void destroy() {
        if (nativeData != null) { nativeData.destroy(); nativeData = null; }
    }
}
```
