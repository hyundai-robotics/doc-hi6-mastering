<h2 id="mastering-v1-controller-setup">2.3 제어기 설정</h2>

마스터링 플러그인을 설치한 뒤 TP의 응용 파라미터 메뉴에서 실행합니다.

#### 2.3.1 마스터링 플러그인 설치 <span id="mastering-v1-plugin-install"></span>

제어기 모델에 맞는 앱 인스톨러 설명서([Hi6](https://hrbook-hrc.web.app/#/view/doc-hrc-installer/ko/README?cont_model=Hi6) / [Hi7](https://hrbook-hrc.web.app/#/view/doc-hrc-installer/ko/README?cont_model=Hi7))를 참조하십시오. 아래는 Hi6 기준입니다.

**설치 USB 준비**

1. `hrc_installer.zip`을 USB 최상위 경로에 압축 해제합니다.
2. `mastering` 폴더를 USB의 `hi6/apps/Install_Apps/`에 복사합니다. `hrc_installer.cfg`와 같은 위치에 둡니다.
3. `hrc_installer.cfg`에 `rcopy $(AppDir)/mastering $(RemoteAppsDir)`를 추가합니다.

**TP에서 설치**

1. USB를 TP에 연결합니다.
2. `홈` > `서비스` > `10: 앱(App)`으로 들어가 `위치`에서 `USB`를 선택합니다.
3. `Install_Apps`를 선택하고 `F4: 가동`을 누른 뒤, 인스톨러 화면에서 `START`를 누릅니다.
4. 설치 로그에서 `PASS`와 `NG=0`을 확인한 뒤 `Exit`로 종료하고 제어기를 재부팅합니다.

설치 후 화면 설정은 사용 중인 버전의 절을 참조하십시오: [3.1 마스터링 기능 설정(V1)](../../v1/settings.md?cont_model=${cont_model}#mastering-v1-plugin-settings) / [4.1 마스터링 기능 설정(V2)](../../v2/02_about_kit/3-com_initialization/README.md?cont_model=${cont_model}#mastering-v2-plugin-settings).
