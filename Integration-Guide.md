# VAMPCocos2dxプラグイン導入マニュアル / 動画リワード広告(VAMP)

## はじめに
開発環境としてAndroid StudioやXcode、Cocos2d-xのインストールや設定作業は完了している前提です。

#### 動作確認環境

|               |  ver.  |
| :-----------: | :----: |
|   cocos2d-x   | 3.15.1|
|     Xcode     |  11.5  |
| AndroidStudio | 3.5.3  |
|  Android NDK  |  r14b  |

#### 対応OSバージョン

|             |ver.          |
|:-----------:|:------------:|
|iOS	       |9.0+          |
|Android	    |4.4+          |

## 1. VAMPCocos2dxプラグインとVAMPを含めた各社アドネットワークのSDKをダウンロード
- VAMP Cocos2d-x Plugin

    https://github.com/AdGeneration/VAMP-Cocos2d-x-Plugin/releases  
- VAMP Android SDK
	
	https://github.com/AdGeneration/VAMP-Android-SDK/releases	
- VAMP iOS SDK
	
	https://github.com/AdGeneration/VAMP-iOS-SDK/releases

#### VAMPCocos2dx.zipファイルの内容

```
- java/	　　　　　　　　　　　　            ... Android用javaファイル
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

	[3. AndroidManifest.xmlの設定]まで実施します。

1. java/*.javaをAndroidプロジェクトのsrcフォルダに入れる(javaフォルダの中をフォルダ毎コピー)
	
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
    std::unique_ptr<vamp::VAMPCocosSDK> vamp_;
    // 広告枠ID
    std::string placementId_;

private:
    //
    // オーバーライドするVAMPListenerクラスのメソッド
    //
    
    virtual void onVampReceive(const vamp::Ad& ad);

    virtual void onVampComplete(const vamp::Ad& ad);

    virtual void onVampClose(const vamp::Ad& ad);

    virtual void onVampFailedToLoad(const vamp::Ad& ad, const vamp::error::Error error);

    virtual void onVampFailedToShow(const vamp::Ad& ad, const vamp::error::Error error);

    virtual void onVampExpired(const std::string& placementId);

    virtual void onVampLoadStart(const vamp::Ad& ad);

    virtual void onVampLoadResult(const vamp::Ad& ad, bool success, const std::string& msg);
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
    placementId_ = "*****";	// Android用
#elif (CC_TARGET_PLATFORM == CC_PLATFORM_IOS)
    placementId_ = "*****";	// iOS用
#endif
    
    // VAMPネイティブインタフェースを初期化し、メンバ変数に格納します
    vamp_.reset(new VAMPCocosSDK(placementId_));

    // VAMPリスナーを登録します
    vamp_->setVAMPListener(this);
    
    // loadボタンの実装
    auto loadButton = ui::Button::create();
    ...テクスチャの設定、位置の設定など...
    loadButton->addTouchEventListener([&](Ref *pSender, ui::Widget::TouchEventType type) {
    
        if (type == ui::Widget::TouchEventType::ENDED) {
            if (!vamp_->isReady()) {
                // リワード広告の読み込みを開始します
                vamp_->load();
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
            if (vamp_->isReady()) {
                // リワード広告を表示します
                vamp_->show();
            }
        }
    });
    this->addChild(showButton ,1);
    
    return true;
}

void SampleScene::onExit() {
    Scene::onExit();
    
    // 終了処理
}

//
// VAMPListenerの実装
//

// ロードが完了し、広告表示できる状態になったた時に通知されます
void SampleScene::onVampReceive(const Ad& ad) {
	  // Something to do
}

// インセンティブ付与可能になったタイミングで通知されます
void SampleScene::onVampComplete(const Ad& ad) {
  	// Something to do
}

// 広告が閉じられた時に通知されます。
// ユーザキャンセルなども含まれるのため、インセンティブ付与はonVampCompleteで判定してください
void SampleScene::onVampClose(const Ad& ad) {
	// Something to do
}

// 広告のロード時に発生したエラーが通知されます
void VideoSingle1Scene::onVampFailedToLoad(const Ad& ad, const error::Error error) {
	// Something to do
}

// 広告の表示時に発生したエラーが通知されます
void VideoSingle1Scene::onVampFailedToShow(const Ad& ad, const error::Error error) {
	// Something to do
}

// 広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
// この通知を受け取ったら、もう一度loadからやり直す必要があります
void SampleScene::onVampExpired(const std::string& placementId) {
	  // Something to do
}

// アドネットワークごとの広告取得が開始された時に通知されます
void SampleScene::onVampLoadStart(const Ad& ad) {
  	// Something to do
}

// アドネットワークごとの広告取得結果が通知されます(成功/失敗どちらも通知)
void SampleScene::onVampLoadResult(const Ad& ad, bool success, const std::string& msg) {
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

## 5. 注意事項
### Android
[Android向けの注意事項](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)

### iOS
[iOS向けの注意事項](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-Integration-Guide#9-%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)
