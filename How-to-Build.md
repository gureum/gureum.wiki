준비물
=====
* [Xcode](https://developer.apple.com/kr/xcode/) — 현재 애플에서 컴파일러를 Xcode IDE와 함께 배포하므로 꼭 필요합니다. 다음 사이트에서 다운받을 수 있습니다.
    - [Apple Developer](https://developer.apple.com/kr/xcode/downloads/) — 회원가입 필요
    - [Mac App Store](https://itunes.apple.com/kr/app/xcode/id497799835?mt=12) — 회원가입 필요
* [CocoaPods](http://cocoapods.org/) — Xcode의 라이브러리를 관리해주는 프로그램으로, 널리 사용됩니다. 구름도 이 프로그램을 사용합니다. 터미널에서 다음 명령으로 설치합니다.

    $ sudo gem install cocoapods

* Git — ​구름은 Git의 서브모듈 기능을 이용하므로, 커맨드 라인에서 사용할 수 있는 Git이 설치되어 있어야 합니다. 일반적으로 맥의 `/usr/bin/` 폴더에 이미 설치되어 있습니다.

빌드 준비
=====
1. 터미널에서 Git으로 구름의 소스를 복사합니다. 굳이 Git을 사용하는 것은 서브모듈을 이용해 필요한 라이브러리를 다운받을 때 편리하기 때문입니다.

    $ git clone git://github.com/gureum/gureum.git

2. Git으로 서브모듈을 다운로드 받습니다.

    $ cd gureum<br />
    $ git submodule update --init --recursive

3. CocoaPods를 실행합니다.

    $ pod install

4. `Gureum.xcworkspace`을 Xcode로 엽니다. 다음과 같은 명령어로도 가능합니다.

    $ open Gureum.xcworkspace

코드 사이닝(Code Signing)
=====
애플에서 어플리케이션을 확인하는 기술로, 등록된 개발자의 암호화된 키가 필요합니다.(사용자들의 편의를 위해 매년 개발자 등록비를 납부하는 개발자님께 감사를…) 빌드할 때는 아래 방법으로 이 과정을 우회합니다.

1. Xcode IDE에서 Project의 속성 중 `General-Identify-Signing`을 `None`으로 설정합니다.
2. 커맨드 라인에서 다음 옵션으로 실행합니다.

    $ xcodebuild clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO -workspace Gureum.xcworkspace -scheme OSX

이렇게 코드 사이닝을 우회해서 빌드한 어플리케이션은 오른쪽 클릭을 눌러 컨텍스트 메뉴에서 `열기` 명령으로 실행해야 합니다.

Crashlytics
========
[Crashlytics](https://try.crashlytics.com/)는 충돌(Crash) 정보를 수집하는 유용한 서비스입니다. 그러나 빌드할 때 Crashlytics가 필요하지 않거나 오류를 낼 수도 있습니다.

디버깅
=====