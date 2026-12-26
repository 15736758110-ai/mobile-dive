# 构建报告

- 状态: success
- commit: 8b6e413bc1b909895de5307a5f4aabb8e89f99e3

# CI 环境

- runner: macOS 27.0.1
- 时间: Sat Dec 26 11:07:17 UTC 2026

## 已安装 Xcode
```
/Applications/Xcode_27.0.0.app
/Applications/Xcode_27.0.app
/Applications/Xcode_27.1.0.app
/Applications/Xcode_27.1.app
/Applications/Xcode_27.2.0.app
/Applications/Xcode_27.2.app
/Applications/Xcode_27.3_Release_Candidate.app
/Applications/Xcode_27.3.0.app
/Applications/Xcode_27.3.app
/Applications/Xcode_27.app
/Applications/Xcode.app
```
## 默认 xcodebuild
```
Xcode 27.1
Build version 27A9275
```
## 默认 iOS SDK
```
27.1
```

## prepare 日志尾部
```
  Downloaded rand_chacha v0.3.1
  Downloaded signature v2.2.0
  Downloaded sha1 v0.10.7
  Downloaded siphasher v1.0.4
  Downloaded pkg-config v0.3.34
  Downloaded find-msvc-tools v0.1.14
  Downloaded shlex v2.0.1
  Downloaded untrusted v0.9.0
  Downloaded zeroize_derive v1.5.0
  Downloaded nskeyedarchiver_converter v0.1.3
  Downloaded ns-keyed-archive v0.1.5
  Downloaded equivalent v1.0.2
  Downloaded time-core v0.1.9
  Downloaded cpufeatures v0.2.17
  Downloaded socket2 v0.6.5
  Downloaded proc-macro2 v1.0.107
  Downloaded block-buffer v0.10.4
  Downloaded typenum v1.20.1
  Downloaded plist-macro v0.1.6
  Downloaded itoa v1.0.18
  Downloaded web-time v1.1.0
  Downloaded webpki-roots v1.0.12
  Downloaded quote v1.0.47
  Downloaded unicode-ident v1.0.26
  Downloaded rand_core v0.10.1
  Downloaded getrandom v0.4.3
  Downloaded const-oid v0.9.6
  Downloaded version_check v0.9.5
  Downloaded cfg-if v1.0.5
  Downloaded rand_core v0.6.4
  Downloaded crypto-common v0.1.7
  Downloaded subtle v2.6.1
  Downloaded digest v0.10.7
  Downloaded serde_core v1.0.229
  Downloaded uuid v1.27.0
  Downloaded jobserver v0.1.35
  Downloaded tokio-macros v2.7.2
  Downloaded getrandom v0.2.17
  Downloaded md-5 v0.10.6
  Downloaded aws-lc-sys v0.45.0
```
## 编译日志尾部
```

ExtractAppIntentsMetadata (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/appintentsmetadataprocessor --toolchain-dir /var/run/com.apple.security.cryptexd/mnt/com.apple.MobileAsset.MetalToolchain-v27.3.47.0.0I9lOs/Metal.xctoolchain --module-name MobileDive --sdk-root /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk --xcode-version 27C47 --platform-family iOS --deployment-target 27.0 --bundle-identifier io.github.pallavag.skydive.live --output /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app --target-triple arm64-apple-ios27.0 --binary-file /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/MobileDive --dependency-file /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Objects-normal/arm64/MobileDive_dependency_info.dat --stringsdata-file /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Objects-normal/arm64/ExtractedAppShortcutsMetadata.stringsdata --source-file-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Objects-normal/arm64/MobileDive.SwiftFileList --metadata-file-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/MobileDive.DependencyMetadataFileList --static-metadata-file-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/MobileDive.DependencyStaticMetadataFileList --swift-const-vals-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Objects-normal/arm64/MobileDive.SwiftConstValuesFileList --compile-time-extraction --deployment-aware-processing --no-app-shortcuts-localization
2026-12-26 11:16:58.328 appintentsmetadataprocessor[21580:68869] Starting App Intents metadata extraction
2026-12-26 11:16:58.514 appintentsmetadataprocessor[21580:68869] Writing Metadata.appintents
2026-12-26 11:16:58.514 appintentsmetadataprocessor[21580:68869] Metadata root: /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Metadata.appintents

CopySwiftLibs /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    builtin-swiftStdLibTool --copy --verbose --scan-executable /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/MobileDive --scan-folder /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Frameworks --scan-folder /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/PlugIns --scan-folder /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/SystemExtensions --scan-folder /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Extensions --scan-folder /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk/System/Library/Frameworks/SystemConfiguration.framework --scan-folder /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk/System/Library/Frameworks/Security.framework --scan-folder /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk/System/Library/Frameworks/NetworkExtension.framework --platform iphoneos --toolchain /var/run/com.apple.security.cryptexd/mnt/com.apple.MobileAsset.MetalToolchain-v27.3.47.0.0I9lOs/Metal.xctoolchain --toolchain /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain --destination /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Frameworks --unsigned-destination /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/SwiftSupport --strip-bitcode --strip-bitcode-tool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/bitcode_strip --emit-dependency-info /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/SwiftStdLibToolInputDependencies.dep --filter-for-swift-os
Ignoring --strip-bitcode because --sign was not passed

AppIntentsSSUTraining (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/appintentsnltrainingprocessor --infoplist-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Info.plist --temp-dir-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/ssu --bundle-id io.github.pallavag.skydive.live --product-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app --extracted-metadata-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Metadata.appintents --deployment-postprocessing --metadata-file-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/MobileDive.DependencyMetadataFileList --source-file /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Info.plist --archive-ssu-assets
2026-12-26 11:16:58.578 appintentsnltrainingprocessor[21581:68874] Parsing options for appintentsnltrainingprocessor
2026-12-26 11:16:58.580 appintentsnltrainingprocessor[21581:68874] Starting AppIntents SSU YAML Generation
2026-12-26 11:16:58.607 appintentsnltrainingprocessor[21581:68874] Training 'Start ${+applicationName}|Start a call with ${+applicationName}|Talk to ${+applicationName}' for en
2026-12-26 11:16:58.607 appintentsnltrainingprocessor[21581:68874] Training Negative Phrases '' for en
2026-12-26 11:16:58.607 appintentsnltrainingprocessor[21581:68874] Application name 'Mobile Dive' for en
2026-12-26 11:16:58.627 appintentsnltrainingprocessor[21581:68874] Generated AppIntents SSU YAML files in file:///Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/ssu/
Archiving all locales.
[------------------------------------------------------------] 0% archiving en[🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢] 100% archived en[🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢🁢] 100% archived 1 locales/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Metadata.appintents/nlu
/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/Metadata.appintents/nlu/2cff8a906dde10b1954bcc2f6f51db9a.version


Strip /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/MobileDive (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/strip -D /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app/MobileDive

SetOwnerAndGroup runner:staff /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /usr/sbin/chown -RH runner:staff /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app

SetMode u+w,go-w,a+rX /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /bin/chmod -RH u+w,go-w,a+rX /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app

RegisterExecutionPolicyException /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    builtin-RegisterExecutionPolicyException /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app

Validate /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    builtin-validationUtility /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app -shallow-bundle -infoplist-subpath Info.plist

Touch /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /usr/bin/touch -c /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/SDKExplicitPrecompiledModules

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/ExplicitPrecompiledModules

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/SwiftExplicitPrecompiledModules

note: Run script build phase 'Leave out an unused GPL word list from FluidAudio' will be run during every build because the option to run the script phase "Based on dependency analysis" is unchecked. (in target 'MobileDive' from project 'MobileDive')
** ARCHIVE SUCCEEDED **

```
## 产物
```
-rw-r--r--  1 runner  staff    12M Dec 26 11:17 MobileDive-unsigned.ipa
```
