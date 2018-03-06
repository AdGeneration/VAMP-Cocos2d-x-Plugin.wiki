# API Reference
- VAMPConnection Class / C++ / for Android, iOS
	- Methods
		- [setTestMode](#settestmode)
		- [isTestMode](#istestmode)
		- [setDebugMode](#setdebugmode)
		- [isDebugMode](#isdebugmode)
		- [setMediationTimeout](#setmediationtimeout)
		- [sdkVersion](#sdkversion)
		- [supportedOSVersion](#supportedosversion)
		- [isSupprtedOSVersion](#issupportedosversion)
		- [getCountryCode](#getcountrycode)
		- [setTargeting](#settargeting)
		- [initVAMP](#initvamp)
		- [finVAMP](#finvamp)
		- [initializeAdnwSDK](#initializeadnwsdk)
		- [load](#load)
		- [isReady](#isready)
		- [show](#show)
		- [clearLoaded](#clearLoaded)
		- [setVAMPConnectionListener](#setvampconnectionlistener)
		- [setVAMPGetCountryCodeListener](#setvampgetcountrycodelistener)
	- Enum
		- [VAMPInitializeState](#vampinitializestate)
- VAMPConnectionListener Class / C++ / for Android, iOS
	- Methods
		- [onVampReceive](#onvampreceive)
		- [onVampComplete](#onvampcomplete)
		- [onVampClose](#onvampclose)
		- [onVampFail](#onvampfail)	
		- [onVampExpired](#onvampexpired)
		- [onVampLoadStart](#onvamploadstart)
		- [onVampLoadResult](#onvamploadresult)
- VAMPGetCountryCodeListener Class / C++ / for Android, iOS
	- Methods
		- [onVampGetCountryCode](#onvampgetcountrycode)
- VAMPCocos2dx Class / Java / for Android
	- Methods
		- [init](#init)
		- [fin](#fin)

***

## VAMPConnection Class
### Methods

#### setTestMode
~~~c++
static void setTestMode(bool isTestEnabled)
~~~
収益が発生しないテスト広告が配信されるようになります。リリースする際はコメントアウトかfalseを設定してください。

各アドネットワークのテストモードと連動します。
在庫切れにはなりませんが、UnityAdsのみフリクエンシーキャップが掛かります。

デフォルトはfalseです。RTB案件は配信されません。
***

#### isTestMode
~~~c++
static bool isTestMode()
~~~
テストモードに設定されているか確認できます。
***

#### setDebugMode
~~~c++
static void setDebugMode(bool isDebugEnabled)
~~~
ログを詳細に出力するデバッグモードを設定します。

各アドネットワークのデバッグモードと連動します。

デフォルトはfalseです。
***

#### isDebugMode
~~~c++
static bool isDebugMode()
~~~
ログを詳細に出力するデバッグモードがONかOFFかを返却します。
***

#### setMediationTimeout
~~~c++
static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を秒単位で指定します。

最小5秒、最大60秒、デフォルトは15秒です。
***

#### sdkVersion
~~~c++
static const char *sdkVersion()
~~~
VAMPのSDKバージョンを返却します。この返却される値は、Androidの場合はVAMP.jarのバージョン、iOSの場合はVAMP.frameworkのバージョンになります。例) v1.2.0

VAMP Cocos2d-x Plugin自体のバージョンは`VAMP_COCOS2DX_PLUGIN_VERSION`マクロに定義されています。
***

#### supportedOSVersion
~~~c++
static float supportedOSVersion()
~~~
動画リワードが再生可能なOSの最低バージョンを返却します。Androidの場合はAPIレベルの返却になります。
***

#### isSupportedOSVersion
~~~c++
static bool isSupportedOSVersion()
~~~
サポート対象OSか確認できます。  
***

#### getCountryCode
~~~c++
static void getCountryCode()
~~~
2文字の国コード(JP, USなど)を取得します。IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"が返却されます。

結果はVAMPGetCountryCodeListenerを通じて返却されます。
このメソッドを呼び出す前にsetVAMPGetCountryCodeListenerメソッドでリスナーを登録してください。
***

#### setTargeting
~~~c++
static void setTargeting(const Targeting &targeting)
~~~
ユーザ属性を指定します。
実装方法はIntegration Guideを参照してください。

#### initVAMP
~~~c++
static void *initVAMP(const char *placementId)
~~~
VAMPネイティブインタフェースの初期化を実行します。広告枠IDを引数に指定してください。

初期化されたVAMPオブジェクトが返却されるので、メンバ変数などに格納して保持してください。このVAMPオブジェクトは、使い終わった後は必ずfinVAMPメソッドを呼び出し終了処理を実行してください。
***

#### finVAMP
~~~c++
static bool finVAMP(void *vamp)
~~~
VAMPネイティブインタフェースの終了処理を実行します。終了処理に成功した場合はtrueを返し、それ以外はfalseを返します。
***

#### initializeAdnwSDK
~~~c++
static void initializeAdnwSDK(void *vamp, const char *placementId)
~~~

~~~c++
static void initializeAdnwSDK(void *vamp, const char *placementId, VAMPInitializeState state, int duration)
~~~
アプリ起動時などのタイミングでアドネットワーク側のSDKを初期化しておきたいときに使います。

*1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。1アプリにつき1回だけ実行してください。

|引数|説明|
|:-:|:--|
|vamp|~~initVAMPメソッドによって取得したVAMPオブジェクトを指定します~~<br>常にNULLを指定します(v2.0.3以降)|
|placementId|広告枠IDを指定します|
|state|[VAMPInitializeState](#vampinitializestate)を参照してください|
|duration|アドネットワークのSDKを初期化する間隔を秒単位で指定します。最小4秒、最大60秒。デフォルトは10秒|
***

#### load
~~~c++
static void load(void *vamp)
~~~
再生する動画を準備します。

※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど
***

#### isReady
~~~c++
static bool isReady(void *vamp)
~~~
showで広告を表示する前に、load済みかどうかを確認するためのメソッドです。
***

#### show
~~~c++
static void show(void *vamp)
~~~
広告を表示します。※動画が再生されます。
***

#### clearLoaded
~~~c++
static void clearLoaded(void *vamp)
~~~
準備済みの広告をクリアし、再度loadを実行することが可能になります。clearLoadedを実行した後、再度loadをしなければshowはできません。~~(Androidのみ対応)~~

※onVampFail()、onVampClose()、onVampExpired()を受け取ると、loadが可能になります。

※v2.0.3からiOS版も対応しました。
~~※iOS版は未実装です。実行しても何もしません。~~
***

#### setVAMPConnectionListener
~~~c++
static void setVAMPConnectionListener(VAMPConnectionListener *l)
~~~
VAMPConnectionListenerクラスを継承したクラスのインスタンスを指定します。指定インスタンスに対してVAMPからのメッセージが通知されます。
***

#### setVAMPGetCountryCodeListener
~~~c++
static void setVAMPGetCountryCodeListener(VAMPGetCountryCodeListener *l)
~~~
VAMPGetCountryCodeListenerクラスを継承したクラスのインスタンスを指定します。指定インスタンスに対してgetCountryCodeメソッドの結果が通知されます。
***

### VAMPInitializeState
|コード|内容|
|---|---|
|Auto|接続環境によって、WeightとAll設定を自動的に切り替えます（Wi-Fi:All、キャリア回線:Weight）|
|Weight|配信比率が高いものをひとつ初期化します|
|All|全アドネットワークを初期化します|
|WiFiOnly|Wi-Fi接続時のみ全アドネットワークの初期化を実行します|

※デフォルトはAutoです。

## VAMPConnectionListener Class
VAMPからのメッセージを受け取るインタフェースです。メッセージを受け取りたいクラスでこのクラスを継承して、適宜メソッドをオーバーライドしてください。

### Methods
#### onVampReceive
~~~c++
virtual void onVampReceive(const char *placementId, const char *adnwName)
~~~
広告表示が可能になると通知されます（優先順位よりスピード優位）。
***

#### onVampComplete
~~~c++
virtual void onVampComplete(const char *placementId, const char *adnwName)
~~~
動画再生が完了すると通知されます。インセンティブを付与する判定基準となります。

※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。

アドネットワークによって発生タイミングが異なります。 
***

#### onVampClose
~~~c++
virtual void onVampClose(const char *placementId, const char *adnwName)
~~~
動画プレーヤー、エンドカードが閉じられたタイミングで通知されます。

※ユーザキャンセルなども含むので、インセンティブ付与はvampDidCompleteで判定してください。
***

#### onVampFail
~~~c++
virtual void onVampFail(const char *placementId, int errorCode, const char *errorMsg)
~~~
広告が表示できないときに通知されます。（全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど）

エラーコードの内容は以下を参照してください。

- [Androidのエラーコード](https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-API-Reference#vampvamperror)
- [iOSのエラーコード](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Reference#vampvamperror)

***

#### onVampExpired
~~~c++
virtual void onVampExpired(const char *placementId)
~~~
load完了してから1時間経過すると、RTBが広告表示できても無効扱いになってしまい収益が発生しません。

この通知を受け取ったらloadからやり直してください。
***

#### onVampLoadStart
~~~c++
virtual void onVampLoadStart(const char *placementId, const char *adnwName)
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。
***

#### onVampLoadResult
~~~c++
virtual void onVampLoadResult(const char *placementId, bool success, const char *adnwName, const char *msg)
~~~
アドネットワークごとの広告取得結果を通知します。（success,failedどちらも通知）

この通知をもとにshowしないようご注意ください。showする判定は、vampDidReceiveを受け取ったタイミングで判断してください。
***

## VAMPGetCountryCodeListener Class
VAMPConnectionクラスのgetCountryCodeメソッドの結果を受け取るインタフェースです。結果を受け取りたいクラスでこのクラスを継承して、適宜メソッドをオーバーライドしてください。

### Methods
#### onVampGetCountryCode
~~~c++
virtual void onVampGetCountryCode(const char *countryCode)
~~~
getCountryCodeメソッドの取得結果が通知されます。countryCodeは2文字の国コード(JP, US)などです。IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"が通知されます。
***

## VAMPCocos2dx Class (Android)
Android向けのJavaサイドのクラスです。必ず以下のメソッドを実行するように実装してください。

### Methods
#### init
~~~java
public static void init(Activity activity)
~~~
引数に指定したActivityをVAMPCocos2dx SDKは保持します。AppActivityのonCreateメソッド内などでこのメソッドを呼び出してください。

***

#### fin
~~~java
public static void fin()
~~~
VAMPCocos2dx SDKが保持しているActivityを解放します。AppActivityのonDestroyメソッド内などでこのメソッドを呼び出してください。
