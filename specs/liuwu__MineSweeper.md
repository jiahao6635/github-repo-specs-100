# liuwu/MineSweeper — Reimplementation Specification

- **Rank**: 46
- **Repository**: `liuwu/MineSweeper`
- **URL**: https://github.com/liuwu/MineSweeper
- **Commit / Snapshot**: `3e3cecda376d14bbbfc600e9f5d98744b960e3b8` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

`liuwu/MineSweeper` (codenamed "番茄" in `README.md`) is an iOS native social instant-messaging and red-packet group gaming client written primarily in Objective-C, Objective-C++, and C (MIT license). Rather than a standalone single-player board game, the client implements a mobile chat ecosystem centered on private messaging, group game rooms, red-packet distribution and settlement history, contact management, and location sharing.

**Core Capabilities**
- **Real-Time Messaging**: Private (`ConversationType_PRIVATE`), game group (`ConversationType_GROUP`), and aggregated system (`ConversationType_SYSTEM`) conversations backed by RongCloud IM SDK (`RCIM`, `RCIMClient`), including conversation search, paginated message history search, mute, pin-to-top, and message clearing.
- **Red-Packet Social Gameplay**: Custom RongCloud message payloads (`RCRedPacketMessage`, `RCRedPacketGetMessage`), modal red-packet and payment workflows, group join and quit actions, timed message pruning, and paginated red-packet history views.
- **Networking and Cloud Media**: Centralized HTTP client (`BaseModelClient` over `WLNetworking` and `AFNetworking`) with token checking, unified response processing, AES-256 decryption control, gzip request compression, caching, and Aliyun OSS avatar uploads.
- **Location, Push, and Utility Services**: Baidu Map rendering and forward geocoding (`ActivityMapViewController`, `WLLocationManager`), JPush notifications, QR scanning, icon-font rendering, and localized English and Simplified Chinese UI resources.

**Explicit Non-Goals**
- Backend HTTP API services, payment settlement servers, RongCloud server routing, and Aliyun OSS bucket administration are external systems outside this client repository.
- Local SQLite persistence via `WLPersistance` (`FMDB` with `SQLCipher`) is wired into dependencies and documented in `README.md` as unused at runtime; message storage relies on RongCloud's embedded store.

## 2. Tech Stack, Runtime, and Dependencies

- **Target Platform & Toolchain**: iOS 9.0+ (`platform :ios, '9.0'`), Xcode project (`MineSweeper.xcodeproj/project.pbxproj`), CocoaPods with dynamic frameworks (`use_frameworks!`, spec repo `https://github.com/CocoaPods/Specs.git`).
- **Languages**: Objective-C (primary application layer, 4,022,697 bytes), C (1,300,270 bytes), C++ and Objective-C++ (`MineSweeper/AppDelegate.mm`, 163,270 bytes), plus small embedded web assets.

| Dependency (`Podfile` or Vendored) | Version or Source | Role in Application |
| --- | --- | --- |
| `AFNetworking` | `3.2.1` | Core HTTP transport underlying `WLNetworking` |
| `AliyunOSSiOS` | `https://github.com/aliyun/AliyunOSSiOS.git` | Direct object-storage upload (`WLOSSUploadFileTool`) |
| `QMUIKit` | Latest resolved | UI component kit, theming (`QMUIConfigurationTemplate`), search, popups, modals |
| `CYLTabBarController` | `~> 1.17.4` | Root tab-bar navigation container (`https://github.com/ChenYilong/CYLTabBarController`) |
| `YYKit` | Latest resolved | JSON-to-model (`modelWithDictionary:`), `NSCoding`, `NSCopying`, async `UIImageView` loading |
| `Masonry` | Latest resolved | Programmatic Auto Layout constraints (`mas_makeConstraints:`) |
| `MJRefresh` | `3.1.15.3` | Pull-down refresh (`MJRefreshNormalHeader`) and pull-up pagination (`mj_footer`) |
| `BaiduMapKit` & `BMKLocationKit` | `4.1.1`, `1.2.0` | Interactive map view (`BMKMapView`), geocoding (`BMKGeoCodeSearch`), location services |
| `JPush` | Latest resolved | Push notification registration and delivery |
| `FMDB` (`SQLCipher` subspec) | `~> 2.5` | Encrypted SQLite wrapper (post-install adds `SQLCipher` header search path; unused) |
| `BlocksKit` & `Aspects` | `~> 2.0`, latest | Block callbacks (`A2DynamicDelegate`) and Objective-C AOP swizzling |
| `DateTools` & `MMCaptchaView` | `~> 1.6`, latest | Date utilities and graphical captcha widget |
| `ZBarSDK` & `FSPagerView` | `~> 1.3.1`, latest | QR code scanning and carousel pager views |
| `UITableView+FDTemplateLayoutCell` | Latest resolved | Dynamic table cell height caching |
| `KMNavigationBarTransition` & `AXNavigationBackItemInjection` | Latest resolved | Navigation bar transition styling and custom back-button injection |
| `WebViewJavascriptBridge`, `NJKWebViewProgress`, `AXPracticalHUD` | Latest resolved | Hybrid WebView JS bridge, load progress bar, and HUD indicators |
| RongCloud IM SDK, Alipay SDK, `RETableViewManager`, `LGAlertView` | Vendored | IM transport (`RCIM`, `RCIMClient`), payments, form tables, alert dialogs |

## 3. Architecture, Directory Layout, and Module Structure

The application follows a classic iOS MVC modular layout configured via a precompiled header (`MineSweeper/Supporting Files/MineSweeper.pch`) and centralized `AppConfigTool` runtime state. Feature code is divided into seven logical modules documented in `README.md` (`BaseModule`, `LoginModule`, `MainModule`, `HomeModule`, `ChatModule`, `FriendModule`, `UserModule`), supported by networking helpers, Objective-C category utilities, QMUI base templates, and localized resources.

| Architectural Layer | Grounded File Paths | Responsibility |
| --- | --- | --- |
| Build & Metadata | `Podfile`, `README.md`, `LICENSE`, `.gitignore`, `MineSweeper.xcodeproj/project.pbxproj`, `MineSweeper.xcodeproj/project.xcworkspace/contents.xcworkspacedata` | Dependency specification, Xcode build targets, workspace structure |
| Entry & Bundle Config | `MineSweeper/Supporting Files/main.m`, `MineSweeper/AppDelegate.h`, `MineSweeper/AppDelegate.mm`, `MineSweeper/Supporting Files/Info.plist`, `MineSweeper/Supporting Files/MineSweeper.pch`, `MineSweeper/Supporting Files/en.lproj/InfoPlist.strings`, `MineSweeper/Supporting Files/zh-Hans.lproj/InfoPlist.strings` | Process boot, SDK lifecycle hooks, global macros (`WLColoerRGB`, `WLFONT`, `WEAKSELF`, `DLog`, `configTool`), localization |
| Global Config & Theme | `MineSweeper/Configure/AppConfigTool.h`, `MineSweeper/Configure/AppConfigTool.m`, `MineSweeper/Configure/Constants.h`, `MineSweeper/Configure/Constants.m`, `MineSweeper/Configure/SendIFMacros.h`, `MineSweeper/Configure/WLGlobalFunction.h`, `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.h`, `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.m` | Runtime user session store, compile-time constants, macros, QMUI global theme template |
| `BaseModule` Controllers | `MineSweeper/Classes/BaseModule/Controllers/BaseViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/NavViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/SLCommonTableViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/SLCommonGroupListViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/UIViewController+WLImagePicker.m`, `MineSweeper/Classes/BaseModule/Controllers/WLPackAlertController.m` | Shared controller styling, navigation, table bases, image picker and avatar upload category, styled `UIAlertController` factory |
| `BaseModule` Models & IM Data | `MineSweeper/Classes/BaseModule/Models/BaseModelClient.m`, `MineSweeper/Classes/BaseModule/Models/BaseResultModel.m`, `MineSweeper/Classes/BaseModule/Models/WLRongCloudDataSource.m` | HTTP RPC facade, `YYKit` `NSCoding` base model, RongCloud user and group info provider |
| `ChatModule` Controllers | `MineSweeper/Classes/ChatModule/Controllers/ChatListViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatInfoViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatSettingViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatHistoryMessageSearchViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/RCDSearchViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/RedPacketHistoryViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ActivityMapViewController.m` | Conversation list, active private and group chat, red-packet modal and history views, chat settings, message search, Baidu map location viewer |
| `WLNetworking` & Helpers | `MineSweeper/Helpers/WLNetworking/Configurations/WLNetwokingConfig.m`, `MineSweeper/Helpers/WLNetworking/Configurations/WLNetworkPrivate.m`, `MineSweeper/Helpers/WLNetworking/Criteria/WLRequestCriteria.m`, `MineSweeper/Helpers/WLNetworking/WLNetWorkingProcessFilter.m`, `MineSweeper/Helpers/WLNetworking/AFgzipRequestSerializer/AFgzipRequestSerializer.m`, `MineSweeper/Helpers/WLNetworking/Cache/WLNetworkingCacheTool.m`, `MineSweeper/Helpers/WLNetworking/LogComponents/WLLogger.m`, `MineSweeper/Helpers/WLAudioPlayer.m`, `MineSweeper/Helpers/WLLocationManager.m` | Criteria-driven HTTP pipeline, gzip serialization, AES-256 and token filter, caching, logging, audio playback, Baidu location wrapper |
| Utilities & QMUI Templates | `MineSweeper/Utilites/Godzippa/NSData+Godzippa.m`, `MineSweeper/Utilites/Godzippa/NSFileManager+Godzippa.m`, `MineSweeper/Utilites/IconFont/TBCityIconFont.m`, `MineSweeper/Utilites/IconFont/TBCityIconInfo.m`, `MineSweeper/Utilites/IconFont/UIImage+TBCityIconFont.m`, `MineSweeper/Utilites/IconFont/HQFontImage.m`, `MineSweeper/Utilites/IconFont/WLDicHQFontImage.m`, `MineSweeper/Utilites/UIView/UIView+Gradient.m`, `MineSweeper/Utilites/WLEmptyDataSet/UIScrollView+EmptyDataSet.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonTableViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonListViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGroupListViewController.h`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGroupListViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGridViewController.h`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGridViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDNavigationController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDTabBarViewController.m` | Gzip compression, vector icon-font rendering, gradient layers, empty scroll placeholders, QMUI base controller hierarchy |
| Storyboards & Static Data | `MineSweeper/Resources/Base.lproj/LaunchScreen.storyboard`, `MineSweeper/Resources/Base.lproj/Main.storyboard`, `MineSweeper/Resources/Address.plist`, `MineSweeper/Resources/Assets.xcassets/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h1.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h2.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h3.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h4.imageset/Contents.json` | Launch and initial storyboards, regional address plist, asset catalog metadata |

## 4. Entry Points and Execution Flow

1. **Process Entry (`MineSweeper/Supporting Files/main.m`)**: Standard iOS `main(int argc, char *argv[])` boots `UIApplicationMain` targeting `AppDelegate` (`MineSweeper/AppDelegate.h`, `MineSweeper/AppDelegate.mm`, compiled as Objective-C++ to accommodate C++ SDK dependencies such as Baidu Map and RongCloud libraries).
2. **Global Appearance & SDK Initialization (`MineSweeper/AppDelegate.mm`)**:
   - Applies global UI theming from `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.m`.
   - Initializes third-party SDKs (RongCloud `RCIM` with `WLRongCloudDataSource.shareInstance` as user and group info data source, Baidu Map and Location managers, JPush, and Alipay callback handling).
   - Evaluates active session state in `AppConfigTool` (`configTool.loginUser`); routes unauthenticated users to `LoginModule` and authenticated users into `MainModule` (root `CYLTabBarController` hosting `HomeModule`, `ChatModule`, `FriendModule`, and `UserModule` inside `NavViewController` stacks).
3. **End-to-End Interactive Chat Flow**:
   - **Conversation List (`ChatListViewController`)**: Loads `ConversationType_PRIVATE`, `ConversationType_GROUP`, and aggregated `ConversationType_SYSTEM` threads. Tapping the search bar opens `RCDSearchViewController` wrapped in `searchNavigationController`. Tapping navigation bar actions opens `popupByWindow` (`QMUIPopupMenuView`) to launch `searchFriendToAdd` or `createGroup`, or opens system notifications (`MessageNotifiListViewController`).
   - **Active Chat (`ChatViewController`)**: Selecting a row (`onSelectedTableRow:conversationModel:atIndexPath:`) pushes `ChatViewController`. For group rooms, `loadGroupInfo` calls `ImGroupModelClient getImGroupInfoWithParams:` via `BaseModelClient`; `WLRongCloudDataSource` lazily resolves sender avatars and group metadata for `RCIM`. Red-packet actions present `packetModalViewController` and `payModalViewController` (`QMUIModalPresentationViewController`).
   - **Chat Settings, History, and Location**: From `ChatViewController`, users navigate to `ChatInfoViewController` (private chat settings, `searchChatHistory`, `clearChatMessage`), `ChatHistoryMessageSearchViewController` (paginated `RCIMClient` local message browser), `RedPacketHistoryViewController` (paginated red-packet ledger), or `ActivityMapViewController` (tapping an `RCLocationMessage` or geocoded address).

## 5. Core Data Models, Schemas, and State

All API DTOs inherit serialization behavior from `BaseResultModel` (`MineSweeper/Classes/BaseModule/Models/BaseResultModel.m`), which delegates `NSCoding` and `NSCopying` to `YYKit`:

```objc
@implementation BaseResultModel
- (id)initWithCoder:(NSCoder *)aDecoder {
    self = [super init];
    return [self modelInitWithCoder:aDecoder];
}
- (void)encodeWithCoder:(NSCoder *)aCoder { [self modelEncodeWithCoder:aCoder]; }
- (id)copyWithZone:(NSZone *)zone { return [self modelCopy]; }
@end
```

### Domain & Networking Entities

| Model or State Container | Primary Fields & Types | Persistence & State Invariants |
| --- | --- | --- |
| `WLRequestCriteria` (`MineSweeper/Helpers/WLNetworking/Criteria/WLRequestCriteria.m`) | `apiMethodName` (`NSString *`), `requestParams` (`NSMutableDictionary *`), `ignoreDecryptAES256Value` (`BOOL`), unified response and token flags | Ephemeral per-request descriptor; `requestParams` is copied into a mutable dictionary before dispatch |
| `AppConfigTool` (`configTool`, `MineSweeper/Configure/AppConfigTool.h`) | `loginUser` (`ILoginUserModel *`), `userInfoModel` (`IUserInfoModel *`) | Process-wide session singleton accessed by `WLRongCloudDataSource` and UI modules |
| `ILoginUserModel` | `uid` (`NSString *`), `username` (`NSString *`), `mobile` (`NSString *`) | `uid` compared numerically via `longLongValue`; display name falls back to `mobile` if `username.length == 0` |
| `IUserInfoModel` | `userId` (`NSString *`), `nickname` (`NSString *`), `mobile` (`NSString *`), `avatar` (`NSString *`) | Source of truth for `refreshLogUserInfoCache:`; display name falls back to `mobile` if `nickname.length == 0` |
| `IFriendModel` | `uid`, `avatar`, `nickname`, `mobile`, `remark`, `not_disturb` (all `NSString *`) | `not_disturb` stores `@(item.value).stringValue`; empty-ID guard initializes all string properties to `""` |
| `IGameGroupModel` & `IGroupDetailInfo` | `groupId` (`NSString *`), group metadata fields decoded via `[IGroupDetailInfo modelWithDictionary:resultInfo]` | Keyed by integer group ID (`@(groupId.integerValue)`) when querying `ImGroupModelClient` |
| `IMyRedPacketResultModel` | Summary fields rendered into `momeyTitleLabel`, `momeyLabel`, `logoImgView`, plus paged list items | Owned by `RedPacketHistoryViewController` alongside `NSInteger page` and `NSMutableArray *datasource` |
| `RCRedPacketMessage` & `RCRedPacketGetMessage` | Custom RongCloud `RCMessageContent` subclasses | Detected via `isMemberOfClass:` in `ChatListViewController` to suppress raw preview text |
| RongCloud SDK DTOs | `RCUserInfo` (`userId`, `name`, `portraitUri`), `RCGroup` (`groupId`), `RCMessage` (`messageId`, `content`), `RCLocationMessage` (`location`, `locationName`), `RCConversationModel`, `RCSearchConversationResult` | Persisted and indexed inside RongCloud's local SQLite cache via `RCIMClient` and `RCIM` |

### Associated-Object & Controller State Invariants

- **`UIViewController+WLImagePicker` (`MineSweeper/Classes/BaseModule/Controllers/UIViewController+WLImagePicker.m`)**: Stores four properties via Objective-C runtime associated objects:
  - `kEditingPhoto` -> `NSNumber` boxed `BOOL` (`OBJC_ASSOCIATION_RETAIN_NONATOMIC`)
  - `&kImageKey` -> `ImagePickerImageBlock` (`OBJC_ASSOCIATION_COPY_NONATOMIC`)
  - `&kSuccessBlockKey` -> `ImagePickerSuccessBlock` (`OBJC_ASSOCIATION_COPY_NONATOMIC`)
  - `&kfailtureBlockKey` -> `ImagePickerFailedBlock` (`OBJC_ASSOCIATION_COPY_NONATOMIC`)
- **`ChatHistoryMessageSearchViewController`**: Maintains `ChatHistoryType _chatHistoryType` (`ChatHistoryTypeGroup` or private), `_targetId`, `_size = 30`, `NSMutableArray *datasource` (full loaded history), and `NSArray *filterDatasource` (active search subset).
- **`RCDSearchViewController`**: Maintains `NSMutableDictionary *resultDictionary`, `NSMutableArray *groupTypeArray`, and `NSDate *searchDate` to group heterogeneous conversation search results.
- **`ActivityMapViewController`**: Exclusively operates in one of two modes—either `RCLocationMessage *locationMsg` is non-nil (direct coordinate pin) or `NSString *address` and `NSString *city` trigger `BMKGeoCodeSearch`.
- **Bundled Static Data**: `MineSweeper/Resources/Address.plist` provides static address hierarchy entries; `MineSweeper/Supporting Files/Info.plist`, `en.lproj`, and `zh-Hans.lproj` property lists hold bundle keys and localized labels.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This repository is a native iOS GUI client without a CLI surface or embedded HTTP server. External interactions occur through the `BaseModelClient` HTTP RPC layer, RongCloud IM SDK protocols, Baidu Map SDK delegates, Aliyun OSS uploads, and reusable `BaseModule` UI APIs.

### Backend HTTP Transport (`MineSweeper/Classes/BaseModule/Models/BaseModelClient.m`)

The base URL (`serviceBaseUrl`, documented in `README.md` alongside `MineSweeper/Helpers/WLNetworking/Configurations/WLNetwokingConfig.m`) is combined with `WLRequestCriteria.apiMethodName` (for example, `POST https://api.example.com/method` or `GET https://api.example.com/method`).

| `BaseModelClient` Method | HTTP Pattern | Key Flags & Behavior |
| --- | --- | --- |
| `+ (WLRequest *)postWithParams:apiMethodName:ignoreUnifiedResponseProcess:checkToken:Success:Failed:` | `POST https://api.example.com/method` | Copies `params` to `NSMutableDictionary`, sets `apiMethodName`, applies unified response filtering and token verification unless bypassed |
| `+ (WLRequest *)getWithParams:apiMethodName:ignoreUnifiedResponseProcess:checkToken:Success:Failed:` | `GET https://api.example.com/method` | Identical criteria setup over HTTP `GET` with `SuccessBlock` and `FailedBlock` callbacks |
| `+ (WLRequest *)updateFileWithParams:apiMethodName:image:Success:Failed:` | `POST https://api.example.com/upload` (multipart) | Attaches `UIImage *image` and forces `requestCriteria.ignoreDecryptAES256Value = YES` |

**Observed Domain Client Contracts**
- `ImGroupModelClient getImGroupInfoWithParams:@{@"id": @(groupId.integerValue)} Success:` — Fetches group detail payload deserialized into `IGroupDetailInfo` (`WLRongCloudDataSource.m`, `ChatViewController.m`).
- `ImModelClient setImChatIsTopWithParams:Success:Failed:` — Synchronizes pinned chat state to backend (`ChatInfoViewController.m`).
- `ImModelClient setImChatNotDisturbWithParams:Success:Failed:` — Synchronizes mute state to backend (`ChatInfoViewController.m`).
- `UserModelClient changeUserLogoWithParams:nil ...` — Uploads selected profile avatar image (`UIViewController+WLImagePicker.m`, integrating `WLOSSUploadFileTool`).
- `FriendModelClient` & `ImModelClient` — Resolve friend profiles (`WLRongCloudDataSource.m`) and red-packet history pages (`RedPacketHistoryViewController.m`).

### SDK Protocols & Internal UI Interfaces

| Interface & Defining File | Exact Signatures | Semantics |
| --- | --- | --- |
| `WLRongCloudDataSource` (`MineSweeper/Classes/BaseModule/Models/WLRongCloudDataSource.m`) | `+ (WLRongCloudDataSource *)shareInstance`, `- (void)getUserInfoWithUserId:(NSString *)userId completion:(void (^)(RCUserInfo *))completion`, `- (void)getGroupInfoWithGroupId:(NSString *)groupId completion:(void (^)(RCGroup *))completion`, `- (void)getLocalUserInfoWithUserId:(NSString *)userId completion:(void (^)(IFriendModel *))completion`, `- (void)getLocalGroupInfoWithGroupId:(NSString *)groupId completion:(void (^)(IGameGroupModel *))completion`, `- (void)getAllMembersOfGroup:(NSString *)groupId result:(void (^)(NSArray<NSString *> *))resultBlock`, `- (void)refreshLogUserInfoCache:(IUserInfoModel *)profileM` | Implements RongCloud IM user and group info providers plus local cache refresh via `[[RCIM sharedRCIM] refreshUserInfoCache:withUserId:]` |
| `RCIMClient` Queries (`ChatHistoryMessageSearchViewController.m`, `ChatInfoViewController.m`) | `getLatestMessages:targetId:count:`, `getHistoryMessages:targetId:oldestMessageId:count:`, `setConversationNotificationStatus:targetId:isBlocked:success:` | Local RongCloud message pagination and per-conversation notification blocking |
| `ActivityMapViewController` (`MineSweeper/Classes/ChatModule/Controllers/ActivityMapViewController.m`) | `- (instancetype)initWithAddress:(NSString *)address city:(NSString *)city`, `- (instancetype)initWithRCLocationMsg:(RCLocationMessage *)locationMsg`, `- (void)onGetGeoCodeResult:(BMKGeoCodeSearch *)searcher result:(BMKGeoCodeSearchResult *)result errorCode:(BMKSearchErrorCode)error` | Renders location pins from RongCloud `RCLocationMessage` or Baidu `BMKGeoCodeSearch` (`BMK_SEARCH_NO_ERROR` check) |
| `UIViewController+WLImagePicker` (`MineSweeper/Classes/BaseModule/Controllers/UIViewController+WLImagePicker.m`) | `- (void)choosePictureTitle:(NSString *)title actionButtonTitles:(NSArray<NSString *> *)titles imageBlock:successBlock:imagePickerFailedBlock:`, `- (void)choosePictureimageBlock:successBlock:imagePickerFailedBlock:` | Presents photo-album and camera action sheet, enforces `WLSystemAuth`, invokes `imageBlock`, uploads via `UserModelClient` |
| `WLPackAlertController` (`MineSweeper/Classes/BaseModule/Controllers/WLPackAlertController.m`) | Seven `+ (instancetype)alertWithTitle:...` factories (`1` to `3` actions, optional `cancelColor`, `color1`, `color2`), `- (void)show`, `- (void)showWithPresentingViewController:` | Standardized `UIAlertController` builder applying custom action colors via `titleTextColor` KVC |

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Network Request Filtering, Gzip, and Response Pipeline
1. `BaseModelClient` builds a `WLRequestCriteria` carrying `apiMethodName`, mutable `requestParams`, `ignoreUnifiedResponseProcess`, `checkToken`, and (for `updateFileWithParams:`) `ignoreDecryptAES256Value = YES`.
2. `WLNetworking` serializes requests (optionally gzip-compressed via `MineSweeper/Helpers/WLNetworking/AFgzipRequestSerializer/AFgzipRequestSerializer.m` using `MineSweeper/Utilites/Godzippa/NSData+Godzippa.m`), dispatches via `AFNetworking`, logs traffic via `MineSweeper/Helpers/WLNetworking/LogComponents/WLLogger.m`, and consults `MineSweeper/Helpers/WLNetworking/Cache/WLNetworkingCacheTool.m`.
3. `MineSweeper/Helpers/WLNetworking/WLNetWorkingProcessFilter.m` decrypts AES-256 response payloads unless `ignoreDecryptAES256Value` is set, validates auth token state when `checkToken` is `YES`, and unwraps the unified server envelope unless `ignoreUnifiedResponseProcess` is `YES`, invoking either `SuccessBlock` or `FailedBlock`.

### 2. RongCloud Identity Resolution & Cache Consistency (`WLRongCloudDataSource`)
```text
function getUserInfoWithUserId(userId, completion):
  if userId is nil or userId.length == 0:
    return completion(nil)
  loginUser = configTool.loginUser
  if userId.longLongValue == loginUser.uid.longLongValue:
    user = RCUserInfo(userId=loginUser.uid)
    user.name = loginUser.username.length > 0 ? loginUser.username : loginUser.mobile
    if configTool.userInfoModel != nil:
      user.portraitUri = configTool.userInfoModel.avatar
    return completion(user)
  # Otherwise query local cache or FriendModelClient and invoke completion(user)

function getGroupInfoWithGroupId(groupId, completion):
  if groupId is nil or groupId.length == 0:
    return completion(nil)
  ImGroupModelClient.getImGroupInfoWithParams({ "id": integer(groupId) }, onSuccess: resultInfo ->
    detail = IGroupDetailInfo.modelWithDictionary(resultInfo)
    completion(RCGroup mapped from groupId and detail)
  )
```
- `getLocalUserInfoWithUserId:completion:` dispatches work onto `dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0)` and guarantees a non-nil empty `IFriendModel` on missing `userId` rather than `nil`.
- `getLocalGroupInfoWithGroupId:completion:` mirrors this by returning an empty `IGameGroupModel` when `groupId` is empty, and querying `ImGroupModelClient` otherwise.
- When profile data changes locally, `refreshLogUserInfoCache:` immediately updates `RCIM`'s in-memory and disk cache so active chat cells re-render without app restart.

### 3. Conversation List & Chat Session Lifecycle (`ChatListViewController`, `ChatViewController`)
- `ChatListViewController` initializes display types `@[@(ConversationType_PRIVATE), @(ConversationType_GROUP)]` and aggregates `@[@(ConversationType_SYSTEM)]`.
- In `willDisplayConversationTableCell:atIndexPath:`, cells whose `lastestMessage` is `RCRedPacketMessage` or `RCRedPacketGetMessage` explicitly blank `rcCell.messageContentLabel.text = @""` to prevent raw red-packet metadata from appearing in list previews, while forcing `conversationTitle.font = WLFONT(15)`.
- `ChatViewController` handles active private and game-group sessions:
  - Fetches `IGroupDetailInfo` asynchronously in `loadGroupInfo` whenever `conversationType == ConversationType_GROUP`.
  - Manages game-room participation (`joinGroup`, `quitGroup`), modal red-packet send and claim dialogs (`packetModalViewController`, `payModalViewController`), history fetching (`getHistoryMessage`), and red-packet message hygiene (`clearRCMessagesWithRedPacket`, `delete10MinuteMessageHistory`).

### 4. Paginated Chat History & Search (`ChatHistoryMessageSearchViewController`)
```text
initSubviews():
  size = 30; datasource = []; shouldShowSearchBar = YES
  tableView.separatorStyle = None; tableView.backgroundColor = WLColoerRGB(248.f)

beginPullDownRefreshingNew():
  datasource = []
  convType = (chatHistoryType == ChatHistoryTypeGroup) ? GROUP : PRIVATE
  datasource.addAll(RCIMClient.getLatestMessages(convType, targetId, count=size))

beginPullUpRefreshingNew():
  lastMsg = datasource[datasource.count - 1]
  convType = (chatHistoryType == ChatHistoryTypeGroup) ? GROUP : PRIVATE
  oldArray = RCIMClient.getHistoryMessages(convType, targetId, lastMsg.messageId, count=size)
  if oldArray.count == 0:
    tableView.mj_footer.hidden = YES
  else:
    datasource.addAll(oldArray)

cellForRowAtIndexPath(tableView, indexPath):
  msg = (tableView == self.tableView) ? datasource[row] : filterDatasource[row]
  configure ChatHistoryTableViewCell(identifier="chat_history_cell", showBottomLine=YES, message=msg)
```

### 5. Two-Phase Chat Settings Sync (`ChatInfoViewController`)
- Builds a top `UICollectionView` (`UserItemCollectionViewCell`, reuse ID `"user_item_cell"`, placeholder `"game_friend_icon"`) and a `RETableViewManager` form containing `notDisturbItem` (`REBoolItem`), `topItem` (`REBoolItem`), `chatHistoryItem`, and `clearChatHistoryItem` (`RETableViewItem`).
- Toggling `notDisturbItem` (`changeNotDisturb:` -> `changeNotDisurbInfo:`) or `topItem` (`changeChatTop:` -> `changeChatTopInfo:`) invokes `ImModelClient` (`setImChatNotDisturbWithParams:` or `setImChatIsTopWithParams:`), then synchronizes RongCloud via `setConversationNotificationStatus:ConversationType_PRIVATE targetId:_uid isBlocked:item.value` and updates `weakSelf.friendModel.not_disturb = [@(item.value) stringValue]`.
- Clearing history prompts confirmation (`clearChatMessageAlert`) before purging messages (`clearChatMessage`).

### 6. Image Picker, Avatar Upload, and Map Geocoding Flows
- **Image Picker (`UIViewController+WLImagePicker`)**: Ends text editing, stores `imageBlock`, `succesBlock`, `failedBlock` in associated objects, presents `WLActionSheet` (`"取消"` plus `titles`, defaulting to `@[ActionSelectPicktureName, ActionTakePicktureName]`). Index `1` selects from album, index `2` opens camera after `WLSystemAuth` authorization checks (showing `LGAlertView` with `"知道了！"` on denial). On completion, picks `UIImagePickerControllerOriginalImage` (if `isEditingPhoto == NO`) or `UIImagePickerControllerEditedImage`, invokes `self.imageBlock(image)`, displays dimmed HUD `"上传中..."`, and calls `UserModelClient changeUserLogoWithParams:nil ...`.
- **Map & Geocoding (`ActivityMapViewController`)**: Pins `mapView` (`zoomEnabled = YES`, `zoomEnabledWithTap = YES`) to all four view edges via `Masonry`. If `self.locationMsg` is present, drops a `BMKPointAnnotation` directly; otherwise runs `BMKGeoCodeSearch` for `city` and `address`. On `BMK_SEARCH_NO_ERROR`, `showSelectAnnotation:` adds the annotation, centers the map, sets span `(0.02, 0.02)` at zoom level `19`, and selects the purple animated `BMKPinAnnotationView` (`reuseIdentifier: @"myAnnotation"`). On error, shows `WLHUDView showAttentionHUD:@"未找到地理位置！"`. `viewWillAppear:` attaches `_mapView.delegate` and `_geocodesearch.delegate`; `viewWillDisappear:` resets both to `nil` and dismisses HUDs.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Configuration Surface | File Path | Key Settings & Purpose |
| --- | --- | --- |
| Networking & Endpoint Base | `MineSweeper/Helpers/WLNetworking/Configurations/WLNetwokingConfig.m`, `MineSweeper/Helpers/WLNetworking/Configurations/WLNetworkPrivate.m` | Base URL (`serviceBaseUrl` noted in `README.md`), request timeouts, security and encryption defaults |
| App Constants & Macros | `MineSweeper/Configure/Constants.h`, `MineSweeper/Configure/Constants.m`, `MineSweeper/Configure/SendIFMacros.h`, `MineSweeper/Configure/WLGlobalFunction.h`, `MineSweeper/Supporting Files/MineSweeper.pch` | Shared macros (`WLColoerRGB(248.f)`, `WLFONT`, `WEAKSELF`, `DLog`, `configTool`) and global constants |
| Runtime Session Config | `MineSweeper/Configure/AppConfigTool.h`, `MineSweeper/Configure/AppConfigTool.m` | Active `loginUser` and `userInfoModel` state |
| Global UI Theme | `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.h`, `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.m` | Colors, navigation bar styling, table styling, and QMUI defaults |
| Bundle & Localization | `MineSweeper/Supporting Files/Info.plist`, `MineSweeper/Supporting Files/en.lproj/InfoPlist.strings`, `MineSweeper/Supporting Files/zh-Hans.lproj/InfoPlist.strings` | iOS permissions, URL schemes, English and Simplified Chinese localized strings |
| CocoaPods Build Hooks | `Podfile` | `CLANG_WARN_OBJC_IMPLICIT_RETAIN_SELF = NO` on all pod targets; `HEADER_SEARCH_PATHS` = `SQLCipher` on `FMDB` |

### Error Handling, Edge Cases, and Deployment Caveats
- **Network & Decryption Boundary**: `BaseModelClient` funnels HTTP, serialization, and server-envelope failures to `FailedBlock` (`NSError *`). Multipart uploads explicitly disable AES-256 response decryption (`ignoreDecryptAES256Value = YES`) to prevent decryption failures on upload acknowledgements.
- **Empty Identifiers & Display Fallbacks**: `WLRongCloudDataSource` guards `nil` and zero-length `userId` and `groupId` values before issuing network requests or integer conversions; missing usernames or nicknames fall back to `mobile`.
- **Pagination & Bounds Safety**: `ChatHistoryMessageSearchViewController` hides `tableView.mj_footer` when `getHistoryMessages:...` returns zero rows. Reimplementations must guard `beginPullUpRefreshingNew` when `_datasource.count == 0` to avoid out-of-bounds indexing on `_datasource[_datasource.count - 1]`.
- **Delegate Lifetime & Memory Safety**: `ActivityMapViewController` strictly clears `_mapView.delegate` and `_geocodesearch.delegate` in `viewWillDisappear:` and uses `WEAKSELF` across async RongCloud and `ImModelClient` callbacks to prevent retain cycles and dangling C++ SDK callbacks.
- **UIKit KVC Fragility**: `WLPackAlertController` customizes button colors via `[action setValue:color forKey:@"titleTextColor"]`, an undocumented UIKit KVC key requiring defensive checks on newer iOS releases.
- **Linker & Packaging Caveat**: Per `README.md`, CocoaPods generates `-l"stdc++.6.0.9"` in Pods debug and release xcconfig files; this flag must be removed before compiling on modern Xcode SDKs where `libstdc++` is absent. Production IPA builds require valid App Store or enterprise provisioning profiles plus API credentials for RongCloud, Baidu Map, JPush, Aliyun OSS, and Alipay.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands
```bash
# 1. Install CocoaPods dependencies (requires macOS, Xcode, CocoaPods)
pod install

# 2. Remove deprecated -l"stdc++.6.0.9" flag from generated Pods debug and release xcconfig files

# 3. Build via xcodebuild or open the CocoaPods-generated workspace in Xcode
xcodebuild -scheme MineSweeper -configuration Debug -sdk iphonesimulator build
```
- Configure `serviceBaseUrl` for the target backend and register third-party SDK app keys (RongCloud, Baidu Map, JPush, Aliyun OSS, Alipay) prior to launching on simulator or device.
- No automated `XCTest` target is defined in `Podfile` (`target 'MineSweeper'` only). When reimplementing, add unit tests covering `BaseResultModel` coding and copying, `WLRequestCriteria` flag construction in `BaseModelClient`, `WLRongCloudDataSource` empty-ID and self-user paths, `ChatHistoryMessageSearchViewController` pagination termination, and `ActivityMapViewController` error handling.

### Ordered Reimplementation Steps
1. **Bootstrap Workspace & Dependencies**: Initialize an iOS 9.0+ Xcode project matching `Podfile` dependencies (using `use_frameworks!`, `FMDB` with `SQLCipher`, and the `post_install` hook), precompiled header `MineSweeper/Supporting Files/MineSweeper.pch`, and localized `Info.plist` files.
2. **Establish Configuration & Theming**: Implement `AppConfigTool`, `Constants`, `SendIFMacros`, `WLGlobalFunction`, and `QMUIConfigurationTemplate` (with standard view background `WLColoerRGB(248.f)`).
3. **Build `WLNetworking` & `BaseModule`**: Implement `WLRequestCriteria`, `AFgzipRequestSerializer` (over `Godzippa`), `WLNetWorkingProcessFilter`, `WLNetworkingCacheTool`, `WLLogger`, `BaseResultModel` (`YYKit`), `BaseModelClient`, `BaseViewController`, `NavViewController`, `SLCommonTableViewController`, `SLCommonGroupListViewController`, `WLPackAlertController`, and `UIViewController+WLImagePicker`.
4. **Integrate RongCloud IM Core**: Implement `WLRongCloudDataSource` (`shareInstance`, user and group info providers, member enumeration, `refreshLogUserInfoCache:`) and register custom `RCRedPacketMessage` and `RCRedPacketGetMessage` classes in `MineSweeper/AppDelegate.mm`.
5. **Implement `ChatModule` Screens**: Build `ChatListViewController` (with red-packet preview blanking and `QMUIPopupMenuView`), `RCDSearchViewController`, `ChatViewController` (with `QMUIModalPresentationViewController` red-packet and payment sheets, `clearRCMessagesWithRedPacket`, `delete10MinuteMessageHistory`, `joinGroup`, `quitGroup`), `ChatInfoViewController` (`RETableViewManager` + two-phase mute and pin sync), `ChatSettingViewController`, `ChatHistoryMessageSearchViewController`, `RedPacketHistoryViewController`, and `ActivityMapViewController` (Baidu Map + geocoding).
6. **Complete Feature Tabs & Utilities**: Implement `LoginModule`, `MainModule` (`CYLTabBarController`), `HomeModule`, `FriendModule`, `UserModule`, `WLAudioPlayer`, `WLLocationManager`, IconFont, gradient views, and empty-dataset extensions, then validate on device with live SDK keys.

### Grounded Source Provenance

- **Inspected Repository Files**: `.gitignore`, `LICENSE`, `Podfile`, `README.md`, `MineSweeper.xcodeproj/project.pbxproj`, `MineSweeper.xcodeproj/project.xcworkspace/contents.xcworkspacedata`, `MineSweeper.xcodeproj/project.xcworkspace/xcshareddata/IDEWorkspaceChecks.plist`, `MineSweeper.xcodeproj/project.xcworkspace/xcuserdata/liuwu.xcuserdatad/UserInterfaceState.xcuserstate`, `MineSweeper.xcodeproj/xcuserdata/liuwu.xcuserdatad/xcdebugger/Breakpoints_v2.xcbkptlist`, `MineSweeper.xcodeproj/xcuserdata/liuwu.xcuserdatad/xcschemes/xcschememanagement.plist`, `MineSweeper/AppDelegate.h`, `MineSweeper/AppDelegate.mm`, `MineSweeper/Supporting Files/main.m`, `MineSweeper/Supporting Files/Info.plist`, `MineSweeper/Supporting Files/MineSweeper.pch`, `MineSweeper/Supporting Files/en.lproj/InfoPlist.strings`, `MineSweeper/Supporting Files/zh-Hans.lproj/InfoPlist.strings`, `MineSweeper/Configure/AppConfigTool.h`, `MineSweeper/Configure/AppConfigTool.m`, `MineSweeper/Configure/Constants.h`, `MineSweeper/Configure/Constants.m`, `MineSweeper/Configure/SendIFMacros.h`, `MineSweeper/Configure/WLGlobalFunction.h`, `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.h`, `MineSweeper/QMUIConfigurationTemplate/QMUIConfigurationTemplate.m`, `MineSweeper/Classes/BaseModule/Controllers/BaseViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/NavViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/SLCommonGroupListViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/SLCommonTableViewController.m`, `MineSweeper/Classes/BaseModule/Controllers/UIViewController+WLImagePicker.m`, `MineSweeper/Classes/BaseModule/Controllers/WLPackAlertController.m`, `MineSweeper/Classes/BaseModule/Models/BaseModelClient.m`, `MineSweeper/Classes/BaseModule/Models/BaseResultModel.m`, `MineSweeper/Classes/BaseModule/Models/WLRongCloudDataSource.m`, `MineSweeper/Classes/ChatModule/Controllers/ActivityMapViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatHistoryMessageSearchViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatInfoViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatListViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatSettingViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/ChatViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/RCDSearchViewController.m`, `MineSweeper/Classes/ChatModule/Controllers/RedPacketHistoryViewController.m`, `MineSweeper/Helpers/WLAudioPlayer.m`, `MineSweeper/Helpers/WLLocationManager.m`, `MineSweeper/Helpers/WLNetworking/AFgzipRequestSerializer/AFgzipRequestSerializer.m`, `MineSweeper/Helpers/WLNetworking/Cache/WLNetworkingCacheTool.m`, `MineSweeper/Helpers/WLNetworking/Configurations/WLNetwokingConfig.m`, `MineSweeper/Helpers/WLNetworking/Configurations/WLNetworkPrivate.m`, `MineSweeper/Helpers/WLNetworking/Criteria/WLRequestCriteria.m`, `MineSweeper/Helpers/WLNetworking/LogComponents/WLLogger.m`, `MineSweeper/Helpers/WLNetworking/WLNetWorkingProcessFilter.m`, `MineSweeper/Resources/Address.plist`, `MineSweeper/Resources/Base.lproj/LaunchScreen.storyboard`, `MineSweeper/Resources/Base.lproj/Main.storyboard`, `MineSweeper/Resources/Assets.xcassets/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h1.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h2.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h3.imageset/Contents.json`, `MineSweeper/Resources/Assets.xcassets/test/h4.imageset/Contents.json`, `MineSweeper/Utilites/Godzippa/NSData+Godzippa.m`, `MineSweeper/Utilites/Godzippa/NSFileManager+Godzippa.m`, `MineSweeper/Utilites/IconFont/HQFontImage.m`, `MineSweeper/Utilites/IconFont/TBCityIconFont.m`, `MineSweeper/Utilites/IconFont/TBCityIconInfo.m`, `MineSweeper/Utilites/IconFont/UIImage+TBCityIconFont.m`, `MineSweeper/Utilites/IconFont/WLDicHQFontImage.m`, `MineSweeper/Utilites/UIView/UIView+Gradient.m`, `MineSweeper/Utilites/WLEmptyDataSet/UIScrollView+EmptyDataSet.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGridViewController.h`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGridViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGroupListViewController.h`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonGroupListViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonListViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonTableViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDCommonViewController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDNavigationController.m`, `MineSweeper/Vendors/Librarys/QMUI/Common/Controllers/QDTabBarViewController.m`.
- **Key Grounded Symbols**: `viewDidLoad`, `didReceiveMemoryWarning`, `init`, `setEditingPhoto`, `isEditingPhoto`, `imageBlock`, `setImageBlock`, `succesBlock`, `setSuccesBlock`, `failedBlock`, `setFailedBlock`, `choosePictureTitle`, `choosePictureimageBlock`, `imagePickerController`, `imagePickerControllerDidCancel`, `showAlertViewWithTitle`, `alertWithTitle`, `show`, `showWithPresentingViewController`, `postWithParams`, `getWithParams`, `updateFileWithParams`, `encodeWithCoder`, `initWithCoder`, `copyWithZone`, `shareInstance`, `getLocalUserInfoWithUserId`, `getLocalGroupInfoWithGroupId`, `getGroupInfoWithGroupId`, `getUserInfoWithUserId`, `getAllMembersOfGroup`, `refreshLogUserInfoCache`, `initWithAddress`, `initWithRCLocationMsg`, `onGetGeoCodeResult`, `showSelectAnnotation`, `_mapView`, `initWithStyle`, `initSubviews`, `beginPullDownRefreshingNew`, `beginPullUpRefreshingNew`, `searchController`, `willPresentSearchController`, `willDismissSearchController`, `loadData`, `updateUI`, `addTableHeaderInfo`, `addTableViewCell`, `searchChatHistory`, `clearChatMessageAlert`, `clearChatMessage`, `changeChatReject`, `changeChatTop`, `changeChatTopInfo`, `changeNotDisturb`, `changeNotDisurbInfo`, `quitBtn`, `lookMoreUserBtn`, `willDisplayConversationTableCell`, `onSelectedTableRow`, `rightBtnItemClicked`, `leftBtnItemClicked`, `searchFriendToAdd`, `createGroup`, `clearRCMessagesWithRedPacket`, `delete10MinuteMessageHistory`, `quitGroup`, `joinGroup`, `getHistoryMessage`, `addHeaderView`, `ImModelClient`, `IFriendModel`, `IGroupDetailInfo`, `IMyRedPacketResultModel`, `BMKMapView`, `BMKGeoCodeSearch`, `RCLocationMessage`, `QMUISearchController`, `QMUIPopupMenuView`, `QMUIModalPresentationViewController`, `RETableViewManager`, `REBoolItem`, `RETableViewItem`.