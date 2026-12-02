# Contributing to GLOT Remote

GLOT Remote is an Apple-platform local-network remote-control project. This guide is intended to make proposed fixes reproducible and reviewable. The repository is publicly visible but currently has no open-source license. Public visibility is not a grant of redistribution or reuse rights; licensing needs to be resolved before external code contributions are solicited.

## Repository layout

Use the root `Package.swift`, `Sources/GLOTRemoteCore`, `Tests/GLOTRemoteCoreTests`, `Apps`, and `GLOTRemote.xcodeproj` when preparing changes. A nested `gmac/` tree also exists. Do not edit both trees or delete the nested copy without a maintainer decision about which copy is authoritative.

## Reproduce a problem

- Record the Git commit, macOS version, Xcode version, Swift version, and (for phone issues) iOS version.
- State whether the issue occurs in loopback tests, a simulator, or on an actual iPhone and Mac on the same network.
- Give minimal reproduction steps, expected behavior, and actual behavior.
- Remove clipboard contents, network addresses, device identifiers, pairing codes and key material from logs or screenshots.

For suspected security vulnerabilities, avoid posting exploit details or secrets in a public issue. Use GitHub's private vulnerability reporting feature if enabled, or contact the maintainer privately for a secure reporting channel.

## Local validation

Run from the repository root on a Mac with the appropriate Xcode toolchain. The Swift package declares Swift 6.0 and macOS 15 / iOS 18 minimum deployment targets; these are not a guarantee that every newer SDK behavior has been tested on every supported OS.

```sh
xcodebuild -version
swift --version
git rev-parse --short HEAD
swift test
xcodebuild -project GLOTRemote.xcodeproj -list
xcrun simctl list devices available
```

For app changes, build both shared schemes. Replace the simulator placeholder with an available iPhone simulator.

```sh
xcodebuild -project GLOTRemote.xcodeproj -scheme "GLOT Remote" \
  -destination 'platform=iOS Simulator,name=<available iPhone simulator>' \
  -configuration Debug build
xcodebuild -project GLOTRemote.xcodeproj -scheme "GLOT Remote Mac" \
  -destination 'platform=macOS' -configuration Debug build
```

Use the existing Swift Testing suites as regression coverage:

| Suite | Coverage |
| --- | --- |
| ProtocolTests | Frame parsing and limits, pairing and authentication, reconnects, clipboard policy, certificate/keychain behavior, loopback sessions |
| KeyboardTests | Text editing, modifier handling, authorization and approved apps |
| TrackpadTests | Tap, drag, scrolling, cancellation, movement coalescing and pointer authorization |

A passing local test run is not proof of real-device Bonjour discovery, network permission prompts, Accessibility permission behavior or Wi-Fi reconnection. For changes touching those areas, record results separately using the hardware checklist in the root README. Mark untested items explicitly.

## Change review

Prefer one focused change with a regression test and a clear explanation. Do not weaken transport authentication, pairing confirmation, revocation, message limits, local-network scope or user-controlled permissions to make a test pass. Review the threat model in SECURITY.md when touching transport, storage or input dispatch.

Include actual command results and the environments used in a pull request. Distinguish tests you ran from tests merely recommended. Do not claim hardware verification unless it took place.

## Licensing and release readiness

Before declaring the project open source, the maintainer should identify all copyright holders, audit third-party code and assets, resolve the duplicate source tree, choose an appropriate license, and add the necessary notices. A public repository without a license is not automatically open source. Once licensing is resolved, update this guide accordingly.

For releases, document supported OS versions, known limitations, installation/signing requirements, and any real-device validation gaps. Do not claim external adoption without evidence.
