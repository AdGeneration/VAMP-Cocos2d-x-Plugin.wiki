# VAMPCocos2dxプラグイン導入マニュアル / 動画リワード広告(VAMP)

## はじめに
開発環境としてAndroid StudioやXcode、Cocos2d-xのインストールや設定作業は完了している前提です。

#### 動作確認環境

|             |ver.          |
|:-----------:|:------------:|
|cocos2d-x    |3.15.1        |
|Xcode        |9.3.1         |
|AndroidStudio|3.1.3         |
|Android NDK  |r14b          |

#### 対応OSバージョン

|             |ver.          |
|:-----------:|:------------:|
|iOS	       |8.0+          |
|Android	    |4.1+          |

## 1. VAMPCocos2dxプラグインとVAMPを含めた各社アドネットワークのSDKをダウンロード
- VAMP Cocos2d-x Plugin
	
	https://github.com/AdGeneration/VAMP-Cocos2d-x-Plugin/releases/tag/v3.0.4
	
- VAMP Android SDK
	
	https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v3.0.4	
- VAMP iOS SDK
	
	https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/3.0.4

#### VAMPCocos2dx.zipファイルの内容

```
- android/
	- VAMPCocos2dx-[Version].jar	... Android用ライブラリ
- ios/
	- VAMPCocos2dx.framework	... iOS用ライブラリ
- src/
	- VAMPConnection.h		... Android/iOS共通C++ヘッダファイル
	- VAMPConnection.cpp		... Android用C++実装ファイル
	- VAMPConnection.mm		... iOS用C++実装ファイル
```

*[Version]にはSDKのバージョン番号が入ります。

## 2. Androidの設定
1. はじめに[VAMP-Android-SDK実装マニュアル](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual)に従って、VAMPおよび各アドネットワークのSDKをセットアップ

	[2.接続先アドネットワークSDKのインストール]まで実施します。

1. AndroidManifest.xmlの設定

	以下のPermissionを追加します。
	
	~~~xml
	<uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18"/>
    ~~~
    
    以下のActivityを追加します。
    
    ~~~xml
    <!--AppLovin-->
	<activity
		android:name="com.applovin.adview.AppLovinInterstitialActivity"
		android:configChanges="orientation|screenSize" />
	<activity
		android:name="com.applovin.adview.AppLovinConfirmationActivity"
		android:configChanges="orientation|screenSize" />

	<!--FAN-->
	<activity
		android:name="com.facebook.ads.AudienceNetworkActivity"
		android:configChanges="keyboardHidden|orientation|screenSize"
		android:hardwareAccelerated="true" />

	<!--Mintegral-->
	<activity
		android:name="com.mobvista.msdk.reward.player.MVRewardVideoActivity"
		android:configChanges="orientation|keyboardHidden|screenSize"
		android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />

	<!--MoPub-->
	<activity
		android:name="com.mopub.common.MoPubBrowser"
		android:configChanges="keyboardHidden|orientation|screenSize" />
	<activity
		android:name="com.mopub.mobileads.RewardedMraidActivity"
		android:configChanges="keyboardHidden|orientation|screenSize" />
	<activity
		android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
		android:configChanges="keyboardHidden|orientation|screenSize" />
    ~~~

1. VAMPCocos2dx-[Version].jarをlibsフォルダに入れる
	
1. VAMPConnection.hおよびVAMPConnection.cppをClassesフォルダに入れる
	
	*VAMPConnection.hはAndroid/iOSで共通のヘッダファイルです。
	
1. Android.mkに以下を追記

	```
	LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ../../../Classes/AppDelegate.cpp \
                   〜省略〜
                   ../../../Classes/VAMPConnection.cpp <= 追記
	```
	
	*Classesフォルダへのパスは環境に合わせて適宜書き換えてください。

1. `AppActivity`に以下の実装例のようにVAMPCocos2dxの初期化/終了処理を追記
	
	~~~java
	public class AppActivity extends Cocos2dxActivity {
		
	    @Override
	    protected void onCreate(Bundle savedInstanceState) {
	        super.onCreate(savedInstanceState);
	
	        // 初期化
	        VAMPCocos2dx.init(this);
	    }
	
	    @Override
	    protected void onDestroy() {
	        super.onDestroy();
	
	        // 終了
	        VAMPCocos2dx.fin();
	    }
	}
	~~~

### Proguardの設定

[VAMP-Android-SDK実装マニュアル 6.Proguardの設定](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual#6-proguard%E3%81%AE%E8%A8%AD%E5%AE%9A)を参照してください。

また、上記設定の他に以下の設定を追加します。

```
# VAMP Cocos2d-x Plugin
-keepclasseswithmembers class jp.supership.vampcocos2dx.** { *; }

# Cocos2d-x
-keep class org.cocos2dx.lib.** { *; }

-keepclasseswithmembers class * {
  native <methods>;
}
```

## 3. iOSの設定
1. はじめに[VAMP-iOS-SDK実装マニュアル](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-Integration-Guide)に従って、VAMPおよび各アドネットワークのSDKをセットアップ

	[3.その他frameworkの追加]の[Build Settingsの修正]まで実施します。

1. Xcode上で、VAMPCocos2dx.frameworkをドラッグ&ドロップして追加

	`Copy items if needed`にチェックを入れます。`Create groups`を選択します。

	**Linked Frameworks and Librariesに追加した各フレームワークが入っているかご確認ください。**
	もし入っていない場合は、＋ボタン > Add Other...で追加してください。
	
1. Xcode上で、VAMPConnection.hおよびVAMPConnection.mmをClassesにドラッグ&ドロップして追加
	
	*VAMPConnection.hはAndroid/iOSで共通のヘッダファイルです。
	
## 4. Android/iOS共通実装
C++ソースコードにVAMPCocos2dxプラグインを組み込みます。

### VAMPCocos2dxプラグインの実装例
SampleSceneクラスに動画リワード広告のロードおよび表示を実装する例です。

SampleScene.h

~~~c++
#include "cocos2d.h"

// ヘッダファイルをインクルードします
#include "VAMPConnection.h"

// VAMPListenerクラスを継承します
class SampleScene : public cocos2d::Scene, public vamp::VAMPListener
{
public:
    static cocos2d::Scene *createScene();
    
    virtual bool init();
    virtual void onExit();
    
    CREATE_FUNC(SampleScene);
    
private:
    // VAMPオブジェクト
    vamp::VAMPCocosSDK *vamp;
    // 広告枠ID
    std::string placementId;
    
    //
    // オーバーライドするVAMPListenerクラスのメソッド
    //
    
    virtual void onVampReceive(const char *placementId, const char *adnwName);

    virtual void onVampComplete(const char *placementId, const char *adnwName);

    virtual void onVampClose(const char *placementId, const char *adnwName);

    virtual void onVampFailedToLoad(const char *placementId, int errorCode);

    virtual void onVampFailedToShow(const char *placementId, int errorCode);

    virtual void onVampExpired(const char *placementId);

    virtual void onVampLoadStart(const char *placementId, const char *adnwName);

    virtual void
    onVampLoadResult(const char *placementId, bool success, const char *adnwName, const char *msg);
};
~~~

SampleScene.cpp

~~~c++
// vamp名前空間
using namespace vamp;

...省略...

bool SampleScene::init() {
    if (!Scene::init()) {
        return false;
    }
    
    // 広告枠IDをセットしてください
#if (CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID)
    this->placementId = "*****";	// Android用
#elif (CC_TARGET_PLATFORM == CC_PLATFORM_IOS)
    this->placementId = "*****";	// iOS用
#endif
    
    // VAMPリスナーを登録します
    VAMPCocosSDK::setVAMPListener(this);
    
    // VAMPネイティブインタフェースを初期化し、メンバ変数に格納します
    this->vamp = new VAMPCocosSDK(this->placementId.c_str());
    
    // loadボタンの実装
    auto loadButton = ui::Button::create();
    ...テクスチャの設定、位置の設定など...
    loadButton->addTouchEventListener([&](Ref *pSender, ui::Widget::TouchEventType type) {
    
        if (type == ui::Widget::TouchEventType::ENDED) {
            if (!this->vamp->isReady()) {
                // リワード広告の読み込みを開始します
                this->vamp->load();
            }
        }
    });
    this->addChild(loadButton);
    
    // showボタンの実装
    auto showButton = ui::Button::create();
    ...テクスチャの設定、位置の設定など...
    showButton->addTouchEventListener([&](Ref *pSender, ui::Widget::TouchEventType type) {
        
        if (type == ui::Widget::TouchEventType::ENDED) {
            // 広告表示の準備ができているか判定します
            if (this->vamp->isReady()) {
                // リワード広告を表示します
                this->vamp->show();
            }
        }
    });
    this->addChild(showButton);
    
    return true;
}

void SampleScene::onExit() {
    Scene::onExit();
    
    // 終了処理
    
    if (this->vamp != NULL) {
        delete this->vamp;
        this->vamp = NULL;
    }
    
    // VAMPリスナーを解除します
	VAMPCocosSDK::setVAMPListener(NULL);
}

//
// VAMPListenerの実装
//

// ロードが完了し、広告表示できる状態になったた時に通知されます
void SampleScene::onVampReceive(const char *placementId, const char *adnwName) {
	// Something to do
}

// インセンティブ付与可能になったタイミングで通知されます
void SampleScene::onVampComplete(const char *placementId, const char *adnwName) {
	// Something to do
}

// 広告が閉じられた時に通知されます。
// ユーザキャンセルなども含まれるのため、インセンティブ付与はonVampCompleteで判定してください
void SampleScene::onVampClose(const char *placementId, const char *adnwName) {
	// Something to do
}

// 広告のロード時に発生したエラーが通知されます
void VideoSingle1Scene::onVampFailedToLoad(const char *placementId, int errorCode) {
	// Something to do
}

// 広告の表示時に発生したエラーが通知されます
void VideoSingle1Scene::onVampFailedToShow(const char *placementId, int errorCode) {
	// Something to do
}

// 広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
// この通知を受け取ったら、もう一度loadからやり直す必要があります
void SampleScene::onVampExpired(const char *placementId) {
	// Something to do
}

// アドネットワークごとの広告取得が開始された時に通知されます
void SampleScene::onVampLoadStart(const char *placementId, const char *adnwName) {
	// Something to do
}

// アドネットワークごとの広告取得結果が通知されます(成功/失敗どちらも通知)
// この通知をもとにshowしないようにしてください。showする判定はonVampReceiveを受け取ったタイミングで判断してください
void SampleScene::onVampLoadResult(const char *placementId, bool success, const char *adnwName, const char *msg) {
	// Something to do
}
~~~

### テストモード・デバッグモード
テストモードをONにすることで、テスト広告による表示確認が可能です。また、デバッグモードをONにすることで、詳細なログが出力されます。

**アプリをリリースするときは必ず本コードを削除するか、falseを設定してください。**

<実装例>

~~~c++
using namespace vamp;

bool SampleScene::init() {
    if (!Scene::init()) {
        return false;
    }
    
    // テストモードのON/OFFを設定します。ON:true OFF:false
    VAMPCocosSDK::setTestMode(true);
    
    // デバッグモードのON/OFFを設定します。ON:true OFF:false
    VAMPCocosSDK::setDebugMode(true);
    
    ...省略...
    
    return true;
}
~~~

### 初期化メディエーション
アプリ起動時などのタイミングでアドネットワーク側のSDKを初期化しておきたいときに使います。

<実装例>

~~~c++
using namespace vamp;

bool FirstScene::init() {
    if (!Scene::init()) {
        return false;
    }
    
    ...省略...
        
    // 広告枠IDをセットしてください
#if (CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID)
    const char *placementId = "*****";	// Android用
#elif (CC_TARGET_PLATFORM == CC_PLATFORM_IOS)
    const char *placementId = "*****";	// iOS用
#endif
    int duration = 5;
    VAMPCocosSDK::initializeAdnwSDK(placementId, InitializeStateWiFiOnly, 5);

    ...省略...
    
    return true;
}
~~~

初期化メディエーションには4つのモードがあります。

- InitializeStateAll: 全てのアドネットワークを初期化
- InitializeStateWeight: 配信比率が高いものを1つ初期化
- InitializeStateAuto: ネット接続環境がWi-FiならAll、それ以外ならWeightと同じ
- InitializeStateWiFiOnly: ネット接続環境がキャリア回線の時はアドネットワークを初期化せず、WiFiの時のみアドネットワーク全てを初期化

durationは複数のアドネットワークSDKを初期化する際の実行する間隔を指定できます。間隔は4秒〜60秒で設定できます。デフォルトは10秒です。

## 5. 注意事項
### Android
[Android向けの注意事項](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)

### iOS
#### MoPub SDKの導入について
MoPub SDKの導入の仕方については以下のサイトを参照してください。  
https://developers.mopub.com/docs/ios/getting-started/  
なお、アプリケーションがManual Reference Counting (MRC)を利用している場合は、[For Applications that use MRC](https://developers.mopub.com/docs/ios/getting-started/#for-applications-that-use-mrc)を参考にプロジェクトの設定を修正してください。


#### その他
[iOS向けの注意事項](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-Integration-Guide#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)
