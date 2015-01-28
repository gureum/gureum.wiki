준비물
=====
* [Xcode](https://developer.apple.com/kr/xcode/) — 현재 애플에서 컴파일러를 Xcode IDE와 함께 배포하므로 꼭 필요합니다. 애플 개발자 사이트인 [Apple Developer](https://developer.apple.com/)나 Mac App Store 계정이 있어야 다운받을 수 있습니다.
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
