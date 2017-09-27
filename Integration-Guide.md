# VAMPCocos2dxプラグイン導入マニュアル / 動画リワード広告(VAMP)

## はじめに
開発環境としてAndroid StudioやXcode、Cocos2d-xのインストールや設定作業は完了している前提です。

#### 動作確認環境

|             |ver.          |
|:-----------:|:------------:|
|cocos2d-x    |3.15.1        |
|Xcode        |9.0           |
|AndroidStudio|2.3.3         |
|Android NDK  |r14b          |

#### 対応OSバージョン

|             |ver.          |
|:-----------:|:------------:|
|iOS	       |8.0+          |
|Android	    |4.1+          |

## 1. VAMPCocos2dxプラグインとVAMPを含めた各社アドネットワークのSDKをダウンロード
- VAMP Cocos2d-x Plugin
	
	[https://github.com/AdGeneration/VAMP-Cocos2d-x-Plugin/releases](https://github.com/AdGeneration/VAMP-Cocos2d-x-Plugin/releases)

- Android SDK
	
	[https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v1.2.5](https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v1.2.5)
	
- iOS SDK
	
	[https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/1.2.6](https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/1.2.6)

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
		android:name="com.applovin.adview.AppLovinConfirmationActivity" />
	<!--maio-->
	<activity
		android:name="jp.maio.sdk.android.AdFullscreenActivity"
		android:label="maiosdk"
		android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize"
		android:hardwareAccelerated="true"
		android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
		<intent-filter>
			<data android:scheme="jp.maio.sdk.android"/>
			<action android:name="android.intent.action.VIEW" />
			<category android:name="android.intent.category.DEFAULT" />
			<category android:name="android.intent.category.BROWSABLE" />
		</intent-filter>
	</activity>
	<!--ADGPlayer-->
	<activity
		android:name="jp.supership.adgplayer.ADGPlayerActivity"
		android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
	<!--FAN-->
	<activity 
		android:name="com.facebook.ads.AudienceNetworkActivity"
		android:configChanges="keyboardHidden|orientation|screenSize"
		android:hardwareAccelerated="true" />
    ~~~

1. VAMPCocos2dx-[Version].jarをlibsフォルダに入れる

	jarをうまく認識してくれない場合はapp-levelのbuild.gradleに
	
	```
	dependencies {
		〜省略〜
		compile files('libs/VAMPCocos2dx-[Version].jar')
	}
	```
	を追記してみてください。
	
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

// VAMPConnectionListenerクラスを継承します
class SampleScene : public cocos2d::Scene, public VAMPConnectionListener
{
public:
    static cocos2d::Scene *createScene();
    
    virtual bool init();
    virtual void onExit();
    
    CREATE_FUNC(SampleScene);
    
private:
    // VAMPオブジェクト
    void *vampObject;
    // 広告枠ID
    std::string placementId;
    
    //
    // オーバーライドするVAMPConnectionListenerクラスのメソッド
    //
    
    virtual void onVampReceive(const char *placementId, const char *adnwName);
    virtual void onVampComplete(const char *placementId, const char *adnwName);
    virtual void onVampClose(const char *placementId, const char *adnwName);
    virtual void onVampFail(const char *placementId, int errorCode, const char *errorMsg);
    virtual void onVampExpired(const char *placementId);
    virtual void onVampLoadStart(const char *placementId, const char *adnwName);
    virtual void onVampLoadResult(const char *placementId, bool success, const char *adnwName, const char *msg);
};
~~~

SampleScene.cpp

~~~c++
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
    VAMPConnection::setVAMPConnectionListener(this);
    
    this->vampObject = NULL;
    
    // loadボタンの実装
    auto loadButton = ui::Button::create();
    ...テクスチャの設定、位置の設定など...
    loadButton->addTouchEventListener([&](Ref *pSender, ui::Widget::TouchEventType type) {
        
        if (type == ui::Widget::TouchEventType::ENDED) {
            // VAMPネイティブインタフェースを初期化し、メンバ変数に格納します
            this->vampObject = VAMPConnection::initVAMP(this->placementId.c_str());
            
            // リワード広告の読み込みを開始します
            VAMPConnection::load(this->vampObject);
        }
    });
    this->addChild(loadButton);
    
    // showボタンの実装
    auto showButton = ui::Button::create();
    ...テクスチャの設定、位置の設定など...
    showButton->addTouchEventListener([&](Ref *pSender, ui::Widget::TouchEventType type) {
        
        if (type == ui::Widget::TouchEventType::ENDED) {
            // 広告表示の準備ができているか判定します
            if (VAMPConnection::isReady(this->vampObject)) {
                // リワード広告を表示します
                VAMPConnection::show(this->vampObject);
            }
        }
    });
    this->addChild(showButton);
    
    return true;
}

void SampleScene::onExit() {
    Scene::onExit();
    
    // 終了処理
    
    if (VAMPConnection::finVAMP(vampObject)) {
        vampObject = NULL;
    }
    
    // VAMPリスナーを解除します
    VAMPConnection::setVAMPConnectionListener(NULL);
}

//
// VAMPConnectionListenerの実装
//

// 広告のロードが完了して表示可能状態になったときに通知されます
void SampleScene::onVampReceive(const char *placementId, const char *adnwName) {
	// Something to do
}

// インセンティブ付与可能になったときに通知されます
void SampleScene::onVampComplete(const char *placementId, const char *adnwName) {
	// Something to do
}

// 広告が閉じられたときに通知されます
void SampleScene::onVampClose(const char *placementId, const char *adnwName) {
	// Something to do
}

// エラーが発生したときに通知されます
void SampleScene::onVampFail(const char *placementId, int errorCode, const char *errorMsg) {
	// Something to do
}

// 広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
// この通知を受け取ったら、もう一度loadからやり直す必要があります
void SampleScene::onVampExpired(const char *placementId) {
	// Something to do
}

// アドネットワークごとの広告取得が開始されたときに通知されます
void SampleScene::onVampLoadStart(const char *placementId, const char *adnwName) {
	// Something to do
}

// アドネットワークごとの広告取得結果が通知されます(成功/失敗どちらでも)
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
bool SampleScene::init() {
    if (!Scene::init()) {
        return false;
    }
    
    // テストモードのON/OFFを設定します。ON:true OFF:false
    VAMPConnection::setTestMode(true);
    
    // デバッグモードのON/OFFを設定します。ON:true OFF:false
    VAMPConnection::setDebugMode(true);
    
    ...省略...
    
    return true;
}
~~~

### 初期化メディエーション
アプリ起動時にアドネットワークのSDKを初期化します。

<実装例>

~~~c++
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
    void *vampObject = VAMPConnection::initVAMP(placementId);
    int duration = 5;
    VAMPConnection::initializeAdnwSDK(vampObject, placementId, VAMPConnection::VAMPInitializeState::WiFiOnly, duration);

    ...省略...
    
    return true;
}
~~~

初期化メディエーションには4つのモードがあります。

- All: 全てのアドネットワークを初期化
- Weight: 配信比率が高いものを1つ初期化
- Auto: ネット接続環境がWi-FiならAll、それ以外ならWeightと同じ
- WiFiOnly: ネット接続環境がキャリア回線の時はアドネットワークを初期化せず、WiFiの時のみアドネットワーク全てを初期化

durationは複数のアドネットワークSDKを初期化する際の実行する間隔を指定できます。間隔は4秒〜60秒で設定できます。デフォルトは10秒です。

## 5. 注意事項
[Android向けの注意事項](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)

[iOS向けの注意事項](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-Integration-Guide#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)
