# Third-party libraries embedded in KustomerChat.xcframework

Regenerate from `KustomerChat.xcodeproj` → **Package Dependencies** / workspace `Package.resolved` for **KustomerChat-linked** products only (not Quick/Nimble test packages).

| Library | Version (SPM pin) | Notes |
|---------|-------------------|-------|
| JWTDecode | 4.0.0 | |
| Nantes | 0.1.2 | |
| NotificationView | 0.2.5 | |
| PubNub Swift | 10.2.0 | BlueCryptor, BlueECC, BlueRSA, LoggerAPI, and other PubNub transitives |
| Reachability.swift | 5.2.4 | |
| SwiftyJSON | 5.0.2 | |

Consumer CocoaPods/SPM manifests must **not** re-declare these libraries; they ship inside the xcframework.