# HJXIcon/YiTuiYun — Reimplementation Specification

- **Rank**: 76
- **Repository**: `HJXIcon/YiTuiYun`
- **URL**: https://github.com/HJXIcon/YiTuiYun
- **Commit / Snapshot**: `b6d700d8905f8929e180f662392058d8f349906d` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`YiTuiYun` is a dual-project iOS Objective-C client repository (MIT license, `LICENSE`) supporting a two-sided field-promotion, task-dispatch, and staffing platform for both individual workers (`个人端`) and enterprise employers (`企业端`). The repository co-locates two independent Xcode workspaces:

1. **`yituiyun` (primary MVC client)**: Delivers resolution-aware launch buffering, remote onboarding carousels, timed splash advertisements, mobile-number and ShareSDK social authentication, OAuth account binding, SMS password recovery, role-segmented registration with referrer lookup, legal agreement rendering, GPS and two-level region city picking, home project search and details, PDF and image viewers, task hall dispatch, cloud square recommendations, wallet and insurance modules, and push-notification routing.
2. **`Easy` (`Easy用人` companion staffing client)**: Provides a CocoaPods-managed iOS architecture organized around reusable MVVM base classes (`EBaseViewModel`, `EBaseViewController`), UIKit categories, QR scanning (`EScanViewController`), date picking (`JXDatePickerView`), and popover menus (`EPopView`).

**Explicit non-goals**: Neither project implements a server-side backend, persistent SQL database, or command-line tool. All account persistence, SMS dispatch, region linkage trees, and push delivery rely on external PHP RPC endpoints (`api.php`) and third-party mobile SDK services.

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 11,034,123 bytes of source code dominated by Objective-C (9,415,660 bytes across 714 files), C (1,315,313 bytes across 1,066 files), and C++ (271,424 bytes), plus small Rust, JavaScript, and HTML assets. Target runtimes are iOS 8.1+ for `yituiyun` (`yituiyun/Podfile`) and iOS 9.0+ for `Easy` (commented platform directive in `Easy用人/Podfile`), built with Xcode workspaces and CocoaPods. System frameworks include `UIKit`, `Foundation`, and `UserNotifications`.

| Dependency | Target Manifest or Module | Version Constraint | Role |
| :--- | :--- | :--- | :--- |
| `AFNetworking` | `Easy用人/Podfile` | `~> 3.1.0` | HTTP session networking |
| `PPNetworkHelper` | `Easy用人/Podfile` | `~> 0.8.0` | Networking cache and reachability wrapper |
| `Masonry` | `Easy用人/Podfile` | `~> 1.0.2` | Programmatic Auto Layout constraints |
| `SDWebImage` | `Easy用人/Podfile`, `GuideViewController.m` | `~> 4.1.0` | Async remote image fetch and caching |
| `YYImage` | `Easy用人/Podfile` | `~> 1.0.4` | Animated and high-speed image decoding |
| `MJRefresh` | `Easy用人/Podfile` | `~> 3.1.12` | Pull-to-refresh and pagination controls |
| `MJExtension` | `Easy用人/Podfile`, `MainViewController.m` | `~> 3.0.13` | JSON model mapping and `MJWeakSelf` |
| `UITableView+FDTemplateLayoutCell` | `Easy用人/Podfile` | `~> 1.6` | Dynamic table cell height caching |
| `MBProgressHUD` | `Easy用人/Podfile` | `~> 1.0.0` | View-scoped loading indicators |
| `SVProgressHUD` | `Easy用人/Podfile`, `BufferViewController.m` | `~> 2.2.2` | Global loading and error status overlays |
| `SDCycleScrollView` | `Easy用人/Podfile` | `~> 1.74` | Auto-scrolling banner carousel |
| `JXPageView` | `Easy用人/Podfile` | `~> 1.1.2` | Multi-tab paging container |
| `JTSImageViewController` | `Easy用人/Podfile` | `~> 1.5.1` | Interactive fullscreen image preview |
| `BAButton` | `Easy用人/Podfile` | `~> 2.6.5` | Custom icon-and-label button layouts |
| `IQKeyboardManager` | `Easy用人/Podfile` | `~> 5.0.6` | Automatic keyboard scroll avoidance |
| `JXQRScan` | `Easy用人/Podfile` | `~> 1.0.5` | QR code capture for `EScanViewController` |
| `WechatOpenSDK` | `Easy用人/Podfile` | Unpinned | WeChat social login and sharing |
| `JPFPSStatus` | `Easy用人/Podfile` | `~> 0.1` | Runtime frame-rate status bar overlay |
| `UMengUShare` | `Easy用人/Podfile` (commented) | Optional subspecs | Share UI, WeChat, QQ, Email, SMS |
| `JPUSHService` | `MainViewController.m` | Linked in `yituiyun` | Remote push tags and alias routing |
| `BMKLocationService`, `BMKGeoCodeSearch` | `BufferViewController.m`, `ChooseCityViewController.m` | Linked in `yituiyun` | Baidu GPS positioning and reverse geocoding |
| `ShareSDK` (`SSDKUser`) | `LoginViewController.m` | Linked in `yituiyun` | Third-party OAuth identity acquisition |

## 3. Architecture, Directory Layout, and Module Structure

The two applications adopt distinct client architectures:

- **`yituiyun` (Classic MVC)**: View controllers directly coordinate UIKit frame layouts (using screen macros `ZQ_Device_Width`, `ZQ_Device_Height`, `ZQ_RECT_CREATE`, and `kUIColorFromRGB`), invoke networking singletons (`HFRequest` and `XKNetworkManager`), and persist session models through `ZQ_AppCache`. Tab hierarchies adapt dynamically to user identity (`KNMineController` and `TaskHallViewController` for personal accounts versus `FXCompanyMineController` and `TaskHallEnterpriseViewController` for enterprises).
- **`Easy` (Layered MVVM Base)**: Isolates shared networking identifiers (`EApiRequestNames`), constants (`EConst`), reusable view models (`EBaseViewModel`), base controllers, UIKit categories, and self-contained widgets (`EPopView`, `JXDatePickerView`).

| Subsystem | Grounded File Paths | Responsibility |
| :--- | :--- | :--- |
| Root Metadata | `README.md`, `LICENSE`, `.gitignore` | Project title, MIT license, VCS ignores |
| `yituiyun` Build & Tests | `yituiyun/Podfile`, `yituiyun/yituiyun copy-Info.plist`, `yituiyun/yituiyun.xcodeproj/project.pbxproj`, `yituiyun/yituiyun.xcworkspace/contents.xcworkspacedata`, `yituiyun/yituiyunTests/Info.plist`, `yituiyun/yituiyunTests/yituiyunTests.m` | iOS 8.1 workspace, plist config, XCTest target |
| `yituiyun` Launch & Guide | `yituiyun/yituiyun/Controllers/GuideVC/BufferViewController.m`, `yituiyun/yituiyun/Controllers/GuideVC/GuideViewController.m`, `yituiyun/yituiyun/Controllers/GuideVC/GuideCell.m`, `yituiyun/yituiyun/Controllers/GuideVC/AdvertisingViewController.m` | Splash bootstrap, Baidu location init, remote onboarding carousel, timed splash ad |
| `yituiyun` Auth & Onboarding | `yituiyun/yituiyun/Controllers/LoginVC/LoginViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/ForgotPasswordVC/ForgetViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/RegisterController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/IdentityChooseViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/ThirdPartyChooseController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/AssociateViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/AgreementViewController.m` | Credential and OAuth login, SMS reset, role selection, OAuth binding, signup with referrer, HTML service agreements |
| `yituiyun` Main Shell & Discovery | `yituiyun/yituiyun/Controllers/MainViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomePageViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ChooseCityViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ChooseOtherCityViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/FuJinZhiJianVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomeMiddleLabelVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomeSearchProjectVcView.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ProjectDetailViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/PdfShowVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/PushWebViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ShowImageViewController.m` | Tab-bar root, logout teardown, GPS city picker, nearby discovery, search, project detail, PDF, web, and image viewers |
| `yituiyun` Main Models & Views | `yituiyun/yituiyun/Controllers/MainVC/Model/HFNeighboursTitleModel.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/ImageVo.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/ProjectModel.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/homeTableModel.m`, `yituiyun/yituiyun/Controllers/MainVC/View/ChooseCityCell.m`, `yituiyun/yituiyun/Controllers/MainVC/View/FirstProjectOrTaskDetailCell.m` | Home feed models, image value objects, city and project detail table cells |
| `Easy` Project & Entry | `Easy用人/Podfile`, `Easy用人/Easy.xcodeproj/project.pbxproj`, `Easy用人/Easy.xcworkspace/contents.xcworkspacedata`, `Easy用人/Easy/Classes/Other/main.m`, `Easy用人/Easy/Classes/Other/AppDelegate.m`, `Easy用人/Easy/Classes/Main/ENavigationController.m`, `Easy用人/Easy/Classes/Main/ETabBarViewController.m`, `Easy用人/Easy/Classes/Main/EScanViewController.m` | CocoaPods workspace, C `main`, app delegate, root nav and tab controllers, QR scanner |
| `Easy` Base & Utilities | `Easy用人/Easy/Classes/Commons/Base/EApiRequestNames.m`, `Easy用人/Easy/Classes/Commons/Base/EConst.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseViewModel.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseTableViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseCollectionViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseTableViewCell.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseView.m` | Shared API names, constants, MVVM base view model, reusable base views and controllers |
| `Easy` Categories & Instruments | `Easy用人/Easy/Classes/Commons/Category/NSString+JXExtension.m`, `Easy用人/Easy/Classes/Commons/Category/UIBarButtonItem+Item.m`, `Easy用人/Easy/Classes/Commons/Category/UIButton+Size.m`, `Easy用人/Easy/Classes/Commons/Category/UIColor+Extension.m`, `Easy用人/Easy/Classes/Commons/Category/UIImage+Image.m`, `Easy用人/Easy/Classes/Commons/Category/UITableView+NoData.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+Extension.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+Placeholder.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+masonry.m`, `Easy用人/Easy/Classes/Commons/Category/UIViewController+EHint.m`, `Easy用人/Easy/Classes/Commons/Category/UIViewController+HUD.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopAction.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopTableViewCell.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopView.m`, `Easy用人/Easy/Classes/Commons/Instrument/JXDatePickerView/JXDatePickerView.m` | String, color, image, layout, empty-table, HUD, and hint extensions; popover menu and date picker |

## 4. Entry Points and Execution Flow

Both targets launch through standard iOS `UIApplicationMain` pipelines:

- **`Easy` target**: Starts in `Easy用人/Easy/Classes/Other/main.m`, hands lifecycle events to `Easy用人/Easy/Classes/Other/AppDelegate.m`, and installs `ETabBarViewController` wrapping `ENavigationController` stacks (with `EScanViewController` handling QR capture).
- **`yituiyun` target**: `AppDelegate` orchestrates root-window transitions across launch buffering, onboarding, advertisements, authentication, and the primary tab container:

```text
App Launch -> AppDelegate -> BufferViewController (launch image + BMKLocationService)
  |-- First launch --------> GuideViewController -> GET AppGuideRequestURL (cid=2)
  |                          -> horizontal GuideCell pager -> buttonClick
  |                          -> ZQ_AppCache guest (userID="0", identity="6")
  |                          -> MainViewController
  |-- Active splash ad ----> AdvertisingViewController (initWithDic:)
  |                          -> 1s timerFireMethod countdown
  |                          |-- skip or timeout -> [appDelegate loginHomePage]
  |                          |-- ad tap ----------> [appDelegate loginAdvertising:dic]
  |-- Normal launch -------> MainViewController (HomePage, TaskHall, CloudSquare, Mine)
                             |-- Push deep links -> PushWebView, Wallet, Needs, TaskDetail, InsureTask
                             |-- Auth required ---> LoginViewController (init:where)
                             |                      |-- username+password -> api.php?m=login
                             |                      |-- ShareSDK OAuth ----> errno=="4"
                             |                      |   -> ThirdPartyChooseController
                             |                      |      |-- Register -> IdentityChoose -> RegisterController
                             |                      |      |-- Bind ----> AssociateViewController -> my.saveInfo
                             |-- Logout alert ----> LogoutAlterView -> clear JPush + reset ZQ_AppCache
```

In `MainViewController`, tab composition depends on the cached role: `HomePageViewController`, `TaskHallViewController` (or `TaskHallEnterpriseViewController`), `CloudSquareViewController`, and either `KNMineController` (personal) or `FXCompanyMineController` (enterprise). `LoginViewController` accepts an `NSInteger where` parameter; when `where == 1`, `loginConfiguration:` constructs a fresh `MainViewController` and assigns both `appDelegate.viewController` and `appDelegate.window.rootViewController`.

## 5. Core Data Models, Schemas, and State

Client state spans persistent session cache (`ZQ_AppCache`), transient OAuth and registration flow state, remote JSON payloads, and main-feed domain models.

| Model or State Store | Primary Fields & Types | Invariants & Persistence |
| :--- | :--- | :--- |
| `UserInfoModel` (via `ZQ_AppCache`) | `userID` (`NSString`), `identity` (`NSString`) | Persisted via `[ZQ_AppCache save:model]`, retrieved via `[ZQ_AppCache userInfoVo]`. Unauthenticated guest sentinel is strictly `userID = "0"` and `identity = "6"`. |
| OAuth Carry-Forward Context | `openId`, `loginType`, `nickname`, `avatar` (or `headimgurl`), `where` (`NSInteger`), `identity` (`NSString`) | Passed immutably across initializers from `LoginViewController` to `ThirdPartyChooseController`, `AssociateViewController`, `IdentityChooseViewController`, and `RegisterController`. |
| Registration & Referrer State | `textFieldPhoneNumber`, `textFieldOne`, `textFieldCode`, `code`, `recommandTel`, `ID`, `uModelid`, `gouBtn` | Referrer phone edits trigger `recommandTelTextChange:` to resolve referrer `iconView`, `nameLabel`, `ID`, and `uModelid`. Agreement toggle (`gouBtn`) gates submission. |
| Onboarding Slide Item | `imgurl` (`NSString`) inside `dict[@"rst"]` array | Relative paths normalized via `[NSString imagePathAddPrefix:]`; decoded with `EMSDWebImageCacheMemoryOnly`. |
| Splash Ad Payload (`AdvertisingViewController.dic`) | `imgLink` (`UIImage` or asset value), `problemsTimer` (`int`) | `problemsTimer` decrements by 1 each second until `0`, triggering fade-out and home transition. |
| Administrative Region Record | `linkageid` (`NSString`), parent `superDic` (`NSDictionary`), `positioningString`, `GPSArray`, `dataArray` | Two-level tree rooted at `keyid = "1"`, `parentid = "0"`; child queries pass `parentid = _superDic[@"linkageid"]`. |
| Main Feed Domain Models | `ProjectModel`, `homeTableModel`, `HFNeighboursTitleModel`, `ImageVo` | Declared in `yituiyun/yituiyun/Controllers/MainVC/Model/ProjectModel.m`, `homeTableModel.m`, `HFNeighboursTitleModel.m`, and `ImageVo.m` to back `HomePageViewController`, `ProjectDetailViewController`, and `FirstProjectOrTaskDetailCell`. |

```objc
// Core client session and API envelope contracts
@interface UserInfoModel : NSObject
@property (nonatomic, copy) NSString *userID;   // @"0" when guest or logged out
@property (nonatomic, copy) NSString *identity; // @"6" when guest; role-specific when authenticated
@end

// Standard PHP RPC response envelope (HFRequest)
// Success: { "errno": "0", "rst": { ... } }
// OAuth unbound account: { "errno": "4", "errmsg": "..." }
// Agreement exception (api.php?m=data.contents):
// Success: { "errno": 1, "userAgreement": "<html>...</html>", "errmsg": "..." }

// Onboarding slide response envelope (XKNetworkManager, raw NSData -> NSJSONSerialization)
// { "rst": [ { "imgurl": "relative_or_full_path" }, ... ] }
```

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

The repository exposes no CLI binary and hosts no inbound network listeners. All network contracts are outbound HTTP calls built by concatenating the compile-time host constant `kHost` with PHP action query parameters (illustrated below with `https://api.example.com` representing `kHost`), alongside `AppGuideRequestURL`.

### Outbound HTTP RPC Contracts (`yituiyun`)

| Endpoint (Example Host for `kHost`) | Client Wrapper & Caller | Request Parameters | Response Contract & Status Codes |
| :--- | :--- | :--- | :--- |
| `GET https://api.example.com/guide` (`AppGuideRequestURL`) | `XKNetworkManager` `GETDataFromUrlString:parameters:progress:success:` (`GuideViewController.m`) | `cid = 2` (number) | Raw `NSData` parsed via `NSJSONSerialization`; `rst` array of `{imgurl}` |
| `https://api.example.com/api.php?m=login` | `HFRequest` `requestWithUrl:parameters:success:` (`LoginViewController.m`) | `username` (phone), `password` | `errno == "0"` authenticated; `errno == "4"` triggers OAuth binding in `loginConfiguration:` |
| `https://api.example.com/api.php?m=login.send_pcode` | `HFRequest` (`ForgetViewController.m`, `RegisterController.m`) | `mobile` (11-digit phone), `t = "2"` (password reset) | `errno == "0"` SMS dispatched; payload in `rst` |
| `https://api.example.com/api.php?m=user.updatePassword` | `HFRequest` (`ForgetViewController.m`) | `mobile`, `password` | `errno == "0"` password updated |
| `https://api.example.com/api.php?m=my.saveInfo` | `HFRequest` (`AssociateViewController.m`) | `uid`, `uModelid`, `wxUid` (`_openId`) | `errno == "0"` WeChat OAuth bound to existing account |
| `https://api.example.com/api.php?m=data.contents` | `HFRequest` (`AgreementViewController.m`) | `nil` | Integer `[errno intValue] == 1` returns `userAgreement` HTML; else displays `errmsg` |
| `https://api.example.com/api.php?m=linkage.get` | `HFRequest` (`ChooseCityViewController.m`, `ChooseOtherCityViewController.m`) | `keyid = "1"`, `parentid = "0"` (provinces) or `linkageid` (cities) | Hierarchical administrative region list |

### Native SDK and Internal Delegate Protocols

| Interface | Defining Module or SDK | Signature or Callback | Purpose |
| :--- | :--- | :--- | :--- |
| `JPUSHService` | `MainViewController.m` | `setTags:[NSSet set] alias:@"" callbackSelector:nil object:nil` | Unbind device push routing on logout |
| `BMKLocationService` | `BufferViewController.m`, `ChooseCityViewController.m` | `didUpdateBMKUserLocation:(BMKUserLocation *)userLocation` | Acquire GPS coordinates for location and city lookup |
| `BMKGeoCodeSearch` | `ChooseCityViewController.m` | `searcher` lazy getter | Reverse-geocode coordinates into city names |
| `ShareSDK` | `LoginViewController.m` | `thirdPartyLoginLocalServer:(SSDKUser *)user WithLoginType:(NSString *)loginType` | Forward OAuth profile (`openId`, `nickname`, `headimgurl`) to backend |
| `AppDelegate` Routing | `AdvertisingViewController.m`, `LoginViewController.m` | `loginHomePage`, `loginAdvertising:(NSDictionary *)dic` | Swap root window to main shell or open ad landing target |
| `GuideCell` Delegate | `GuideCell.m`, `GuideViewController.m` | `buttonClick` | Complete onboarding carousel and initialize guest cache |
| `Easy` API Registry | `Easy用人/Easy/Classes/Commons/Base/EApiRequestNames.m` | Centralized endpoint string constants | Decouple request paths from `Easy` view models |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Launch Image Selection and Remote Onboarding Carousel

Both `BufferViewController` (`yituiyun/yituiyun/Controllers/GuideVC/BufferViewController.m`) and `GuideViewController` (`yituiyun/yituiyun/Controllers/GuideVC/GuideViewController.m`) insert a full-bounds background `UIImageView` at view index `0` selected deterministically by device-dimension macros:

- `iPhone6P` maps to asset `"1242_2208"`
- `iPhone6` maps to asset `"750_1334"`
- `iPhone5` maps to asset `"640_1136"`
- `iPhone4` maps to asset `"640_960"`

`GuideViewController` executes `setupRequest` showing `[SVProgressHUD showWithStatus:@"加载中"]`, fetches slide metadata (`cid = 2`), assigns `self.datas = dict[@"rst"]`, and builds a zero-spacing, non-bouncing horizontal `UICollectionView` (`itemSize = (ZQ_Device_Width, ZQ_Device_Height)`). Each `GuideCell` (reuse identifier `showImageView`) scales its image via `UIViewContentModeScaleAspectFit`, loads `imagePathAddPrefix:` URLs with placeholder `"moren"` and `EMSDWebImageCacheMemoryOnly` (computing progress as `receivedSize * 1.0f / expectedSize`), and positions an initially hidden clear tap button across the lower-center `20%` of the viewport (`x = 0.25 * W`, `y = 0.8 * H`, `w = 0.5 * W`, `h = 0.2 * H`). Tapping the final slide invokes `login:` -> delegate `buttonClick`, writing the guest `UserInfoModel` (`userID = "0"`, `identity = "6"`) into `ZQ_AppCache` before presenting `MainViewController`.

### 7.2 Splash Advertisement Timer State Machine

`AdvertisingViewController` (`yituiyun/yituiyun/Controllers/GuideVC/AdvertisingViewController.m`) overlays a top-right skip button (`frame = (ZQ_Device_Width - 100, 40, 80, 30)`, background `"translucent"`) over a user-interaction-enabled fullscreen `UIImageView` loaded from `_dic[@"imgLink"]`. On every 1-second `timerFireMethod:` tick:

1. Decrement `self.problemsTimer` and render `timelabelF.text`.
2. When `problemsTimer > 0`, remain visible.
3. When `problemsTimer == 0`, call `[_timerCode invalidate]`, run a `1.0s` `UIView` opacity animation setting `self.view.alpha = 0`, and on completion call `[appDelegate loginHomePage]`.
4. If the user taps skip (`buttonClick`), call `[appDelegate loginHomePage]`, invalidate `_timerCode`, and assign `_timerCode = nil`. If the user taps the ad (`button1Click`), call `[appDelegate loginAdvertising:_dic]`, invalidate `_timerCode`, and assign `_timerCode = nil`.

### 7.3 Authentication, OAuth Account Binding, and Registration Flow

```text
function submitLogin(phone, password, where):
  endEditing(); showHud("登录中...")
  resp = HFRequest(kHost + "api.php?m=login", {username: phone, password: password})
  hideHud()
  if resp["errno"] == "0":
    loginConfiguration(resp, where)

function loginConfiguration(dic, where):
  if where == 1:
    appDelegate.viewController = appDelegate.window.rootViewController = MainViewController()
  else if dic["errno"] == "4": // OAuth identity not yet bound
    push ThirdPartyChooseController(openId, nickname, headimgurl, loginType)
      |-- on registerButtonClick -> push IdentityChooseViewController(where, oauth...)
      |     |-- bdButtonClick (个人端) or qyButtonClick (企业端)
      |     --> push RegisterController(where, oauth..., identity)
      |-- on associatedButtonClick -> push AssociateViewController(oauth...)
            |-- loginButtonClick: verify existing phone + password -> userDic
            --> updateInformation(userDic):
                HFRequest(kHost + "api.php?m=my.saveInfo",
                          {uid: userDic["uid"], uModelid: userDic["uModelid"], wxUid: openId})
```

All login, reset, association, and registration forms attach a single-finger, single-tap gesture recognizer (`cancelsTouchesInView = NO`) wired to `buttonPressedKeybordHidden` so tapping outside inputs resigns the keyboard without blocking button events. Navigation bars across the auth flow use a translucent white bar (`imageWithColor:[UIColor whiteColor]`), an empty shadow image, a red back arrow (`"backRed"`), and `17pt` `Helvetica-Bold` titles in coral-red `0xf16156`.

### 7.4 SMS Verification Cooldown and Password Reset

In `ForgetViewController` (`yituiyun/yituiyun/Controllers/LoginVC/ForgotPasswordVC/ForgetViewController.m`) and `RegisterController` (`yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/RegisterController.m`), requesting an SMS verification code via `keyboardHidden:` follows a strict sequence:

1. Resign first responder on phone, password, and SMS code text fields.
2. Validate `_textFieldPhoneNumber.text.length >= 11` and `![ZQ_CommonTool isEmpty:_textFieldPhoneNumber.text]`; on failure, show `[ZQ_UIAlertView showMessage:@"请输入11位手机号" cancelTitle:@"确定"]` and abort.
3. Lock the resend button (`button.userInteractionEnabled = NO`) and schedule a 1-second repeating `NSTimer` firing `timerFireMethod:` until `getNewCode` re-enables requests.
4. Call `sendRequestGetSMS` (`api.php?m=login.send_pcode` with `mobile` and `t = "2"` for recovery) and store verification state from `responseObject[@"rst"]`.
5. On submit (`buttonPressedClickStatus:` -> `modifyConfiguration:`), post `mobile` and `password` (`textFieldOne.text`) to `api.php?m=user.updatePassword` and check `errno == "0"`.

### 7.5 Agreement HTML Entity Decoding and WebView Hardening

`AgreementViewController` (`yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/AgreementViewController.m`) toggles its title via `self.isUserUse` (`"用户服务协议"` versus `"平台服务协议"`) and mounts a non-bouncing `UIWebView` starting at `y = 65`. In `loadWebPageWithString:`, server-returned HTML-escaped text is first decoded by initializing an `NSAttributedString` with `NSUnicodeStringEncoding` and `NSDocumentTypeDocumentAttribute: NSHTMLTextDocumentType`, assigning it to a temporary `UILabel` to read `myLabel.text`, and passing the resulting HTML string into `[_web loadHTMLString:html_str baseURL:nil]`. On `webViewDidFinishLoad:`, it hides the HUD and evaluates JavaScript setting `document.documentElement.style.webkitUserSelect='none';` to disable text selection and copy callouts.

### 7.6 Two-Level City Picker and Atomic Logout

`ChooseCityViewController` (`yituiyun/yituiyun/Controllers/MainVC/Controller/ChooseCityViewController.m`) lazily instantiates `BMKLocationService` (`locaserver`) and `BMKGeoCodeSearch` (`searcher`) to populate `GPSArray` and `positioningString`, while simultaneously loading top-level provinces via `api.php?m=linkage.get` (`keyid = "1"`, `parentid = "0"`). Selecting a province pushes `ChooseOtherCityViewController` (`initWithCity:`), which queries child cities using `parentid = _superDic[@"linkageid"]`.

On session logout inside `MainViewController` (`yituiyun/yituiyun/Controllers/MainViewController.m`), `_logoutView` (`LogoutAlterView`) executes its confirmation block (`l_block`) atomically: clear JPush tags and alias (`setTags:[NSSet set] alias:@""`), load `[ZQ_AppCache userInfoVo]`, overwrite `userID = @"0"` and `identity = @"6"`, and persist via `[ZQ_AppCache save:model]`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Surfaces

| Configuration Point | Location | Role |
| :--- | :--- | :--- |
| `kHost`, `AppGuideRequestURL` | Global macros used across `yituiyun` `core_modules` | Base RPC host URL and onboarding carousel URL |
| `EConst`, `EApiRequestNames` | `Easy用人/Easy/Classes/Commons/Base/EConst.m`, `Easy用人/Easy/Classes/Commons/Base/EApiRequestNames.m` | Shared constants and endpoint names for `Easy` |
| App & Test Info Plists | `yituiyun/yituiyun copy-Info.plist`, `yituiyun/yituiyunTests/Info.plist` | Bundle metadata, ATS, URL schemes, and test bundle settings |
| Pod Specifications | `Easy用人/Podfile`, `yituiyun/Podfile` | iOS deployment targets (`9.0` commented, `8.1`) and pod versions |

### Error Taxonomy and Protocol Inconsistencies

- **Divergent `errno` success semantics**: Authentication, SMS, password reset, and account binding endpoints check string equality `[responseObject[@"errno"] isEqualToString:@"0"]` (with `"4"` denoting unbound OAuth identity), whereas `api.php?m=data.contents` in `AgreementViewController` checks integer `[responseObject[@"errno"] intValue] == 1` and surfaces `responseObject[@"errmsg"]` via `ZQ_UIAlertView`. Any reimplementation must preserve this per-endpoint distinction or version the backend API.
- **Validation and HUD feedback**: Client-side checks (such as 11-digit mobile validation via `ZQ_CommonTool`) present modal alerts (`ZQ_UIAlertView`), while network failures dismiss active HUDs (`hideHud` or `[SVProgressHUD dismiss]`) and surface status messages (`showErrorMess:` via `SVProgressHUD`).

### Edge Cases and Modernization Risks

1. **Smart quotes in `yituiyun/Podfile`**: The manifest contains typographic curly quotes (`platform :ios,’8.1’` and `target ‘yituiyun’`), which cause Ruby CocoaPods syntax failures unless replaced with standard ASCII single quotes.
2. **Commented agreement fetch**: `AgreementViewController` comments out `[self getAgreement]` inside `viewDidLoad`; reimplementations should ensure either `getAgreement` is triggered explicitly or pre-fetched HTML is injected.
3. **Device-macro launch artwork gap**: The `iPhone4`, `iPhone5`, `iPhone6`, and `iPhone6P` `if-else` chain in `BufferViewController` and `GuideViewController` omits an `else` fallback, leaving modern screen resolutions with a blank background unless a default image is supplied.
4. **Deprecated iOS APIs and transport security**: The 2018 codebase uses `UIWebView`, `UIAlertView`, and plaintext `password` form fields. Modern iOS builds must replace `UIWebView` with `WKWebView`, replace `UIAlertView` with `UIAlertController`, enforce HTTPS via App Transport Security, and invalidate all `NSTimer` instances (`AdvertisingViewController`, `ForgetViewController`, `RegisterController`) in `viewWillDisappear:` to prevent retain cycles.
5. **Dual-target packaging**: Both applications deploy as separate iOS IPA bundles signed via their respective Xcode workspaces (`Easy用人/Easy.xcworkspace/contents.xcworkspacedata` and `yituiyun/yituiyun.xcworkspace/contents.xcworkspacedata`).

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Test Commands

```bash
# 1. Install CocoaPods dependencies for Easy
cd "Easy用人" && pod install

# 2. Build Easy workspace for iOS Simulator
xcodebuild -workspace Easy.xcworkspace -scheme Easy -sdk iphonesimulator build

# 3. Normalize smart quotes in yituiyun Podfile to ASCII single quotes before running CocoaPods
cd "yituiyun" && pod install

# 4. Build and run XCTest suite (backed by yituiyunTests.m)
xcodebuild -workspace yituiyun.xcworkspace -scheme yituiyun -sdk iphonesimulator test
```

### Ordered Reimplementation Steps

1. **Establish shared core primitives**: Define `kHost`, `AppGuideRequestURL`, screen-layout macros, `HFRequest`, `XKNetworkManager`, `UserInfoModel`, and `ZQ_AppCache` (enforcing the `userID = "0"`, `identity = "6"` guest invariant).
2. **Implement launch and onboarding pipeline**: Build `BufferViewController` (with default fallback splash image and `BMKLocationService`), `GuideViewController` and `GuideCell` (`AppGuideRequestURL`, `cid = 2`), and `AdvertisingViewController` (1-second countdown, fade-out, skip, and tap actions).
3. **Implement authentication and account linking**: Build `LoginViewController`, `ForgetViewController` (11-digit validation, SMS timer lock, `send_pcode` with `t = "2"`, `updatePassword`), `ThirdPartyChooseController` (`errno == "4"` fork), `AssociateViewController` (`my.saveInfo` with `wxUid`), `IdentityChooseViewController` (personal versus enterprise), `RegisterController` (referrer lookup and agreement toggle), and `AgreementViewController` (HTML decoding and selection lock).
4. **Build root tab shell and logout teardown**: Implement `MainViewController` switching between `KNMineController` and `FXCompanyMineController` (plus `TaskHallViewController` and `TaskHallEnterpriseViewController`), push-notification deep links, and `LogoutAlterView` clearing `JPUSHService` tags and alias plus resetting `ZQ_AppCache`.
5. **Implement discovery and region modules**: Build `ChooseCityViewController` and `ChooseOtherCityViewController` (`linkage.get` + Baidu geocoding), `HomePageViewController`, `ProjectDetailViewController`, `HomeSearchProjectVcView`, `FuJinZhiJianVc`, `PdfShowVc`, `PushWebViewController`, `ShowImageViewController`, and their backing models and cells.
6. **Reimplement `Easy` companion foundation**: Recreate `Easy` entry (`main.m`, `AppDelegate.m`), `ENavigationController`, `ETabBarViewController`, `EScanViewController` (`JXQRScan`), `EBaseViewModel` and `EBase*` controllers, UIKit categories, `EPopView`, and `JXDatePickerView`.
7. **Verify**: Expand `yituiyun/yituiyunTests/yituiyunTests.m` to cover `errno == "0"`, `errno == "4"`, and `errno == 1` response parsing, SMS timer locking and invalidation, OAuth binding payloads, two-level `linkage.get` traversal, and logout cache reset.

### Grounded Source Provenance

- **Inspected Manifests and Root Files**: `README.md`, `LICENSE`, `.gitignore`, `Easy用人/Podfile`, `yituiyun/Podfile`, `yituiyun/yituiyun copy-Info.plist`, `yituiyun/yituiyunTests/Info.plist`, `yituiyun/yituiyunTests/yituiyunTests.m`, `Easy用人/Easy.xcodeproj/project.pbxproj`, `Easy用人/Easy.xcodeproj/project.xcworkspace/contents.xcworkspacedata`, `Easy用人/Easy.xcworkspace/contents.xcworkspacedata`, `yituiyun/yituiyun.xcodeproj/project.pbxproj`, `yituiyun/yituiyun.xcodeproj/project.xcworkspace/contents.xcworkspacedata`, `yituiyun/yituiyun.xcworkspace/contents.xcworkspacedata`.
- **Inspected Core Implementation Modules**: `yituiyun/yituiyun/Controllers/MainViewController.m`, `yituiyun/yituiyun/Controllers/GuideVC/AdvertisingViewController.m`, `yituiyun/yituiyun/Controllers/GuideVC/BufferViewController.m`, `yituiyun/yituiyun/Controllers/GuideVC/GuideCell.m`, `yituiyun/yituiyun/Controllers/GuideVC/GuideViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/LoginViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/ForgotPasswordVC/ForgetViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/AgreementViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/AssociateViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/IdentityChooseViewController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/RegisterController.m`, `yituiyun/yituiyun/Controllers/LoginVC/RegisterVC/ThirdPartyChooseController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ChooseCityViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ChooseOtherCityViewController.m`.
- **Additional Indexed Module Paths**: `Easy用人/Easy/Classes/Other/main.m`, `Easy用人/Easy/Classes/Other/AppDelegate.m`, `Easy用人/Easy/Classes/Main/ENavigationController.m`, `Easy用人/Easy/Classes/Main/ETabBarViewController.m`, `Easy用人/Easy/Classes/Main/EScanViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EApiRequestNames.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseCollectionViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseTableViewCell.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseTableViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseView.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseViewController.m`, `Easy用人/Easy/Classes/Commons/Base/EBaseViewModel.m`, `Easy用人/Easy/Classes/Commons/Base/EConst.m`, `Easy用人/Easy/Classes/Commons/Category/NSString+JXExtension.m`, `Easy用人/Easy/Classes/Commons/Category/UIBarButtonItem+Item.m`, `Easy用人/Easy/Classes/Commons/Category/UIButton+Size.m`, `Easy用人/Easy/Classes/Commons/Category/UIColor+Extension.m`, `Easy用人/Easy/Classes/Commons/Category/UIImage+Image.m`, `Easy用人/Easy/Classes/Commons/Category/UITableView+NoData.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+Extension.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+Placeholder.m`, `Easy用人/Easy/Classes/Commons/Category/UIView+masonry.m`, `Easy用人/Easy/Classes/Commons/Category/UIViewController+EHint.m`, `Easy用人/Easy/Classes/Commons/Category/UIViewController+HUD.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopAction.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopTableViewCell.m`, `Easy用人/Easy/Classes/Commons/Instrument/EPopView/EPopView.m`, `Easy用人/Easy/Classes/Commons/Instrument/JXDatePickerView/JXDatePickerView.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/FuJinZhiJianVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomeMiddleLabelVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomePageViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/HomeSearchProjectVcView.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/PdfShowVc.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ProjectDetailViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/PushWebViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Controller/ShowImageViewController.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/HFNeighboursTitleModel.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/ImageVo.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/ProjectModel.m`, `yituiyun/yituiyun/Controllers/MainVC/Model/homeTableModel.m`, `yituiyun/yituiyun/Controllers/MainVC/View/ChooseCityCell.m`, `yituiyun/yituiyun/Controllers/MainVC/View/FirstProjectOrTaskDetailCell.m`.
- **Key Grounded Symbols**: `MainViewController`, `HomePageViewController`, `TaskHallViewController`, `CloudSquareViewController`, `KNMineController`, `FXCompanyMineController`, `BMKLocationService`, `BMKGeoCodeSearch`, `ChooseCityCell`, `MJWeakSelf`, `initWithDic`, `timerFireMethod`, `buttonClick`, `button1Click`, `localServer`, `startAnimation`, `stopAnimation`, `showErrorMess`, `setupRequest`, `setUpCollectionView`, `login`, `setupNav`, `markView`, `loginLocalServer`, `loginConfiguration`, `thirdPartyButtonClick`, `thirdPartyLoginLocalServer`, `loadStatusView`, `keyboardHidden`, `getNewCode`, `sendRequestGetSMS`, `buttonPressedClickStatus`, `modifyConfiguration`, `getAgreement`, `loadWebPageWithString`, `webViewDidFinishLoad`, `initWithWithOpenId`, `updateInformation`, `initWithWhere`, `bdButtonClick`, `qyButtonClick`, `recommandTelTextChange`, `statusWith`, `isSelectRegister`, `associatedButtonClick`, `initWithPositioningString`, `searcher`, `locaserver`, `setupLocation`, `didUpdateBMKUserLocation`, `initWithCity`, `sendRequestGet`, and `setupTableView`.