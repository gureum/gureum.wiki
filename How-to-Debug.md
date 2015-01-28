디버그 모드
=======
* Xcode에서 `Product ▸ Build` 메뉴를 사용한다.
* 터미널에서 `-configuration Debug` 옵션을 사용한다.

    $ xcodebuild clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO -workspace Gureum.xcworkspace -scheme OSX -configuration Debug

`install_debug.sh`에서도 동일한 옵션을 사용한다.

Crashlytics
========
[Crashlytics](https://try.crashlytics.com/)는 충돌(Crash) 정보를 얻는 유용한 서비스이지만, 빌드 중에 방해가 되면 코드에서 잠깐 제거해 놓을 수도 있다.
