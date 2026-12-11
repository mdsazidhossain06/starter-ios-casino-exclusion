# Casino Self-Exclusion Identity Check on iOS Swift

> Confirm the identity of a guest against the self-exclusion register.

**Engine:** On-device engine (framework)  
**Deployment:** Offline on device  
**Language:** Swift  
**SDK repo:** [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS)

## How it works

```
Camera  ->  App (Swift)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Run it

1. Open the folder in Xcode 15 or newer.
2. Add `facerecognitionsdk.framework` as Embed & Sign.
3. Set your license key in `Verifier.swift`.
4. Run on a physical iPhone.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## Files

- `App/CheckView.swift`
- `App/FaceVerifier.swift`
- `App/Info.plist`

## About the use case

Venues must keep excluded people out. Use the match only for the entry decision and delete the probe image straight away.

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
