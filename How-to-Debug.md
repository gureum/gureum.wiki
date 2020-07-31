# 디버그 모드

* Xcode에서 `Product ▸ Build` 메뉴를 사용합니다.
* 터미널에서 `-configuration Debug` 옵션을 사용합니다. `install_debug.sh`에서도 동일한 옵션을 사용합니다.

  ``` console
  $ xcodebuild clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO -workspace Gureum.xcworkspace -scheme OSX -configuration Debug
  ```

# Crashlytics