# CamKeen/Payment-Plan — Reimplementation Specification

- **Rank**: 55
- **Repository**: `CamKeen/Payment-Plan`
- **URL**: https://github.com/CamKeen/Payment-Plan
- **Commit / Snapshot**: `7e8bae121bc101d8b4738bd0899976d98c576fee` (`git_blobless`, branch `Boogie`)

## 1. Purpose and Scope

This repository implements version `22.7.0` of the modular Stripe iOS SDK (MIT-licensed), providing native iOS UI components and low-level client networking primitives for PCI-compliant payment collection, identity verification, financial account linking, and card scanning. Sensitive payment credentials transmit directly from the iOS client to Stripe servers rather than traversing merchant infrastructure.

**Core capabilities**:
- Prebuilt checkout UI (`PaymentSheet`) supporting more than ten payment methods, dynamic form definitions, billing and shipping address capture with autocomplete, and 39 localizations.
- Low-level Stripe API access (`STPAPIClient`), input validation (`STPCardValidator`), and Strong Customer Authentication via native 3D Secure 2 (`Stripe3DS2` subspec).
- Standalone, size-constrained Apple Pay integration (`StripeApplePay`) tailored for App Clips and PassKit checkout.
- Native bank account linking (`FinancialConnectionsSheet`), document identity verification (`IdentityVerificationSheet`), and CoreML optical card scanning (`StripeCardScan`).

**Explicit non-goals and boundaries**:
- Server-side Stripe secret-key operations are out of scope; merchant backends must create `PaymentIntent`, `SetupIntent`, `VerificationSession`, and `FinancialConnectionsSession` client secrets.
- Digital goods consumed inside an iOS app must use Apple In-App Purchase APIs rather than this SDK.
- Legacy iOS versions below iOS 12.0 are unsupported.

## 2. Tech Stack, Runtime, and Dependencies

The codebase comprises 4,175 files (~7.32 MB of programming source: Swift 5.0 primary at 5.77 MB across 1,244 files, Objective-C at 1.34 MB across 231 files plus 154 C files, alongside Ruby, Bash, HTML, JavaScript, CSS, and SCSS support assets).

| Category | Component | Version or Target | Manifest or Config |
| --- | --- | --- | --- |
| Language & Runtime | Swift & Objective-C (ARC) | Swift `5.0`, Xcode `13.2.1+` | `Stripe.podspec`, `Package.swift` |
| Platform Targets | iOS & macOS Catalyst | iOS `12.0+` (Card Scan `13.0+`, Identity web `14.3+`), Catalyst `10.15+` | `README.md`, `modules.yaml` |
| Apple Frameworks (Core) | `Foundation`, `UIKit`, `Security`, `WebKit`, `PassKit`, `Contacts`, `CoreLocation` | System SDK | `Stripe.podspec`, `StripeApplePay.podspec` |
| Apple Frameworks (Camera & ML) | `AVKit`, `CoreML`, `VideoToolbox`, `AVFoundation`, `Vision`, `ImageIO`, `CoreMedia`, `CoreGraphics` | Required in CameraCore; weak-linked in CardScan | `StripeCameraCore.podspec`, `StripeCardScan.podspec` |
| Apple Frameworks (Weak UI) | `SwiftUI` | Weak-linked | `Stripe.podspec`, `StripeFinancialConnections.podspec` |
| Package Distribution | SwiftPM, CocoaPods, Carthage, XCFrameworks | Carthage `0.37+`, Pod version `22.7.0` | `Package.swift`, `modules.yaml`, `.cocoapods.yml` |
| Build, Docs & Lint Tooling | `cocoapods`, `fastlane`, `jazzy` (`~> 0.14.1`), `mustache` (`~> 1.1.1`), `xcode-install` (`~> 2.6`), `octokit`, `rubyzip`, `sqlite3`, `dotstrings`, `CFPropertyList`, `plist`, `colorize`, `mail`, `mime-types`, `terminal-table` | Ruby Bundler | `Gemfile`, `stripe3ds2-support/Gemfile`, `.jazzy.yaml` |
| Static Analysis & CI | SwiftLint, FauxPas, CircleCI (`2.1`, macOS orb `2.0.0`) | CI-enforced | `.swiftlint.yml`, `FauxPasConfig/main.fauxpas.json`, `.circleci/config.yml` |

## 3. Architecture, Directory Layout, and Module Structure

The SDK is structured as an eight-module directed acyclic graph coordinated by `modules.yaml`, plus the `Stripe3DS2` Objective-C subspec bundled inside `Stripe.podspec`. Consumer-facing vertical modules (`StripeApplePay`, `StripeFinancialConnections`, and `StripeIdentity`) publicly re-export `StripeCore` via `@_exported import StripeCore` in their respective `StripeCore+Import.swift` files and consume internal cross-module APIs via `@_spi(STP) import StripeCore`.

| Module | Manifest & Key Inspected Files | Internal Deps | Catalyst | CI Size Budget (KB) | Responsibility |
| --- | --- | --- | --- | --- | --- |
| `StripeCore` | `StripeCore.podspec` | None | Yes | Unspecified | Shared networking (`STPAPIClient`), errors (`STPError`), analytics protocols, localization |
| `StripeUICore` | `StripeUICore.podspec`, `StripeUICore/StripeUICore/Source/Events.swift`, `StripeUICore/StripeUICore/Source/Image.swift` | `StripeCore` | Yes | Unspecified | Shared UI event propagation (`sendEventToSubviews`), brand asset lookup (`Image`) |
| `StripeCameraCore` | `StripeCameraCore.podspec`, `StripeCameraCore/StripeCameraCore/Source/CameraExifMetadata.swift`, `StripeCameraCore/StripeCameraCore/Source/Categories/CGRect+StripeCameraCore.swift` | `StripeCore` | No | Unspecified | Camera EXIF extraction (`CameraExifMetadata`) and square-crop geometry transforms |
| `StripeApplePay` | `StripeApplePay.podspec`, `StripeApplePay/README.md`, `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift`, `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPAPIClient+ApplePay.swift` | `StripeCore` | Yes | 500 compressed, 1,100 uncompressed, 100 delta | Lightweight PassKit Apple Pay context, error translation, contact and test stub extensions |
| `Stripe` | `Stripe.podspec`, `Stripe/APIRequest.swift`, `Stripe/AddPaymentMethodViewController.swift`, `Stripe/AddressViewController.swift`, `Stripe/AutoCompleteViewController.swift`, `Stripe/Resources/form_specs.json`, `Stripe/Resources/au_becs_bsb.json` | `StripeCore`, `StripeUICore`, `StripeApplePay` | Yes | 100 delta | Main payments SDK, `PaymentSheet`, address & mandate views, payment analytics, `Stripe3DS2` subspec, `PanModal` |
| `StripeIdentity` | `StripeIdentity.podspec`, `StripeIdentity/README.md`, `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheet.swift`, `StripeIdentity/StripeIdentity/Source/VerificationSheetAnalytics.swift` | `StripeCore` | No | 1,500 compressed, 3,000 uncompressed, 100 delta | Native and web-fallback document identity verification flow and session analytics |
| `StripeCardScan` | `StripeCardScan.podspec` | `StripeCore` | No | Unspecified | CoreML and Vision credit and debit card optical scanner with compiled `.mlmodelc` assets |
| `StripeFinancialConnections` | `StripeFinancialConnections.podspec`, `StripeFinancialConnections/README.md`, `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheet.swift`, `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheetError.swift` | `StripeCore`, `StripeUICore` | Unspecified | 1,500 compressed, 3,000 uncompressed, 100 delta | Modal financial account linking sheet returning sessions or bank account tokens |
| `IntegrationTester` & Tests | `IntegrationTester/IntegrationTester/Models/BackendModel.swift`, `IntegrationTester/IntegrationTester/Models/ApplePayModel.swift`, `IntegrationTester/IntegrationTester/Models/PaymentsModels.swift`, `Tests/MockFiles/paymentIntentResponse.json` | `Stripe` | Unspecified | Unspecified | End-to-end test harness, JSON API contract fixtures, CocoaPods installation verification, and example apps |

Additional UI and payment support files in `Stripe` include `Stripe/AUBECSMandate.swift`, `Stripe/AddressSearchResult.swift`, `Stripe/AddressViewController+Configuration.swift`, `Stripe/AffirmCopyLabel.swift`, `Stripe/AfterpayPriceBreakdownView.swift`, `Stripe/Analytic+Payments.swift`, `Stripe/AnalyticsHelper.swift`, `Stripe/Appearance+FontScaling.swift`, `Stripe/AutoCompleteConstants.swift`, `Stripe/BankAccountInfoView.swift`, and `Stripe/BoolReference.swift`. Documentation for example integrations resides in `Example/README.md`, `Example/Basic Integration/README.md`, `Example/Non-Card Payment Examples/README.md`, `Example/PaymentSheet Example/README.md`, and `Example/UI Examples/README.md`.

## 4. Entry Points and Execution Flow

Because this repository delivers embeddable iOS frameworks rather than a standalone executable daemon or CLI server, execution begins when a host iOS application invokes one of the public SDK sheet or context entry points:

1. **Apple Pay Flow (`STPApplePayContext`)**: Host app constructs a `PKPaymentRequest` via `StripeAPI.paymentRequest(withMerchantIdentifier:country:currency:)`, initializes `STPApplePayContext` with an `ApplePayContextDelegate` (or `STPApplePayContextDelegate`), and calls `presentApplePay(from:completion:)` (`StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift`). PassKit presents the system payment sheet, triggers `paymentAuthorizationController(_:didAuthorizePayment:handler:)`, calls `_completePayment(with:completion:)` to create a Stripe `PaymentMethod` and obtain a `PaymentIntent` or `SetupIntent` client secret from the merchant delegate, confirms the intent with Stripe, and concludes in `paymentAuthorizationControllerDidFinish(_:)` via `callDidCompleteDelegate(status:error:)`.
2. **Financial Connections Flow (`FinancialConnectionsSheet`)**: Host app initializes `FinancialConnectionsSheet` with a session client secret and invokes `present(from:completion:)` or `presentForToken(from:completion:)` (`StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheet.swift`). The sheet retains itself via a wrapped completion closure, presents a `HostController`, logs `FinancialConnectionsSheetCompletionAnalytic`, dismisses the view controller in `hostController(_:viewController:didFinish:)`, and delivers `FinancialConnectionsSheet.Result` or `FinancialConnectionsSheet.TokenResult`.
3. **Identity Verification Flow (`IdentityVerificationSheet`)**: Host app calls `IdentityVerificationSheet.present(from:completion:)` (`StripeIdentity/StripeIdentity/Source/IdentityVerificationSheet.swift`), which starts time-to-screen tracking, presents either the native `VerificationSheetControllerProtocol` or the iOS 14.3+ `VerificationFlowWebViewController`, logs `VerificationSheetCompletionAnalytic`, and returns `IdentityVerificationSheet.VerificationFlowResult`.
4. **Payments UI & Intent Confirmation (`Stripe` & `IntegrationTester`)**: As demonstrated in `IntegrationTester/IntegrationTester/Models/PaymentsModels.swift` and `IntegrationTester/IntegrationTester/Models/BackendModel.swift`, the host app fetches a publishable key (`BackendModel.loadPublishableKey`) and intent client secret (`BackendModel.fetchPaymentIntent` or `BackendModel.fetchSetupIntent`), configures `STPPaymentIntentParams` or `STPSetupIntentConfirmParams` (plus `returnURL` and `STPPaymentHandler.shared().simulateAppToAppRedirect`), and confirms via `STPPaymentHandler` or `PaymentSheet` view controllers (`Stripe/AddPaymentMethodViewController.swift`, `Stripe/AddressViewController.swift`, `Stripe/AutoCompleteViewController.swift`).

```text
Host App -> Merchant Backend (create_pi, setup, get_pub_key) -> Client Secret
         -> SDK Entry Point (STPApplePayContext | FinancialConnectionsSheet | IdentityVerificationSheet | PaymentSheet)
         -> Native UI / PassKit / WebKit -> Stripe API -> Analytics Log -> Completion Callback(Result | Status, Error?)
```

## 5. Core Data Models, Schemas, and State

Core runtime models consist of strongly typed Swift value structs, frozen result enums, Objective-C interoperable context classes, and JSON-backed payment method fixtures.

```swift
// Core Sheet Results, Analytics, and Geometry Contracts
@frozen public enum FinancialConnectionsSheet.Result { case completed(session: Session), failed(error: Error), canceled }
@frozen public enum FinancialConnectionsSheet.TokenResult { case completed(result: (session: Session, token: Token?)), failed(error: Error), canceled }
@frozen public enum IdentityVerificationSheet.VerificationFlowResult { case flowCompleted, flowCanceled, flowFailed(error: Error) }

protocol VerificationSheetAnalytic: Analytic {}
struct VerificationSheetPresentedAnalytic: VerificationSheetAnalytic { /* verificationSessionId */ }
struct VerificationSheetClosedAnalytic: VerificationSheetAnalytic { /* verificationSessionId, sessionResult */ }
struct VerificationSheetFailedAnalytic: VerificationSheetAnalytic, ErrorAnalytic { /* verificationSessionId, error */ }

@frozen @_spi(STP) public enum STPEvent { /* view hierarchy broadcast events */ }
@_spi(STP) public protocol EventHandler { func handleEvent(_ event: STPEvent) }
@_spi(STP) public enum Image: String, ImageMaker, CaseIterable { static func brandImage(named name: String) -> Image? }
@_spi(STP) public struct CameraExifMetadata: Equatable { /* ImageIO & CoreMedia EXIF fields */ }
```

| Model or Entity | Defining File | Kind & Conformance | State Invariants & Key Fields |
| --- | --- | --- | --- |
| `STPApplePayContext.PaymentState`, `STPApplePayContext.PaymentStatus`, `STPPaymentState` | `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift` | Internal `enum`, `@frozen public enum`, `Int` `enum` | Tracks lifecycle from Apple Pay presentation through authorization, Stripe confirmation, and terminal status callback |
| `_stpinternal_ApplePayContextDidCreatePaymentMethodStorage`, `_stpinternal_ApplePayContextDidCompleteStorage` | `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext+LegacySupport.swift` | `@objc @_spi(STP) public class: NSObject` | Type-erased Objective-C storage wrappers bridging modern Swift Apple Pay closures to legacy Obj-C selectors |
| `StripeContact`, `StripeAPI.BillingDetails` | `StripeApplePay/StripeApplePay/Source/Extensions/BillingDetails+ApplePay.swift` | Extensions on Stripe contact and billing structs | Maps `CNPostalAddress` (`line1`, `city`, `state`, `postalCode`, uppercased `country`) and sanitized `CNPhoneNumber`; empty strings become `nil` |
| `VerificationClientSecret` | `StripeIdentity/StripeIdentity/Source/VerificationClientSecret.swift` | `struct` | Parses and stores `verificationSessionId` required by identity analytics; asserted non-nil on completed and canceled results |
| `IdentityVerificationSheet.Configuration` | `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheet.swift` | `public struct` | Configures presentation branding and behavior for native and web identity verification |
| `FinancialConnectionsSheetError`, `IdentityVerificationSheetError` | `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheetError.swift`, `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheetError.swift` | `public enum: Error, LocalizedError, AnalyticLoggableError` | Serialize to `["domain": String, "code": errorCode]` for structured error telemetry |
| `MyApplePayBackendModel`, `MyPIModel`, `MySIModel` | `IntegrationTester/IntegrationTester/Models/ApplePayModel.swift`, `IntegrationTester/IntegrationTester/Models/PaymentsModels.swift` | `ObservableObject` SwiftUI test models | Hold `intentParams`, `paymentStatus` (`STPPaymentStatus` or `STPPaymentHandlerActionStatus`), `lastPaymentError`, and `integrationMethod` |

**Static Schemas and JSON Contract Fixtures**:
- Runtime bundled data: `Stripe/Resources/form_specs.json` defines declarative field layouts for dynamic payment method forms, and `Stripe/Resources/au_becs_bsb.json` stores Australian BECS Direct Debit BSB bank lookup metadata.
- API deserialization fixtures: `Tests/MockFiles/paymentIntentResponse.json` and 18 schema fixtures under `Tests/Tests` (`Tests/Tests/3DSSource.json`, `Tests/Tests/AlipaySource.json`, `Tests/Tests/ApplePayPaymentMethod.json`, `Tests/Tests/BacsDebitPaymentMethod.json`, `Tests/Tests/BancontactSource.json`, `Tests/Tests/BankAccount.json`, `Tests/Tests/Card.json`, `Tests/Tests/CardPaymentMethod.json`, `Tests/Tests/CardSource.json`, `Tests/Tests/Customer.json`, `Tests/Tests/EPSSource.json`, `Tests/Tests/EphemeralKey.json`, `Tests/Tests/FileUpload.json`, `Tests/Tests/GiropaySource.json`, `Tests/Tests/MultibancoSource.json`, `Tests/Tests/P24Source.json`, `Tests/Tests/PaymentIntent.json`, `Tests/Tests/SEPADebitSource.json`) define the canonical Stripe REST response payloads tested across payment methods, sources, tokens, customers, ephemeral keys, and file uploads.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Public and SPI Swift and Objective-C Interfaces

| Interface or Method | Exact Signature | Module File |
| --- | --- | --- |
| Present Apple Pay | `public func presentApplePay(from window: UIWindow?, completion: STPVoidBlock? = nil)` | `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift` |
| Legacy Obj-C Present (Deprecated) | `@objc(presentApplePayOnViewController:completion:) public func presentApplePay(...)` | `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift` |
| PassKit Error Converter | `public class func pkPaymentError(forStripeError stripeError: Error?) -> Error?` | `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPAPIClient+ApplePay.swift` |
| Simulated Apple Pay Helpers | `@_spi(STP) public func stp_isSimulated() -> Bool`; `public class func stp_testTransactionIdentifier() -> String?` | `StripeApplePay/StripeApplePay/Source/Extensions/PKPayment+Stripe.swift` |
| Present Financial Connections | `public func present(from presentingViewController: UIViewController, completion: @escaping (Result) -> ())` | `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheet.swift` |
| Present Financial Connections Token | `public func presentForToken(from presentingViewController: UIViewController, completion: @escaping (TokenResult) -> ())` | `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheet.swift` |
| Present Identity Verification | `@available(iOSApplicationExtension, unavailable) public func present(from presentingViewController: UIViewController, completion: @escaping (VerificationFlowResult) -> Void)` | `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheet.swift` |
| Subview Event Dispatch | `@_spi(STP) public func sendEventToSubviews(_ event: STPEvent, from view: UIView)` | `StripeUICore/StripeUICore/Source/Events.swift` |
| Brand Asset Lookup | `static func brandImage(named name: String) -> Image?` | `StripeUICore/StripeUICore/Source/Image.swift` |
| Crop Box Denormalization | `func convertFromNormalizedCenterCropSquare(toOriginalSize originalSize: CGSize) -> CGRect` | `StripeCameraCore/StripeCameraCore/Source/Categories/CGRect+StripeCameraCore.swift` |

Delegate protocols governing PassKit and modal controllers include `_stpinternal_STPApplePayContextDelegateBase`, `ApplePayContextDelegate`, `STPApplePayContextDelegate`, `HostControllerDelegate`, `VerificationFlowWebViewControllerDelegate` (gated to `@available(iOS 14.3, *)` and unavailable in app extensions), and `VerificationSheetControllerDelegate`.

### Integration Test Merchant Backend HTTP Protocol

Defined in `IntegrationTester/IntegrationTester/Models/BackendModel.swift`, `BackendModel.getAPI(method:params:completion:)` sends `POST` requests with pretty-printed JSON bodies and JSON `Content-Type` and `Accept` headers via `URLSession.shared.dataTask`:

| Example Endpoint URL | Method | Request JSON Payload | Expected Response JSON Key | Swift Return Type |
| --- | --- | --- | --- | --- |
| `POST https://backend.example.com/create_pi` | `fetchPaymentIntent` | `{"integration_method": "<rawValue>"}` | `"paymentIntent"` (`String`) | `STPPaymentIntentParams?` |
| `POST https://backend.example.com/setup` | `fetchSetupIntent` | Caller dictionary (`[:]`) | `"setupIntent"` (`String`) | `STPSetupIntentConfirmParams?` |
| `POST https://backend.example.com/get_pub_key` | `loadPublishableKey` | `{"integration_method": "<rawValue>"}` | `"publishableKey"` (`String`) | `String` (asserts on missing key) |

### Developer and CI CLI Commands

- `bundle install && bundle exec fastlane stripeios_tests` — installs Ruby dependencies from `Gemfile` and runs the iOS test suite (`README.md`, `fastlane/README.md`).
- `carthage bootstrap --platform iOS --configuration Release --no-use-binaries --cache-builds --use-xcframeworks` — resolves and builds Carthage XCFramework dependencies (`.circleci/config.yml`).
- `pod try` — launches the UI Examples workspace configured in `.cocoapods.yml`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Apple Pay Dynamic Delegate Forwarding and Lifecycle (`STPApplePayContext`)

PassKit checks `PKPaymentAuthorizationControllerDelegate` conformance via `responds(to:)` at presentation time to decide whether to enable dynamic shipping contact and shipping method callbacks. `STPApplePayContext` overrides `responds(to:)` using `_delegateToAppleDelegateMapping() -> [Selector: Selector]` so optional callbacks (`paymentAuthorizationController(_:didSelectShippingContact:handler:)` and `paymentAuthorizationController(_:didSelectShippingMethod:handler:)`) are advertised to PassKit if and only if the merchant delegate implements the corresponding `_stpinternal_STPApplePayContextDelegateBase` selector.

During authorization:
1. PassKit invokes `paymentAuthorizationController(_:didAuthorizePayment:handler:)`.
2. `_completePayment(with:completion:)` extracts shipping details via `_shippingDetails(from:)`, creates a Stripe `PaymentMethod`, and invokes the delegate (directly or via `_stpinternal_STPApplePayContextLegacyHelper.performDidCreatePaymentMethod` for legacy Objective-C delegates) to retrieve the intent client secret.
3. Upon Stripe confirmation, PassKit receives `PKPaymentAuthorizationResult` containing `.success` or `.failure` plus translated errors from `STPAPIClient.pkPaymentError(forStripeError:)`.
4. After sheet dismissal, `paymentAuthorizationControllerDidFinish(_:)` cleans up state in `_end()` and invokes `callDidCompleteDelegate(status:error:)` (or `_stpinternal_STPApplePayContextLegacyHelper.performDidComplete`).

### 7.2 PassKit Error Translation, Contact Sanitization, and Simulator Stubbing

- **ZIP Error Mapping** (`STPAPIClient+ApplePay.swift`): `pkPaymentError(forStripeError:)` returns `nil` for `nil` input. When `(stripeError as NSError).domain == STPError.stripeDomain` and `userInfo[STPError.cardErrorCodeKey]` equals `STPCardErrorCode.incorrectZip.rawValue`, it produces a `PKPaymentError` with code `.billingContactInvalidError` and sets `userInfo[PKPaymentErrorKey.postalAddressUserInfoKey.rawValue] = CNPostalAddressPostalCodeKey`, instructing iOS to focus the billing postal code field.
- **Contact Sanitization** (`BillingDetails+ApplePay.swift`): `StripeContact.setAddressFromCNPostal(_:)` assigns `street` to `line1`, `city`, `state`, `postalCode`, and `isoCountryCode.uppercased()` to `country`, routing each through `stringIfHasContentsElseNil` so blank strings become `nil`. `StripeContact.sanitizedPhoneString(from:)` applies equivalent non-empty sanitization to `CNPhoneNumber`.
- **Simulator Stub Identifier** (`PKPayment+Stripe.swift`): `stp_isSimulated()` identifies stubbed Apple Pay payments on iOS Simulator. `stp_testTransactionIdentifier()` strips `"~"` from `UUID().uuidString`, encodes amount `0` multiplied by `10^2` cents, and returns `"ApplePayStubs~4242424242424242~0~USD~<uuid>"`.

### 7.3 Modal Sheet Self-Retention, Token Projection, and Analytics

Both `FinancialConnectionsSheet.present(from:completion:)` and `IdentityVerificationSheet.present(from:completion:)` solve ephemeral sheet deallocation by overwriting `self.completion` with a closure that strongly captures `self`, emits completion analytics, calls the consumer callback, and clears `self.completion = nil` to release the retain cycle.

```swift
// FinancialConnectionsSheet completion lifecycle & token projection
func present(from vc: UIViewController, completion: @escaping (Result) -> Void) {
    self.completion = { result in
        self.analyticsClient.log(analytic: FinancialConnectionsSheetCompletionAnalytic.make(
            clientSecret: self.financialConnectionsSessionClientSecret, result: result
        ), apiClient: self.apiClient)
        completion(result)
        self.completion = nil
    }
    // Present HostController; hostController(_:viewController:didFinish:) dismisses animated then invokes self.completion?(result)
}
func presentForToken(from vc: UIViewController, completion: @escaping (TokenResult) -> Void) {
    present(from: vc) { result in
        switch result {
        case .completed(let session): completion(.completed(result: (session: session, token: session.bankAccountToken)))
        case .failed(let error):      completion(.failed(error: error))
        case .canceled:               completion(.canceled)
        }
    }
}
```

In `IdentityVerificationSheet.present(from:completion:)`, `analyticsClient.startTrackingTimeToScreen(from: nil)` executes before presentation. On finish, `verificationSessionId` resolves via `self.clientSecret?.verificationSessionId ?? self.verificationSheetController?.apiClient.verificationSessionId`, and `VerificationSheetCompletionAnalytic.make(verificationSessionId:sessionResult:)` maps `.flowCompleted` (`"flow_completed"`) and `.flowCanceled` to `VerificationSheetClosedAnalytic` (asserting `verificationSessionId != nil`) and failures to `VerificationSheetFailedAnalytic`.

### 7.4 View-Tree Event Propagation and Brand Icon Lookup

`sendEventToSubviews(_:from:)` (`StripeUICore/StripeUICore/Source/Events.swift`) performs a synchronous pre-order depth-first traversal: if `view` conforms to `EventHandler`, it calls `view.handleEvent(event)`, then recurses on every child in `view.subviews`. `Image.brandImage(named:)` (`StripeUICore/StripeUICore/Source/Image.swift`) maps card network names via `Image(rawValue: "brand_\(name)")`.

### 7.5 ML Bounding-Box Coordinate Transform and Redirect Rules

Camera ML models operate on center-cropped square frames. `CGRect.convertFromNormalizedCenterCropSquare(toOriginalSize:)` (`StripeCameraCore/StripeCameraCore/Source/Categories/CGRect+StripeCameraCore.swift`) maps normalized `[0, 1]` square-crop coordinates back to the original camera frame aspect ratio:

```swift
func convertFromNormalizedCenterCropSquare(toOriginalSize originalSize: CGSize) -> CGRect {
    let croppedWidth = min(originalSize.width, originalSize.height)
    let scaleX = croppedWidth / originalSize.width
    let scaleY = croppedWidth / originalSize.height
    return CGRect(
        x: (minX - 0.5) * scaleX + 0.5,
        y: (minY - 0.5) * scaleY + 0.5,
        width: width * scaleX,
        height: height * scaleY
    )
}
```

For payment redirects (`IntegrationTester/IntegrationTester/Models/PaymentsModels.swift`), `MyPIModel.preparePaymentIntent()` sets `STPPaymentHandler.shared().simulateAppToAppRedirect` to `true` only when `integrationMethod` is `.weChatPay` or `.alipay` (`false` otherwise), attaches default payment method params and options, and excludes `returnURL` for `.weChatPay` (the sole supported method forbidding a return URL).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Matrix

| Mechanism | Source File | Key Settings |
| --- | --- | --- |
| Module Registry | `modules.yaml` | Defines podspec, Xcode scheme, framework name, Catalyst flag, localization targets, enum string generation, binary size limits, Jazzy doc bundles, and `pod_push_order` |
| Swift Style & Lint | `.swiftlint.yml` | Disables `line_length` and `type_body_length`; enables 25 opt-in rules (`force_try`, `empty_count`, `private_outlet`, `file_header`, `single_test_class`, `overridden_super_call`, `prohibited_super_call`); caps `function_parameter_count` warning at 4, `large_tuple` at 4 warning and 5 error, `vertical_whitespace` at 2 empty lines; enforces Stripe copyright header regex |
| Objective-C Lint | `FauxPasConfig/main.fauxpas.json` | Static analysis rules for Objective-C sources (`Stripe3DS2`) |
| Documentation | `.jazzy.yaml` | `clean: true`, `sdk: iphonesimulator`, `skip_undocumented: true`, `hide_documentation_coverage: true`, author `Stripe` |
| Host App Privacy | `README.md` | Requires `NSCameraUsageDescription` in host app `Info.plist` when enabling iOS 13+ card scanning |
| CI Pipelines | `.circleci/config.yml` | Shallow Git clones (`--depth 1`), local Bundler vendor caching (`v14-stp-bundle-xcode-132-cache`, `v14-stp-bundle-xcode-133-cache`), Carthage build caching (`v14-stp-carthage-xcode-133-cache`) |

### Error Taxonomy and Edge Cases

- **Analytic-Loggable Errors**: `FinancialConnectionsSheetError` and `IdentityVerificationSheetError` conform to `LocalizedError` and `@_spi(STP) AnalyticLoggableError`. `FinancialConnectionsSheetError.analyticLoggableSerializeForLogging()` emits `["domain": "Stripe.FinancialConnectionsSheetError", "code": errorCode]`, while `IdentityVerificationSheetError.analyticLoggableSerializeForLogging()` emits `["domain": (self as NSError).domain, "code": errorCode]`.
- **Fallback Context Errors**: `STPApplePayContext.makeUnknownError(message:)` creates descriptive `NSError` instances when PassKit or delegate responses enter unexpected states.
- **App Extension & OS Gating**: Window-less `STPApplePayContext.presentApplePay` and `IdentityVerificationSheet.present(from:completion:)` are marked `@available(iOSApplicationExtension, unavailable)`; extensions must supply an explicit `UIWindow?` via `presentApplePay(from:completion:)`. `VerificationFlowWebViewControllerDelegate` is gated to `@available(iOS 14.3, *)`.
- **Test Harness Assertions**: `BackendModel.loadPublishableKey` invokes `assertionFailure` if `"publishableKey"` is missing; `VerificationSheetCompletionAnalytic.make` asserts `verificationSessionId != nil` on completed and canceled flows.

### Packaging and Deployment

CocoaPods release publishing strictly follows `pod_push_order` in `modules.yaml` so upstream podspecs resolve cleanly: `StripeCore.podspec` -> `StripeUICore.podspec` -> `StripeCameraCore.podspec` -> `StripeApplePay.podspec` -> `Stripe.podspec` -> `StripeIdentity.podspec` -> `StripeCardScan.podspec` -> `StripeFinancialConnections.podspec`. Manual integrators must embed all five XCFrameworks (`Stripe`, `Stripe3DS2`, `StripeApplePay`, `StripeCore`, `StripeUICore`), or `StripeCore` alongside `StripeApplePay` for App Clips.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Test, and Verification Commands

1. **Install prerequisites**: Xcode `13.2.1+`, Ruby Bundler, and Carthage `0.37+` (`brew install carthage`).
2. **Bootstrap dependencies**: Run `bundle install` (reading `Gemfile`) and `carthage bootstrap --platform iOS --configuration Release --no-use-binaries --cache-builds --use-xcframeworks` (`.circleci/config.yml`).
3. **Execute automated tests**: Run `bundle exec fastlane stripeios_tests` (`README.md`, `fastlane/README.md`). For Xcode snapshot tests on target `StripeiOS`, select the **iPhone 12 mini, iOS 15.4** simulator so UI snapshots match reference images.
4. **Verify CocoaPods packaging**: Validate Objective-C and Swift integration matrices defined by `Tests/installation_tests/cocoapods/with_frameworks_objc/Podfile`, `Tests/installation_tests/cocoapods/with_frameworks_swift/Podfile`, and `Tests/installation_tests/cocoapods/without_frameworks_objc/Podfile`, plus `stripe3ds2-support/Podfile`.

### Ordered Reimplementation Roadmap

1. **Foundation (`StripeCore`)**: Implement `STPAPIClient`, `STPError`, `STPCardErrorCode`, `StripeAPI` models (`BillingDetails`, `ShippingDetails`), `STPAnalyticsProtocol`, `Analytic`, `ErrorAnalytic`, `AnalyticLoggableError`, and localization bundle loading.
2. **Shared UI & Camera Primitives (`StripeUICore`, `StripeCameraCore`)**: Implement recursive `sendEventToSubviews(_:from:)`, `STPEvent`, `EventHandler`, `Image.brandImage(named:)`, `CameraExifMetadata`, and `CGRect.convertFromNormalizedCenterCropSquare(toOriginalSize:)`.
3. **Apple Pay (`StripeApplePay`)**: Re-export `StripeCore`; implement `STPApplePayContext` with dynamic `responds(to:)` forwarding, `_completePayment(with:completion:)`, legacy Objective-C storage helpers, `STPAPIClient.pkPaymentError(forStripeError:)`, `StripeContact` sanitization, and `PKPayment` simulator stub utilities.
4. **Payments Core & 3DS2 (`Stripe`)**: Implement `APIRequest`, `PaymentSheet`, `STPPaymentHandler`, `STPCardValidator`, dynamic form rendering from `Stripe/Resources/form_specs.json`, AU BECS routing from `Stripe/Resources/au_becs_bsb.json`, address autocomplete controllers, payment analytics, and the Objective-C `Stripe3DS2` subspec.
5. **Vertical SDKs (`StripeIdentity`, `StripeCardScan`, `StripeFinancialConnections`)**: Implement `IdentityVerificationSheet` (native and iOS 14.3+ web delegates, `VerificationClientSecret`, `VerificationSheetCompletionAnalytic`), CoreML card scanning with camera privacy gating, and `FinancialConnectionsSheet` (`present`, `presentForToken`, `HostControllerDelegate`, `FinancialConnectionsSheetError`).
6. **Test Harness & Contract Validation**: Rebuild `IntegrationTester` (`BackendModel`, `MyApplePayBackendModel`, `MyPIModel`, `MySIModel`), validate deserialization against all 19 JSON fixtures in `Tests/MockFiles/paymentIntentResponse.json` and `Tests/Tests`, and enforce `.swiftlint.yml` and `modules.yaml` size budgets.

### Grounded Source Provenance

**Inspected File Paths**:
- Manifests & Configs: `Package.swift`, `Gemfile`, `stripe3ds2-support/Gemfile`, `stripe3ds2-support/Podfile`, `Stripe.podspec`, `StripeApplePay.podspec`, `StripeCameraCore.podspec`, `StripeCardScan.podspec`, `StripeCore.podspec`, `StripeFinancialConnections.podspec`, `StripeIdentity.podspec`, `StripeUICore.podspec`, `modules.yaml`, `.circleci/config.yml`, `.cocoapods.yml`, `.jazzy.yaml`, `.swiftlint.yml`, `FauxPasConfig/main.fauxpas.json`
- Documentation: `README.md`, `CONTRIBUTING.md`, `fastlane/README.md`, `StripeApplePay/README.md`, `StripeFinancialConnections/README.md`, `StripeIdentity/README.md`, `Example/README.md`, `Example/Basic Integration/README.md`, `Example/Non-Card Payment Examples/README.md`, `Example/PaymentSheet Example/README.md`, `Example/UI Examples/README.md`
- Core Swift Sources: `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext.swift`, `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPApplePayContext+LegacySupport.swift`, `StripeApplePay/StripeApplePay/Source/ApplePayContext/STPAPIClient+ApplePay.swift`, `StripeApplePay/StripeApplePay/Source/Blocks.swift`, `StripeApplePay/StripeApplePay/Source/StripeCore+Import.swift`, `StripeApplePay/StripeApplePay/Source/Extensions/BillingDetails+ApplePay.swift`, `StripeApplePay/StripeApplePay/Source/Extensions/PKContact+Stripe.swift`, `StripeApplePay/StripeApplePay/Source/Extensions/PKPayment+Stripe.swift`, `StripeCameraCore/StripeCameraCore/Source/CameraExifMetadata.swift`, `StripeCameraCore/StripeCameraCore/Source/Categories/CGRect+StripeCameraCore.swift`, `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheet.swift`, `StripeFinancialConnections/StripeFinancialConnections/Source/FinancialConnectionsSheetError.swift`, `StripeFinancialConnections/StripeFinancialConnections/Source/Placeholder.swift`, `StripeFinancialConnections/StripeFinancialConnections/Source/StripeCore+Import.swift`, `StripeIdentity/StripeIdentity/Source/Enums+CustomStringConvertible.swift`, `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheet.swift`, `StripeIdentity/StripeIdentity/Source/IdentityVerificationSheetError.swift`, `StripeIdentity/StripeIdentity/Source/StripeCore+Import.swift`, `StripeIdentity/StripeIdentity/Source/VerificationClientSecret.swift`, `StripeIdentity/StripeIdentity/Source/VerificationSheetAnalytics.swift`, `StripeUICore/StripeUICore/Source/Events.swift`, `StripeUICore/StripeUICore/Source/Image.swift`, `Stripe/APIRequest.swift`, `Stripe/AUBECSMandate.swift`, `Stripe/AddPaymentMethodViewController.swift`, `Stripe/AddressSearchResult.swift`, `Stripe/AddressViewController+Configuration.swift`, `Stripe/AddressViewController.swift`, `Stripe/AffirmCopyLabel.swift`, `Stripe/AfterpayPriceBreakdownView.swift`, `Stripe/Analytic+Payments.swift`, `Stripe/AnalyticsHelper.swift`, `Stripe/Appearance+FontScaling.swift`, `Stripe/AutoCompleteConstants.swift`, `Stripe/AutoCompleteViewController.swift`, `Stripe/BankAccountInfoView.swift`, `Stripe/BoolReference.swift`
- Resources, Integration Harness & Test Fixtures: `Stripe/Resources/au_becs_bsb.json`, `Stripe/Resources/form_specs.json`, `LocalizationTester/Assets.xcassets/Contents.json`, `StripeiOSTestHostApp/Assets.xcassets/Contents.json`, `IntegrationTester/IntegrationTester/Models/ApplePayModel.swift`, `IntegrationTester/IntegrationTester/Models/BackendModel.swift`, `IntegrationTester/IntegrationTester/Models/PaymentsModels.swift`, `Tests/MockFiles/paymentIntentResponse.json`, `Tests/Tests/3DSSource.json`, `Tests/Tests/AlipaySource.json`, `Tests/Tests/ApplePayPaymentMethod.json`, `Tests/Tests/BacsDebitPaymentMethod.json`, `Tests/Tests/BancontactSource.json`, `Tests/Tests/BankAccount.json`, `Tests/Tests/Card.json`, `Tests/Tests/CardPaymentMethod.json`, `Tests/Tests/CardSource.json`, `Tests/Tests/Customer.json`, `Tests/Tests/EPSSource.json`, `Tests/Tests/EphemeralKey.json`, `Tests/Tests/FileUpload.json`, `Tests/Tests/GiropaySource.json`, `Tests/Tests/MultibancoSource.json`, `Tests/Tests/P24Source.json`, `Tests/Tests/PaymentIntent.json`, `Tests/Tests/SEPADebitSource.json`, `Tests/installation_tests/cocoapods/with_frameworks_objc/Podfile`, `Tests/installation_tests/cocoapods/with_frameworks_swift/Podfile`, `Tests/installation_tests/cocoapods/without_frameworks_objc/Podfile`

**Inspected Symbols**:
`MyApplePayBackendModel`, `MyApplePayBackendModel.pay`, `MyApplePayBackendModel.applePayContext`, `BackendModel`, `BackendModel.fetchPaymentIntent`, `BackendModel.fetchSetupIntent`, `BackendModel.loadPublishableKey`, `BackendModel.getAPI`, `MySIModel`, `MySIModel.prepareSetupIntent`, `MySIModel.onCompletion`, `MyPIModel`, `MyPIModel.preparePaymentIntent`, `MyPIModel.onCompletion`, `CameraExifMetadata`, `FinancialConnectionsSheet`, `FinancialConnectionsSheet.Result`, `FinancialConnectionsSheet.TokenResult`, `FinancialConnectionsSheet.presentForToken`, `FinancialConnectionsSheet.present`, `FinancialConnectionsSheet.hostController`, `FinancialConnectionsSheetError`, `FinancialConnectionsSheetError.analyticLoggableSerializeForLogging`, `IdentityVerificationSheet`, `IdentityVerificationSheet.VerificationFlowResult`, `IdentityVerificationSheet.Configuration`, `IdentityVerificationSheet.present`, `IdentityVerificationSheet.verificationFlowWebViewController`, `IdentityVerificationSheet.verificationSheetController`, `IdentityVerificationSheetError`, `IdentityVerificationSheetError.analyticLoggableSerializeForLogging`, `VerificationClientSecret`, `VerificationSheetAnalytic`, `VerificationSheetPresentedAnalytic`, `VerificationSheetClosedAnalytic`, `VerificationSheetFailedAnalytic`, `VerificationSheetCompletionAnalytic`, `VerificationSheetCompletionAnalytic.make`, `sendEventToSubviews`, `STPEvent`, `EventHandler`, `Image`, `Image.brandImage`, `STPAPIClient`, `STPAPIClient.pkPaymentError`, `_stpinternal_ApplePayContextDidCreatePaymentMethodStorage`, `_stpinternal_ApplePayContextDidCompleteStorage`, `_stpinternal_STPApplePayContextDelegateBase`, `ApplePayContextDelegate`, `STPApplePayContext`, `STPApplePayContext.presentApplePay`, `STPApplePayContext.responds`, `STPApplePayContext._delegateToAppleDelegateMapping`, `STPApplePayContext._end`, `STPApplePayContext._shippingDetails`, `STPApplePayContext.paymentAuthorizationController`, `STPApplePayContext.paymentAuthorizationControllerDidFinish`, `STPApplePayContext.presentationWindow`, `STPApplePayContext._completePayment`, `STPApplePayContext.callDidCompleteDelegate`, `STPApplePayContext.makeUnknownError`, `STPApplePayContext.PaymentState`, `STPApplePayContext.PaymentStatus`, `ModernApplePayContext`, `STPPaymentState`, `_stpinternal_STPApplePayContextLegacyHelper`, `_stpinternal_STPApplePayContextLegacyHelper.performDidCreatePaymentMethod`, `_stpinternal_STPApplePayContextLegacyHelper.performDidComplete`, `StripeContact`, `StripeContact.sanitizedPhoneString`, `StripeContact.setAddressFromCNPostal`, `StripeAPI.BillingDetails`, `PKContact`, `PKPayment`, `PKPayment.stp_isSimulated`, `PKPayment.stp_testTransactionIdentifier`, `CGRect`, `CGRect.convertFromNormalizedCenterCropSquare`.