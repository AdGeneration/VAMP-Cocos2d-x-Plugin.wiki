# API Reference

## C++ Docs for Android and iOS
### v3 API

- vamp namespace
	- Class
		- [VAMPCocosSDK](#vampcocossdk)
			- Constructor
				- [VAMPCocosSDK](#vampcocossdk)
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
				- [preload](#preload)
				- [load](#load)
				- [isReady](#isready)
				- [show](#show)
				- [setVAMPListener](#setvamplistener)
				- [setGetCountryCodeListener](#setgetcountrycodelistener)
		- [VAMPListener](#vamplistener)
			- Methods
				- [onVampReceive](#onvampreceive)
				- [onVampComplete](#onvampcomplete)
				- [onVampClose](#onvampclose)
				- [onVampFailedToLoad](#onvampfailedtoload)
				- [onVampFailedToShow](#onvampfailedtoshow)
				- [onVampExpired](#onvampexpired)
				- [onVampLoadStart](#onvamploadstart)
				- [onVampLoadResult](#onvamploadresult)
		- [GetCountryCodeListener](#getcountrycodelistener)
			- Methods
				- [onVampGetCountryCode](#onvampgetcountrycode)
		- [ConfigurationManager](#configurationmanager)
			- Methods
				- [setConfiguration](#setconfiguration) 
	- Struct
		- [Configuration](#configuration)
			- Members
				- [isPlayerCancelable](#isplayercancelable)
				- [playerAlertTitleText](#playeralerttitletext)
				- [playerAlertBodyText](#playeralertbodytext)
				- [playerAlertCloseButtonText](#playeralertclosebuttontext)
				- [playerAlertContinueButtonText](#playeralertcontinuebuttontext)
	- Enum
		- [Error](#error)
- vamp::targeting namespace
	- Class
		- [TargetingManager](#targetingmanager)
			- Methods
				- [setTargeting](#settargeting)
	- Struct
		- [Birthday](#birthday)
			- Members
				- [year](#year)
				- [month](#month)
				- [day](#day)
		- [Targeting](#targeting)
			- Members
				- [gender](#gender)
				- [birthday](#birthday) 
	- Enum
		- [Gender](#gender)
- vamp::privacy namespace
	- Class
		- [UserConsentListener](#userconsentlistener)
			- Methods
				- [onVampUserConsentRequired](#onvampuserconsentrequired)
		- [PrivacySettings](#privacysettings)
			- Methods
				- [setUserConsent](#setuserconsent)
				- [isEUAccess](#iseuaccess)
				- [setUserConsentListener](#setuserconsentlistener) 
				- [setCoppaChildDirected](#setcoppachilddirected-deprecated)
				- [isCoppaChildDirected](#iscoppachilddirected-deprecated)
				- [setChildDirected](#setchilddirected)
				- [isChildDirected](#ischilddirected)
				- [setUnderAgeofConsent](#setunderageofconsent)
	- Enum
		- [ConsentStatus](#consentstatus)
		- [UnderAgeOfCosent](#underageofconsent)
- vamp::cap namespace
	- Class
		- [FrequencyCap](#frequencycap)
			- Methods
				- [setFrequencyCap](#setfrequencycap)
				- [clearFrequencyCap](#clearfrequencycap)
				- [isFrequencyCapped](#isfrequencycapped)
				- [getFrequencyCappedStatus](#getfrequencycappedstatus)
				- [resetFrequencyCap](#resetfrequencycap)
				- [resetFrequencyCapAll](#resetfrequencycapall)
	- Struct
		- [FrequencyCappedStatus](#frequencycappedstatus)
			- Members
				- [isCapped](#iscapped)
				- [impressionLimit](#impressionlimit)
		  		- [timeLimit](#timelimit)
		      	- [impressions](#impressions)
		      	- [remainingTime](#remainingtime)

## Java Docs for Android

- [VAMPCocos2dx](#vampcocos2dx)
	- Methods
		- [init](#init)
		- [fin](#fin)

***

C++ Docs for Android and iOS
===

# v3 API
## VAMPCocosSDK
### Constructor
~~~c++
VAMPCocosSDK(const char *placementId)
~~~
VAMPCocosSDKクラスの初期化を実行します。広告枠IDを引数に指定してください

|Parameters||
|:--|:--|
|placementId|広告枠ID|
***

### Methods
#### setTestMode
~~~c++
static void setTestMode(bool isTestEnabled)
~~~
**true**を指定すると収益が発生しないテスト広告が配信されます。    
ストアに申請する場合は**コメントアウト**か**false**に設定してください。    
各アドネットワークのテストモードと連動します。  
対象（Android）: AdMob、AppLovin、maio、nend（manifestに記載が必要）、UnityAds、Mintegral  
対象（iOS）: AdMob、AppLovin、FAN、maio、nend、UnityAds、Mintegral  
デフォルト（設定していない場合）はfalse。RTB案件は配信されません。

|Parameters||
|:--|:--|
|isTestEnabled|テストモードを有効にするかどうか|
***

#### isTestMode
~~~c++
static bool isTestMode()
~~~
テストモードに設定されているか確認できます。

|Returns||
|:--|:--|
|bool|テストモードに設定されていれば**true**、そうでなければ**false**|
***

#### setDebugMode
~~~c++
static void setDebugMode(bool isDebugEnabled)
~~~
ログを詳細に出力するデバッグモードを設定します。  
各アドネットワークのデバッグモードと連動します。  
対象（Android）: RTB、AppLovin、nend（manifestに追記が必要）、Tapjoy、UnityAds、Mintegral  
対象（iOS）: RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy、TikTok
デフォルト（設定していない場合）はfalseです。

|Parameters||
|:--|:--|
|isDebugEnabled|デバッグモードを有効にするかどうか|
***

#### isDebugMode
~~~c++
static bool isDebugMode()
~~~
デバッグモードが設定されているか確認できます。

|Returns||
|:--|:--|
|bool|デバッグモードに設定されていれば**true**、そうでなければ**false**|
***

#### setMediationTimeout
~~~c++
static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を秒単位で設定します。

|Parameters||
|:--|:--|
|timeout|アドネットワーク側の広告取得を待つタイムアウト時間(秒)。デフォルト15秒（5秒〜60秒の範囲で設定可能）|
***

#### sdkVersion
~~~c++
static const char *sdkVersion()
~~~
VAMP SDKのSDKバージョンを返します。この返却される値は、Androidの場合はVAMP.aarのバージョン、iOSの場合はVAMP.frameworkのバージョンになります。

|Returns||
|:--|:--|
|const char\*|VAMPSDKのSDKバージョン|
***

#### supportedOSVersion
~~~c++
static float supportedOSVersion()
~~~
VAMP SDKがサポートするOSの最低バージョンを返します。Androidの場合はAPIレベルの返却になります。

|Returns||
|:--|:--|
|float|VAMP SDKがサポートするOSの最低バージョン|
***

#### isSupprtedOSVersion
~~~c++
static bool isSupportedOSVersion()
~~~
VAMP SDKがサポートするOSバージョンか確認できます。

|Returns||
|:--|:--|
|bool|VAMP SDKがサポートするOSバージョンならば**true**、そうでなければ**false**|
***

#### getCountryCode
~~~c++
static void getCountryCode()
~~~
2文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
結果はGetCountryCodeListenerを通じて返却されます。このメソッドを呼び出す前にsetGetCountryCodeListenerメソッドでリスナーを登録してください
***

#### preload
~~~c++
void preload()
~~~
事前に広告を取得します。  
広告を取得するのに時間がかかるため（動画ファイル、プレイアブルのダウンロード）、  
事前に在庫を確保しておき、ユーザーに待ち時間無く広告を表示するための機能です。  
※loadとの違いとして、preloadを実行した結果（onVampReceive、onVampFailedToLoadなど）はリスナーで受け取ることはできません。
***

#### load
~~~c++
void load()
~~~
広告の取得を開始します。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど  
※load実行中にも関わらず、重複実行しても無視されます。
***

#### isReady
~~~c++
bool isReady()
~~~
広告表示する準備が完了しているか確認します。  
showで広告を表示する直前に、loadが完了（onVampReceive通知）している状態を確認します。

|Returns||
|:--|:--|
|bool|広告を表示する準備が完了していれば**true**、そうでなければ**false**|
***

#### show
~~~c++
void show()
~~~
広告を表示します。※動画が再生されます。
***

#### setVAMPListener
~~~c++
static void setVAMPListener(VAMPListener *listener)
~~~
VAMPListenerクラスを継承したクラスのインスタンスを指定します。指定インスタンスに対してVAMPからのメッセージが通知されます。

|Parameters||
|:--|:--|
|listener|VAMPListenerクラスを継承したクラスのインスタンス|
***

#### setGetCountryCodeListener
~~~c++
static void setGetCountryCodeListener(GetCountryCodeListener *listener)
~~~
GetCountryCodeListenerクラスを継承したクラスのインスタンスを指定します。指定インスタンスに対してgetCountryCodeメソッドの結果が通知されます。

|Parameters||
|:--|:--|
|listener|GetCountryCodeListenerクラスを継承したクラスのインスタンス|

***
## VAMPListener
VAMPからのメッセージを受け取るインタフェースです。メッセージを受け取りたいクラスでこのクラスを継承して適宜メソッドをオーバーライドしてください。

### Methods
#### onVampReceive
~~~c++
virtual void onVampReceive(const char *placementId, const char *adnwName)
~~~
広告表示が可能になると通知されます。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onVampComplete
~~~c++
virtual void onVampComplete(const char *placementId, const char *adnwName)
~~~
動画広告の再生が完了すると通知されます。インセンティブを付与する判定基準となります。  
ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると通知されません。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onVampClose
~~~c++
virtual void onVampClose(const char *placementId, const char *adnwName)
~~~
動画プレーヤー、エンドカードが閉じられたタイミングで通知されます。  
ユーザキャンセルなどの場合も通知されますので、インセンティブ付与はonVampCompleteで判定してください。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onVampFailedToLoad
~~~c++
virtual void onVampFailedToLoad(const char *placementId, int errorCode)
~~~
広告のロード時に発生したエラーが通知されます。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|errorCode|[Error](#error)を参照|
***

#### onVampFailedToShow
~~~c++
virtual void onVampFailedToShow(const char *placementId, int errorCode)
~~~
広告の表示時に発生したエラーが通知されます。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|errorCode|[Error](#error)を参照|
***

#### onVampExpired
~~~c++
virtual void onVampExpired(const char *placementId)
~~~
ロード完了から1時間以内に広告の表示がされなかったときに通知されます。  
この通知を受け取った場合は再度広告のロードからやりなおしてください。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
***

#### onVampLoadStart
~~~c++
virtual void onVampLoadStart(const char *placementId, const char *adnwName)
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### onVampLoadResult
~~~c++
virtual void onVampLoadResult(const char *placementId, bool success, const char *adnwName, const char *msg)
~~~
アドネットワークごとの広告取得結果が通知されます。取得の成功/失敗に関わらず通知されます。

|Parameters||
|:--|:--|
|placementId|広告枠ID|
|success|広告の取得に成功したならば**true**、そうでなければ**false**|
|adnwName|アドネットワーク名|
|msg|失敗時の理由など|

## GetCountryCodeListener
VAMPCocosSDK::getCountryCodeメソッドの結果を受け取るインタフェースです。結果を受け取りたいクラスでこのクラスを継承して適宜メソッドをオーバーライドしてください。

### Methods
#### onVampGetCountryCode
~~~c++
virtual void onVampGetCountryCode(const char *countryCode)
~~~
VAMPCocosSDK::getCountryCodeメソッドの取得結果が通知されます。
​         
|Parameters||
|:--|:--|
|countryCode|2文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）。IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは**"99"**|

## ConfigurationManager
### Methods
#### setConfiguration
~~~c++
static void setConfiguration(const Configuration &config)
~~~
指定した情報でコンフィグレーションを更新します。

|Parameters||
|:--|:--|
|config|[Configuration](#configuration)オブジェクト|

## Configuration
### Members
#### isPlayerCancelable
~~~c++
bool isPlayerCancelable
~~~
動画再生中にキャンセルが可能か設定します。この機能は一部のアドネットワークのみ有効です。  
デフォルトは**false**です。
***

#### playerAlertTitleText
~~~c++
const char *playerAlertTitleText
~~~
キャンセル機能が有効のときに表示するアラートダイアログのタイトルを設定します。この設定は一部のアドネットワークのみ有効です。  
デフォルトは**NULL**です。
***

#### playerAlertBodyText
~~~c++
const char *playerAlertBodyText
~~~
キャンセル機能が有効のときに表示するアラートダイアログの本文を設定します。この設定は一部のアドネットワークのみ有効です。  
デフォルトは**NULL**です。
***

#### playerAlertCloseButtonText
~~~c++
const char *playerAlertCloseButtonText
~~~
キャンセル機能が有効のときに表示するアラートダイアログの終了ボタンのテキストを設定します。この設定は一部のアドネットワークのみ有効です。  
デフォルトは**NULL**です。
***

#### playerAlertContinueButtonText
~~~c++
const char *playerAlertContinueButtonText
~~~
キャンセル機能が有効のときに表示するアラートダイアログの継続視聴ボタンのテキストを設定します。この設定は一部のアドネットワークのみ有効です。  
デフォルトは**NULL**です。
***

## Error
|コード|内容|発生条件（例）|
|---|---|---|
|NotSupportedOsVersion|サポート対象外のOSバージョンです|対応していないOSのバージョンなので、ダイアログでユーザーに広告機能が使えない旨の通知をしてください|
|Unknown|不明なエラー|起動元アプリと接続できなくなりました|
|ServerError|サーバー間通信エラー|広告枠IDが不正、またはアドジェネのサーバーでエラーが発生しているので、お問い合わせください|
|NoAdnetwork|配信可能なアドネットワークがない|アドジェネ管理画面でアドネットワークの配信がONになっていない、またはEU圏からのアクセスの場合（GDPR）発生します|
|NeedConnection|通信不通|ネットワークに接続できない状況（電波状況が悪い、機内モードなど）です。電波状況をご確認ください|
|MediationTimeout|タイムアウト|アドネットワークSDKから返答が得られず、15秒経過した場合発生。デフォルト15秒ですが、setMediationTimeoutで秒数を変更（5秒〜60秒）できます|
|UserCancel|ユーザ都合の途中終了|AdMobなどで動画を途中でキャンセルできる場合に発生します|
|NoAdStock|広告在庫が無い。またはアドネットワーク側エラー|在庫が無いので、再度loadをしてもらう必要があります。連続で発生する場合、時間を置いてからloadをする必要があります。フリクエンシーキャップにかかっている場合があります|
|AdnetworkError|アドネットワークにてエラーが発生した|アドネットワーク側でエラーが発生しました|
|SettingError|設定エラー|パーミッションやGooglePlayServiceライブラリが不足していないかご確認ください|
|NotLoaded|広告のロードが完了していないときに表示しようとした|広告のロードが完了した後にshowメソッドを実行してください|
|InvalidParameter|パラメータが不正|不正なパラメータが設定されています。広告枠IDまたはActivityが不正です|
|FrequencyCapped|フリークエンシーキャップ|設定した視聴回数以上動画を視聴しました。setFrequencyCapで設定した時間以上待てばキャップが解除されます|

## TargetingManager
アドネットワークSDKのユーザ属性ターゲティング機能と連携することが可能です。

<実装例>

~~~c++
using namespace vamp;
using namespace vamp::targeting;

...省略...

auto targeting =Targeting();

// 性別をセットします (Unknown/Male/Female)
targeting.gender = targeting::Female;

// 誕生日をセットします
targeting.birthday.year = 1980;		// 年(西暦)
targeting.birthday.month = 2;		// 月
targeting.birthday.day = 20;		// 日

TargetingManager::setTargeting(targeting);
~~~
対応アドネットワーク: AdMob, nend(v4.0.3以降)

### Methods
#### setTargeting
~~~c++
static void setTargeting(const Targeting &targeting)
~~~
ユーザ属性を設定します。

|Parameters||
|:--|:--|
|targeting|[Targeting](#targeting)オブジェクト|

## Birthday
### Members
#### year
~~~c++
unsigned int year
~~~
誕生日の年を西暦で設定します。
***

#### month
~~~c++
unsigned int month
~~~
誕生日の月を1~12の範囲で設定します。
***

#### day
~~~c++
unsigned int day
~~~
誕生日の日を1~31の範囲で設定します。

## Targeting
### Members
#### gender
~~~c++
Gender gender
~~~
性別を設定します。
***

#### birthday
~~~c++
Birthday birthday
~~~
誕生日を設定します。

## Gender
|コード|内容|
|---|---|
|Unknown|性別不明|
|Male|男性|
|Female|女性|

## UserConsentListener
PrivacySettings::isEUAccessメソッドの結果を受け取るインタフェースです。結果を受け取りたいクラスでこのクラスを継承して適宜メソッドをオーバーライドしてください。

### Methods
#### onVampUserConsentRequired
~~~c++
virtual void onVampUserConsentRequired(bool isRequired)
~~~
EU圏からのアクセスかどうかを通知します。

|Parameters||
|:--|:--|
|isRequired|EU圏からのアクセスならば**true**、そうでなければ**false**|

## PrivacySettings
### Methods
#### setUserConsent
~~~c++
static void setUserConsent(ConsentStatus consentStatus)
~~~
ユーザの同意がある場合はAcceptedをセットします。

|Parameters||
|:--|:--|
|consentStatus|[ConsentStatus](#consentstatus)を参照|
***

#### isEUAccess
~~~c++
static void isEUAccess()
~~~
EU圏内からのアクセスか判定します。  
結果はUserConsentListenerを通じて返却されます。このメソッドを呼び出す前にsetUserConsentListenerメソッドでリスナーを登録してください
***

#### setUserConsentListener
~~~c++
static void setUserConsentListener(UserConsentListener *listener)
~~~
UserConsentListenerクラスを継承したクラスのインスタンスを指定します。指定インスタンスに対してisEUAccessメソッドの結果が通知されます。

|Parameters||
|:--|:--|
|listener|UserConsentListenerクラスを継承したクラスのインスタンス|
***

#### setCoppaChildDirected (deprecated)
~~~c++
static void setCoppaChildDirected(bool childDirected);
~~~
特定の年齢未満のユーザからのアクセスかどうかを設定します。  
**YES**に設定した場合はIDFAを送りません。  
COPPA、GDPRでは特定の年齢未満のユーザに対するデータの取り扱いについていくつかの義務が課せられています。  
これらの対象の国のユーザが特定の年齢未満の場合にはYESを設定してください。  
以下のアドネットワークの特定の年齢未満のユーザからのアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、Tapjoy、AppLovin)  
※ v3.1.3から[setChildDirected](#setchilddirected)が追加されたので非推奨

|Parameters||
|:--|:--|
|childDirected|ユーザの年齢が特定の年齢未満かどうか|
***

#### isCoppaChildDirected (deprecated)
~~~c++
static bool isCoppaChildDirected();
~~~
setCoppaChildDirectedで設定した値を取得します。  
※ v3.1.3から[setChildDirected](#setchilddirected)が追加されたので非推奨

|Returns||
|:--|:--|
|bool|setCoppaChildDirectedで設定した値。|
***

#### setChildDirected
~~~c++
static void setChildDirected(bool childDirected);
~~~
特定の年齢未満のユーザからのアクセスかどうかを設定します。  
**YES**に設定した場合はIDFAを送りません。  
COPPA、GDPRでは特定の年齢未満のユーザに対するデータの取り扱いについていくつかの義務が課せられています。  
これらの対象の国のユーザが特定の年齢未満の場合にはYESを設定してください。  
以下のアドネットワークの特定の年齢未満のユーザからのアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、Tapjoy、AppLovin)  

|Parameters||
|:--|:--|
|childDirected|ユーザの年齢が特定の年齢未満かどうか|
***

#### isChildDirected
~~~c++
static bool isChildDirected();
~~~
setChildDirectedで設定した値を取得します。

|Returns||
|:--|:--|
|bool|setChildDirectedで設定した値。|
***

#### setUnderAgeOfConsent
~~~c++
static void setUnderAgeOfConsent(UnderAgeOfConsent underAgeOfConsent);
~~~
GDPRの対象ユーザで特定の年齢未満であるかどうかを設定します。  
以下のアドネットワークと連動します。  
(AdMob、AppLovin、Tapjoy)  

|Paremeters||
|:--|:--|
|underAgeOfConsent|同意年齢未満のユーザかどうか|
***

## UnderAgeOfConsent
|コード|内容|
|---|---|
|Unknown|不明（同意年齢未満かどうか不明）|
|True|同意年齢未満のユーザ|
|False|同意年齢未満でないユーザ|
***

## ConsentStatus
|コード|内容|
|---|---|
|Unknown|不明（ユーザが同意も拒否もしていない状態）|
|Accepted|ユーザが同意した|
|Denied|ユーザが拒否した|

## FrequencyCap
### Methods
#### setFrequencyCap
~~~c++
static void setFrequencyCap(const char *placementId, unsigned int impressions, unsigned int minutes)
~~~
指定したい時間内に何回広告を表示するかを設定します。

|Parameters||
|:--|:--|
|placementId|フリークエンシーキャップを設定する広告枠ID|
|impressions|視聴制限回数(1以上の値で設定可能)|
|minutes|次に視聴回数がリセットされるまでの制限時間(分)。(1分〜1440分の間で設定可能)|
***

#### clearFrequencyCap
~~~c++
static void clearFrequencyCap(const char *placementId)
~~~
フリークエンシーキャップを解除します。

|Parameters||
|:--|:--|
|placementId|視聴回数をリセットする広告枠ID|
***

#### isFrequencyCapped
~~~c++
static bool isFrequencyCapped(const char *placementId)
~~~
キャップにかかっていたらtrueを返します。

|Parameters||
|:--|:--|
|placementId|キャップにかかっているか確認する広告枠ID|

|Returns||
|:--|:--|
|bool|キャップにかかっているなら**true**、かかっていなければ**false**|
***

#### getFrequencyCappedStatus
~~~c++
static FrequencyCappedStatus getFrequencyCappedStatus(const char *placementId)
~~~
キャップ状況を返します。

|Parameters||
|:--|:--|
|placementId|フリークエンシーキャップの状態を取得する広告枠ID|

|Returns||
|:--|:--|
|FrequencyCappedStatus|[FrequencyCappedStatus](#frequencycappedstatus)オブジェクト|
***

#### resetFrequencyCap
~~~c++
static void resetFrequencyCap(const char *placementId)
~~~
指定した広告枠IDのフリークエンシーキャップの設定を解除します。

|Parameters||
|:--|:--|
|placementId|フリークエンシーキャップ機能を無効にする広告枠ID|
***

#### resetFrequencyCapAll
~~~c++
static void resetFrequencyCapAll()
~~~
全ての広告枠IDのフリークエンシーキャップの設定を解除します。

## FrequencyCappedStatus
### Members
#### isCapped
~~~c++
bool isCapped
~~~
キャップにかかっているか。
***

#### impressionLimit
~~~c++
unsigned int impressionLimit
~~~
現在設定されている試聴制限回数。
***

#### timeLimit
~~~c++
unsigned int timeLimit
~~~
現在設定されている制限時間。この時間が経過すると、視聴回数はリセットされます。
***

#### impressions
~~~c++
unsigned int impressions
~~~
現在の視聴回数。
***

#### remainingTime
~~~c++
unsigned int remainingTime
~~~
キャップにかかっている場合、次に試聴回数がリセットされるまでの残り時間。
***

Java Docs for Android
===

## VAMPCocos2dx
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
