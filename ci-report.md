# 构建报告

- 状态: failure
- commit: b5b0453e3115c5b1e0bbb1c1ca4d7057446f8dd3

# CI 环境

- runner: macOS 27.0.1
- 时间: Sat Dec 26 08:17:06 UTC 2026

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
  Downloaded block-padding v0.3.3
  Downloaded inout v0.1.4
  Downloaded futures-executor v0.3.34
  Downloaded futures-io v0.3.34
  Downloaded slab v0.4.12
  Downloaded futures-util v0.3.34
  Downloaded signature v2.2.0
  Downloaded sha1 v0.10.7
  Downloaded nskeyedarchiver_converter v0.1.3
  Downloaded powerfmt v0.2.0
  Downloaded time-core v0.1.9
  Downloaded tokio-macros v2.7.2
  Downloaded const-oid v0.9.6
  Downloaded uuid v1.27.0
  Downloaded universal-hash v0.5.1
  Downloaded ed25519 v2.2.3
  Downloaded zlib-rs v0.6.8
  Downloaded futures-core v0.3.34
  Downloaded futures v0.3.34
  Downloaded getrandom v0.3.4
  Downloaded jktcp v0.1.7
  Downloaded plist-macro v0.1.6
  Downloaded chacha20 v0.10.2
  Downloaded num-iter v0.1.46
  Downloaded rand_core v0.10.1
  Downloaded getrandom v0.4.3
  Downloaded version_check v0.9.5
  Downloaded generic-array v0.14.7
  Downloaded cfg-if v1.0.5
  Downloaded getrandom v0.2.17
  Downloaded digest v0.10.7
  Downloaded serde_core v1.0.229
  Downloaded futures-task v0.3.34
  Downloaded rand_core v0.9.5
  Downloaded rustc_version v0.4.1
  Downloaded block-buffer v0.10.4
  Downloaded md-5 v0.10.6
  Downloaded crypto-common v0.1.7
  Downloaded subtle v2.6.1
  Downloaded aws-lc-sys v0.45.0
```
## 编译日志尾部
```
SwiftDriver\ Compilation\ Requirements DiveVoice normal arm64 com.apple.xcode.tools.swift.compiler (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/MobileDive.xcodeproj
    builtin-Swift-Compilation-Requirements -- /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/swiftc -parse-as-library -module-name DiveVoice -O -whole-module-optimization @/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.SwiftFileList -DSWIFT_PACKAGE -DSWIFT_MODULE_RESOURCE_BUNDLE_UNAVAILABLE -Xcc -fmodule-map-file\=/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/SourcePackages/checkouts/FluidAudio/Sources/MachTaskSelfWrapper/include/module.modulemap -Xcc -fmodule-map-file\=/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/SourcePackages/checkouts/FluidAudio/Sources/FastClusterWrapper/include/module.modulemap -DXcode -plugin-path /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/host/plugins/testing -enable-experimental-feature DebugDescriptionMacro -sdk /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -target arm64-apple-ios27.0 -g -module-cache-path /Users/runner/Library/Developer/Xcode/DerivedData/ModuleCache.noindex -Xfrontend -serialize-debugging-options -swift-version 5 -I /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos -Isystem /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr/lib -F /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/PackageFrameworks -F /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos -F /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/Frameworks -F /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk/Developer/Library/Frameworks -c -num-threads 3 -Xcc -ivfsstatcache -Xcc /Users/runner/Library/Developer/Xcode/DerivedData/SDKStatCaches.noindex/iphoneos27.3-24C60-231598324c024a76c0e30bab8fa0da1a.sdkstatcache -output-file-map /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice-OutputFileMap.json -save-temps -no-color-diagnostics -explicit-module-build -module-cache-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/SwiftExplicitPrecompiledModules -clang-scanner-module-cache-path /Users/runner/Library/Developer/Xcode/DerivedData/ModuleCache.noindex -sdk-module-cache-path /Users/runner/Library/Developer/Xcode/DerivedData/SDKExplicitPrecompiledModules -emit-dependencies -emit-module -emit-module-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftmodule -serialize-diagnostics -dependency-scan-serialize-diagnostics-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice-dependency-scan.dia -validate-clang-modules-once -clang-build-session-file /Users/runner/Library/Developer/Xcode/DerivedData/ModuleCache.noindex/Session.modulevalidation -Xcc -fmodules-prune-interval\=86400 -Xcc -fmodules-prune-after\=345600 -package-name voice -emit-const-values -const-gather-protocols-list /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice_const_extract_protocols.json -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/SourcePackages/checkouts/FluidAudio/Sources/MachTaskSelfWrapper/include -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/SourcePackages/checkouts/FluidAudio/Sources/FastClusterWrapper/include -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/include -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/DerivedSources-normal/arm64 -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/DerivedSources/arm64 -Xcc -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/DerivedSources -Xcc -DSWIFT_PACKAGE -emit-objc-header -emit-objc-header-path /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice-Swift.h -working-directory /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/MobileDive.xcodeproj -no-emit-module-separately-wmo

SwiftMergeGeneratedHeaders /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/GeneratedModuleMaps-iphoneos/DiveVoice-Swift.h /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice-Swift.h (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/Voice
    builtin-swiftHeaderTool -arch arm64 /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice-Swift.h -o /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/GeneratedModuleMaps-iphoneos/DiveVoice-Swift.h

Copy /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.swiftdoc /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftdoc (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/Voice
    builtin-copy -exclude .DS_Store -exclude CVS -exclude .svn -exclude .git -exclude .hg -strip-unsigned-binaries -strip-deterministic -strip-tool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/strip -resolve-src-symlinks -rename /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftdoc /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.swiftdoc

Copy /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.swiftmodule /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftmodule (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/Voice
    builtin-copy -exclude .DS_Store -exclude CVS -exclude .svn -exclude .git -exclude .hg -strip-unsigned-binaries -strip-deterministic -strip-tool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/strip -resolve-src-symlinks -rename /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftmodule /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.swiftmodule

Copy /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.abi.json /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.abi.json (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/Voice
    builtin-copy -exclude .DS_Store -exclude CVS -exclude .svn -exclude .git -exclude .hg -strip-unsigned-binaries -strip-deterministic -strip-tool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/strip -resolve-src-symlinks -rename /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.abi.json /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/DiveVoice.swiftmodule/arm64-apple-ios.abi.json

Ld /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/UninstalledProducts/iphoneos/DiveVoice.o normal (in target 'DiveVoice' from project 'DiveVoice')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/Voice
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -Xlinker -reproducible -target arm64-apple-ios27.0 -r -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -Os -Xlinker -no_warn_duplicate_libraries -F/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/EagerLinkingTBDs/Release-iphoneos -F/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/PackageFrameworks -F/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos -iframework /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/Frameworks -iframework /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk/Developer/Library/Frameworks -filelist /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.LinkFileList -nostdlib -Xlinker -object_path_lto -Xlinker /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice_lto.o -Xlinker -dependency_info -Xlinker /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice_dependency_info.dat -fobjc-link-runtime -L/Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/iphoneos -L/usr/lib/swift -Xlinker -add_ast_path -Xlinker /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/DiveVoice.build/Release-iphoneos/DiveVoice-t.build/Objects-normal/arm64/DiveVoice.swiftmodule -o /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/UninstalledProducts/iphoneos/DiveVoice.o

MkDir /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_output/thinned (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /bin/mkdir -p /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_output/thinned

MkDir /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_output/unthinned (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /bin/mkdir -p /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_output/unthinned

GenerateAssetSymbols /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/Assets.xcassets (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/usr/bin/actool /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/Assets.xcassets --compile /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/InstallationBuildProductsLocation/Applications/MobileDive.app --output-format human-readable-text --notices --warnings --export-dependency-info /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_dependencies --output-partial-info-plist /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/assetcatalog_generated_info.plist --app-icon AppIcon --compress-pngs --enable-on-demand-resources YES --development-region en --target-device iphone --minimum-deployment-target 27.0 --platform iphoneos --bundle-identifier io.github.pallavag.skydive.live --generate-swift-asset-symbol-extensions NO --generate-swift-asset-symbols /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/DerivedSources/GeneratedAssetSymbols.swift --generate-objc-asset-symbols /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/DerivedSources/GeneratedAssetSymbols.h --generate-asset-symbol-index /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/DerivedSources/GeneratedAssetSymbols-Index.plist

CompileMetalFile /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/VoiceGlowShaders.metal (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/metal -c -target air64-apple-ios27.0 -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/include -F/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -fmetal-math-mode\=fast -fmetal-math-fp32-functions\=fast -serialize-diagnostics /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.dia -o /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.air -MMD -MT dependencies -MF /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.dat /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/VoiceGlowShaders.metal
/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.dia:1:1: warning: Could not read serialized diagnostics file: Error Domain=NSCocoaErrorDomain Code=260 "The file “VoiceGlowShaders.dia” couldn’t be opened because there is no such file." UserInfo={NSFilePath=/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.dia, NSURL=file:///Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/VoiceGlowShaders.dia, NSUnderlyingError=0x773b3017a0 {Error Domain=NSPOSIXErrorDomain Code=2 "No such file or directory"}} (in target 'MobileDive' from project 'MobileDive')
error: error: cannot execute tool 'metal' due to missing Metal Toolchain; use: xcodebuild -downloadComponent MetalToolchain

CompileMetalFile /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/Orb.metal (in target 'MobileDive' from project 'MobileDive')
    cd /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src
    /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/metal -c -target air64-apple-ios27.0 -I/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos/include -F/Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/BuildProductsPath/Release-iphoneos -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -fmetal-math-mode\=fast -fmetal-math-fp32-functions\=fast -serialize-diagnostics /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/Orb.dia -o /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/Orb.air -MMD -MT dependencies -MF /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/MobileDive.build/Release-iphoneos/MobileDive.build/Metal/Orb.dat /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/Orb.metal

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/ExplicitPrecompiledModules

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/SDKExplicitPrecompiledModules

PruneExplicitPrecompiledModules /Users/runner/Library/Developer/Xcode/DerivedData/MobileDive-eqhvsvmeqorjnngkyjivvwbdauqw/Build/Intermediates.noindex/ArchiveIntermediates/MobileDive/IntermediateBuildFilesPath/SwiftExplicitPrecompiledModules

note: Run script build phase 'Leave out an unused GPL word list from FluidAudio' will be run during every build because the option to run the script phase "Based on dependency analysis" is unchecked. (in target 'MobileDive' from project 'MobileDive')
** ARCHIVE FAILED **


The following build commands failed:
	CompileMetalFile /Users/runner/work/mobile-dive/mobile-dive/build/TestFlight/src/App/VoiceGlowShaders.metal (in target 'MobileDive' from project 'MobileDive')
	Archiving project MobileDive with scheme MobileDive
(2 failures)
```
## 产物
```
未生成
```
