
[__SOURCE](0-about-this-manual/README.md)
# 이 설명서에 대하여


[__SOURCE](0-about-this-manual/precautions.md)
# 사전 주의사항

{% include file="ko/precautions.md" %}

[__SOURCE](0-about-this-manual/safety-notice.md)
# 안전 주의 사항

{% include file="ko/safety-notice.md" %}

[__SOURCE](01_intro/README.md)
# 1. 개요

로봇 마스터링에 대한 간략한 설명을 합니다.  
마스터링의 여러 기법들 중 접촉식 센서 기반의 로봇 마스터링에 대해서 설명을 진행합니다.  

- [1.1 로봇 마스터링 기능이란?](1-about_mastering/README.md?cont_model=${cont_model}#mastering-v1-about)
- [1.2 접촉식 센서 기반 로봇 마스터링 기능](2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-contact)
    - [1.2.1 시스템 환경](2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-system-environment)
    - [1.2.2 동작 조건](2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-conditions)
    - [1.2.3 요약 과정](2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-summary)
[__SOURCE](01_intro/1-about_mastering/README.md)
<h2 id="mastering-v1-about">1.1 로봇 마스터링 기능이란?</h2>

- 마스터링이란 기구적 원점을 보정하여 로봇의 모션 정확도를 높이기 위해 사용되는 기능입니다.<br>
- 최초로 기구적 원점을 정의하는 경우 마스터링을 수행해야 합니다. <br>
- 이후 축 뒤틀림, 구동원 교체, 기구적 마모 등으로 인해 로봇의 기구적 원점이 변동될 수 있으며,<br>
  이러한 경우 마스터링을 다시 수행해야 합니다.
- 마스터링 vs 캘리브레이션
    - 마스터링은 앞서 설명한 바와 같이 좌표 계산의 기준이 되는 기구적 원점을 설정하는 작업입니다.
    - 캘리브레이션은 해당 기준을 유지한 상태에서 위치 오차를 보정하는 작업입니다.
    - 캘리브레이션은 반드시 마스터링 완료 후 수행해야 합니다.

<br>

- 해당 문서는 접촉식 센서를 기반으로 마스터링을 진행합니다. <br>
  센서가 시작점(= 시작위치 - 1.5도 )에서 +3도 방향과 그 역방향으로 움직이면서 V홈을 탐지합니다. <br>
  최종 V홈으로 탐지된 곳이 기계적 원점으로 보정됩니다.<div>
<img src="../../_assets/12_mastering_concept.PNG" style="max-width: 600px"><br>
Fig 1-1. 마스터링 시작 전 V홈 탐지전(좌측), 마스터링 진행 중 V홈 탐지(우측)
</div>

[__SOURCE](01_intro/2-about_contact_based_mastering/README.md)
<h2 id="mastering-v1-contact">1.2 접촉식 센서 기반 로봇 마스터링 기능</h2>

본 사용설명서는 `접촉식 센서 기반` 로봇 마스터링 기능에 대한 내용을 담고 있습니다.  
해당 마스터링 키트와 기능의 활용으로 보다 정밀한 보정이 가능합니다.

<br>

#### 1.2.1. 시스템 환경 <span id="mastering-v1-system-environment"></span>
- **로봇** <br>- 마스터링 블록 장착 모델
- **${cont_model}  로봇 제어기** <br>- app 설치
- **마스터링 키트** <br>- 컨트롤러 + 전원

<br>

#### 1.2.2. 동작 조건 <span id="mastering-v1-conditions"></span>
- 로봇의 동작 모드는 `수동 모드`로 설정해야 합니다.
- `모터 온` 상태에서 동작을 수행할 수 있습니다.

<br>

#### 1.2.3. 요약 과정 <span id="mastering-v1-summary"></span>
- 로봇의 각 축 별로 존재하는 V홈의 중점을 접촉식 센서로 찾은 후 해당 지점을 원점으로 보정하는 동작을 합니다.  

[__SOURCE](02_about_kit/README.md)
# 2. 마스터링 키트 구성 및 설정

<a id="mastering-kit-setup"></a>

접촉식 마스터링에 사용되는 키트에 대한 설명을 진행합니다.  
센서 초기화와 마스터링 플러그인 설치 과정에 대해 설명합니다.  

- [2.1 키트 구성](1-kit_description/README.md?cont_model=${cont_model}#mastering-v1-kit-components)
  - [2.1.1 접촉식 센서 구성품](1-kit_description/README.md?cont_model=${cont_model}#mastering-v1-kit-items)
  - [2.1.2 접촉식 센서 연결 및 사양](1-kit_description/README.md?cont_model=${cont_model}#mastering-v1-kit-specs)

<br>

- [2.2 센서 초기 설정 및 연결](2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-setup)
  - [2.2.1 접촉식 센서 초기화](2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-initialize)
  - [2.2.2 접촉식 센서 통신 설정](2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-network)

<br>

- [2.3 제어기 설정](3-com_initialization/README.md?cont_model=${cont_model}#mastering-v1-controller-setup)
  - [2.3.1 마스터링 플러그인 설치](3-com_initialization/README.md?cont_model=${cont_model}#mastering-v1-plugin-install)
[__SOURCE](02_about_kit/1-kit_description/README.md)
<h2 id="mastering-v1-kit-components">2.1 키트 구성</h2>

#### 2.1.1 접촉식 센서 구성품 <span id="mastering-v1-kit-items"></span>

- **센서 및 전원 어댑터** 

<div>
<img src="../../_assets/02_sensor.PNG" style="height: 170px; max-width: 300px">
<img src="../../_assets/03_communication_module.PNG" style="height: 170px; max-width: 300px">
</div>
<span id="mastering-v1-kit-module"></span>Fig 2.1-1. 마스터링 센서와 통신 모듈

- **케이블**   
<div>
<img src="../../_assets/04_power_adapter.PNG" style="height: 170px; max-width: 300px">
<img src="../../_assets/05_lan_cable.PNG" style="height: 170px; max-width: 300px">
</div>
Fig 2.1-2. 전원 어댑터와 이더넷 케이블

- **소프트웨어**
    본 패키지에는 마스터링 기능 APP 과 컨트롤러 설정 프로그램이 포함되어있습니다.

#### 2.1.2 접촉식 센서 연결 및 사양 <span id="mastering-v1-kit-specs"></span>
- 센서 연결을 Fig2.1-1 의 우측 사진과 같이 연결하면 됩니다.
- 마스터링 키트는 하기와 같은 인터페이스 사양을 가지고 있습니다.
    <div style="max-width: fit-content;">

    |속성|내용|
    |:----:|:----|
    |`센서 타입`| `접촉식` 센서 |
    |`통신 지원`| `Ethernet`(TCP/IP) |
    |`통신 주기`| `5 msec` |

    </div>

[__SOURCE](02_about_kit/2-kit_initialization/README.md)
<h2 id="mastering-v1-sensor-setup">2.2 센서 초기 설정 및 연결</h2>

#### 2.2.1 접촉식 센서 초기화 <span id="mastering-v1-sensor-initialize"></span>
- **초기화는 <u>체결 전 하나의 축에 대해서 한번만</u> 진행하면 됩니다.** 
- 주의 
    - 체결 후, 센서의 측정값이 Fig 2.2-1.a 처럼 `음수`가 나오면 마스터링 진행이 불가합니다.
    - 따라서, Fig 2.2-1.a 와 같이 `센서를 들고 있는 상태`에서 2.2-1.b 처럼 `프리셋 버튼`을 눌러 주시기 바랍니다.
    - 프리셋 이 후, 센서에 압력이 가해졌을 때 Fig 2.2-1.c 처럼 양수 값이 측정되는지 확인합니다.
    - **축을 바꿔 체결할 때마다, 측정 되는 수치가 양수인지 반드시 확인 해야합니다.**

<div style="width: 660px;">
  <table style="margin-left: 0; border: none; border-collapse: collapse; width: 660px; table-layout: fixed;">
    <tr>
      <td style="width: 210px; border: none; vertical-align: bottom; padding: 0 5px 0 0; text-align: center;">
        <img src="../../_assets/06_preset.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;">
        <div style="font-size: 0.8em; margin-top: 5px; color: #555;">a. 센서를 들었을 때의 음의 수치</div>
      </td>
      <td style="width: 210px; border: none; vertical-align: bottom; padding: 0 5px; text-align: center;">
        <img src="../../_assets/09_preset_pressed.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;">
        <div style="font-size: 0.8em; margin-top: 5px; color: #555;">b. preset 버튼을 누르는 장면</div>
      </td>
      <td style="width: 210px; border: none; vertical-align: bottom; padding: 0 0 0 5px; text-align: center;">
        <img src="../../_assets/07_pressed.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;">
        <div style="font-size: 0.8em; margin-top: 5px; color: #555;">c. 센서를 눌렀을 때 양의 수치</div>
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: none; padding-top: 4px; font-size: 0.95em; text-align: center;">
        Fig 2.2-1. 센서 조작 및 수치 변화 결과
      </td>
    </tr>
  </table>
</div>


#### 2.2.2 접촉식 센서 통신 설정 <span id="mastering-v1-sensor-network"></span>
- 마스터링 컨트롤러의 설정 프로그램은 소프트웨어 패키지에 포함되어 있습니다. 별도의 PC에 해당 프로그램을 설치합니다.
- **<u>보안 프로그램이 적용된 사내 노트북이나 데스크탑은 IP Search 가 되지 않습니다</u>**
- 별도의 PC와 마스터링 컨트롤러를 연결한 뒤 해당 프로그램을 통해 통신 IP주소와 포트 번호를 설정할 수 있습니다.
- 해당 프로그램은 회원가입 후 사용하실 수 있습니다.
- 통신 설정 후 [Fig 2.1-1의 통신 모듈](../1-kit_description/README.md?cont_model=${cont_model}#mastering-v1-kit-module)과 같이 마스터링 통신 모듈과 ${cont_model} 제어기를 이더넷 케이블로 연결합니다.

<img src="../../_assets/08_ip_configuration.PNG" style="height: 400px;">

Fig 2.2-2. 마스터링 컨트롤러 설정 프로그램 [DL-EN1 IP configurator](https://www.keyence.co.kr/download/download/confirmation/?dlAssetId=AS_135945&dlSeriesId=&dlModelId=&dlLangId=&dlLangType=en-GB)
- `Network Adaptor` : 연결 PC의 네트워크 어댑터 정보
- `IP Search Range` : IP 주소 검색 범위(기 설정 되어있는 IP 주소를 검색)
- `IP Address/Mac Address` : 기설정된 IP주소과 Mac주소
- `IP Setting/Reset` : IP 설정 버튼(수정) 및 초기화 버튼 (IP 설정을 바꿀 경우에만 실행)

[__SOURCE](02_about_kit/3-com_initialization/README.md)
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

[__SOURCE](v1/README.md)
<h1 id="mastering-v1">3. 마스터링 V1</h1>

종전 마스터링 플러그인 화면에 대한 설명입니다. 화면 구성과 조작 방법은 좌측 목차에서 확인할 수 있습니다.

[__SOURCE](v1/settings.md)
<h2 id="mastering-v1-plugin-settings">3.1 마스터링 기능 설정</h2>

- `설정 위치`  
    TP : `홈` > `시스템` > `4: 응용 파라미터` > `마스터링`

- `대기 화면` 
    
<img src="../_assets/10_mastering_app.PNG" style="height:300px">

Fig 3.1-1. 마스터링 App 화면

- 응용프로그램에서 마스터링 APP이 보이지 않을 시, TP 만 재부팅 하십시오.

<img src="../_assets/11_standbymode.PNG" style="height: 300px">

<span id="mastering-v1-standby-figure"></span>Fig 3.1-2. 마스터링 대기 화면


* `IP 주소` : 마스터링 키트의 IP 주소를 입력합니다.
* `포트 번호` : 마스터링 키트의 포트 번호를 입력합니다.
* `축 번호` : 마스터링을 수행할 대상 축을 설정합니다.
* `마스터링 진행 상태` : 마스터링 수행 시 상태를 표시합니다.
* `엔코더 오프셋(이전 / 이후)` : 마스터링 수행 전 후의 현재 축의 엔코더 오프셋 값(`bit`)을 보여줍니다.


- 마스터링 IP 및 포트 번호 설정 저장 방법
    1) [Fig 3.1-2](settings.md?cont_model=${cont_model}#mastering-v1-standby-figure)처럼 마스터링 키트의 ip, port, 축 번호를 입력합니다.  
    ([2.2 센서 초기 설정 및 연결](../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-setup)에서 설정한 ip 및 port 를 입력합니다.)

    2) `shift` + `확인` 클릭을 통해 설정 값을 제어기에 저장 및 업데이트 합니다.

[__SOURCE](v1/workflow.md)
<h2 id="mastering-v1-flow">3.2 마스터링 전체 과정</h2>

1. `엔지니어 모드(R버튼 + 314)` 진입
2. 엔코더 옵셋 보정 - 육안 상  
3. 엔코더 옵셋 보정 - 플러그인 기반  
    (1) `마스터링 플러그인` 진입  
    (2) [대기 화면](settings.md?cont_model=${cont_model}#mastering-v1-plugin-settings)에서 `마스터링 대상 축 번호` 입력 > `확인`  
    (3) `마스터링 플러그인` 재진입  
    (4) 모터 온 > `1.엔코더 오프셋 이동` 버튼 클릭  
    (5) 센서 장착  
    (6) V홈 근처에 센서 팁이 위치했는지 확인  
    (7) `2.마스터링 시작` 버튼 클릭  
    (8) 완료 시 `확인` 클릭  
    (9) 센서 탈착  
    (10) 추가로 마스터링 해야하는 축이 있을 시 후 (1) 부터 재진행  
4. 전 축 마스터링 완료 후 갱신된 `보정된 엔코더 원점`으로 이동
    - `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > `로봇 이동`  
    - `shift + 확인` > `확인`  
5. 마스터링 후 보정된 엔코더 옵셋 보정 여부 확인  
    - `보정된 엔코더` 값이 `엔코더 오프셋(이후)` 값과 동일한지 확인  
    - `현재 엔코더` 값이 `0x400000` 인지 확인  

[__SOURCE](03_operation/README.md)
<h2 id="mastering-v1-operations">3.3 마스터링 수행</h2>

접촉식 센서 기반 마스터링을 수행하는 과정을 설명합니다.  
동작 과정에서 발생하는 에러코드와 필요조치 또한 확인하실 수 있습니다.  

  - [3.3.1 시험 환경 및 과정](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-operation)
    - [3.3.1.1 시험 환경](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-environment)
    - [3.3.1.2 시험 과정 - 요약](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-procedure-summary)
    - [3.3.1.3 시험 과정 - 상세](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-procedure-details)
    - [3.3.1.4 시험 과정 - 상태 표시 줄 로그](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-status-log)
    - [3.3.1.5 시험 결과 - 이미지](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-results)
    - [3.3.1.6 참고](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v1-notes)

<br>

  - [3.3.2 동작 에러 코드](2-error/README.md?cont_model=${cont_model}#mastering-v1-errors)
    - [3.3.2.1 에러 화면 예시](2-error/README.md?cont_model=${cont_model}#mastering-v1-error-example)
    - [3.3.2.2 에러 관련](2-error/README.md?cont_model=${cont_model}#mastering-v1-error-details)



[__SOURCE](03_operation/1-mastering_step/README.md)
### 3.3.1 시험 환경 및 과정 <span id="mastering-v1-operation"></span>  

#### 3.3.1.1 시험 환경 <span id="mastering-v1-environment"></span>

{% hint style="warning" %}
**마스터링 수행 전, `대상 축에 대해` 육안 상으로 `V홈`을 맞추고 `엔코더 오프셋 초기화`를 진행합니다.  
이를 어길 시 `센서 팁 손상`을 초래하거나 `ERROR_VAL_THRESHOLD` 에러 반환을 하게 됩니다.**
{% endhint %}
- 수동 모드, 모터 온 상태에서 동작합니다.
- 동작이 종료될 때까지 반드시 `이네이블 스위치`를 잡아 주어야합니다.
- 엔코더 오프셋 수치를 확인하거나 보정하는 경우 `엔지니어 모드(R: 314)`가 필요합니다. 


#### 3.3.1.2 시험 과정 - 요약 <span id="mastering-v1-procedure-summary"></span>
1. `엔지니어 모드(R버튼 + 314)` 진입
2. 엔코더 옵셋 보정 - 육안 상  
3. 엔코더 옵셋 보정 - 플러그인 기반  
    (1) `마스터링 플러그인` 진입  
    (2) [대기 화면](../../v1/settings.md?cont_model=${cont_model}#mastering-v1-plugin-settings)에서 `마스터링 대상 축 번호` 입력 > `확인`  
    (3) `마스터링 플러그인` 재진입  
    (4) 모터 온 > `1.엔코더 오프셋 이동` 버튼 클릭  
    (5) 센서 장착    
    (6) V홈 근처에 센서 팁이 위치했는지 확인  
    (7) `2.마스터링 시작` 버튼 클릭  
    (8) 완료 시 `확인` 클릭  
    (9) 센서 탈착  
    (10) 추가로 마스터링 해야하는 축이 있을 시 후 (1) 부터 재진행  
4. 전 축 마스터링 완료 후 갱신된 `보정된 엔코더 원점`으로 이동
    - `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > `로봇 이동`  
    - `shift + 확인` > `확인`  
5. 마스터링 후 보정된 엔코더 옵셋 보정 여부 확인  
    - `보정된 엔코더` 값이 `엔코더 오프셋(이후)` 값과 동일한지 확인  
    - `현재 엔코더` 값이 `0x400000` 인지 확인  

#### 3.3.1.3 시험 과정 - 상세 <span id="mastering-v1-procedure-details"></span>  
1. `엔지니어 모드(R버튼 + 314)` 진입  


2. `육안` 상 엔코더 오프셋 보정  
    - `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > `로봇 이동`  
    - 전 축 스케일 바의 틀어짐을 정도를 확인합니다.  
    - 스케일 바가 많이 뒤틀어진 경우, 직접 조그를 하여 스케일 바를 맞춘 상태에서 엔코더 옵셋 초기화를 진행합니다.  
        - case1) 축 별 엔코더 오프셋 보정 시  
            1) 해당 축을 조그하여 스케일 바를 일치 시킵니다.  
            2) `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > 현재 축의 `보정된 엔코더 값` 클릭 > `단일 초기화` 클릭 > `shift + 확인` > `확인`  
        - case2) 전 축 동시에 엔코더 오프셋 보정 시  
            1) 전 축을 조그하여 스케일 바를 육안으로 일치 시킵니다.  
            2) `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > `전체 초기화` 클릭 > `shift + 확인` > `확인`  


3. `마스터링 기반` 엔코더 오프셋 보정  
    (1) `시스템` > `4: 응용 파라미터` > `마스터링` 진입  
    (2) 마스터링 대상 축 번호를 `축 번호`에 입력한 다음 `확인` 버튼을 누릅니다.  
    (3) 마스터링 플러그인 재진입 후, 축 번호가 올바르게 설정됐는지 확인합니다.  
    (4) 이상이 없으면 `모터 온`을 하고 `1.엔코더 오프셋 이동` 버튼을 클릭합니다.  
        &rightarrow; 기존 설정된 보정된 엔코더의 원점 위치로 이동합니다.   
    (5) (2)에서 입력한 축에 `센서를 장착`합니다.  
    (6) 센서 팁이 V홈 근처에 위치했는지 확인합니다.    
        &rightarrow; V홈에 위치하지 않는 경우, 센서 탈착 후 상기 2. 과정 재진행합니다.  
        <div>
        <img src="../../_assets/00_mastering_Vdent_render.png" style="height: 200px; ">
        <img src="../../_assets/01_mastering_real_picture.png" style="height: 200px; ">
        <br>Fig 3.3.1-1. 마스터링 키트 장착 예시 (좌측: 렌더 이미지, 우측: 실제 체결 이미지)</br>
        </div>

    (7) `2. 마스터링 시작` 버튼을 클릭합니다.  
    (8) 마스터링 완료 시 `확인` 클릭합니다.    
    (9) `센서를 탈착`합니다.  
    (10) 추가로 마스터링 해야하는 축이 있을 시 후 (1)부터 재진행합니다.  


4. 전 축 마스터링 완료 후 갱신된 `보정된 엔코더 원점`으로 이동
    - `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` > `로봇이동` > `shift + 확인` > `확인`  
    - 마스터링을 통해 V홈 중앙을 기준으로 엔코더 옵셋이 새롭게 설정되어 `보정된 엔코더`값이 갱신된 상태입니다.  
    - 이에 따라 엔코더 옵셋 설정 화면에서 `로봇이동`을 하게되면 새로 갱신된 `보정된 엔코더`의 원점으로 이동하게됩니다.    
    

5. 마스터링 후 엔코더 오프셋 보정 여부 확인  
    - `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋` 
    - 축 별 `보정된 엔코더`의 값이 `마스터링 된 후의 엔코더 오프셋` 값인지 확인.  
    - 축 별 현재 엔코더 값이 `0x400000` 값인지 확인.  


#### 3.3.1.4 시험 과정 - 상태 표시 줄 로그 <span id="mastering-v1-status-log"></span>
  
<div style="width:fit-content;">

|순서|진행 상태 표시|내용|
|:---:|:---|:---|
|(1)|대기중|처음 app을 실행시켰을 때의 화면|
|(2)|오프셋 포즈로 움직입니다...| `1.엔코더 오프셋 이동` 버튼 클릭 시 로봇이 움직이는 상태 |
|(3)|오프셋 포즈에 도달하였습니다.|`1.엔코더 오프셋 이동` 정상 수행 완료 상태|
|(4)|마스터링을 시작합니다.|`2.마스터링 시작` 버튼 클릭 시 로봇이 움직이기 시작하는 상태|
|(5)|p1로 가는 중입니다.|`2.마스터링 시작` 버튼 클릭 후 로봇이 p1 방향(시작점에서 +3도)으로 움직이는 상태|
|(6)|p2로 가는 중입니다.|`2.마스터링 시작` 버튼 클릭 후 로봇이 p2 방향(도착점에서 -3도)으로 움직이는 상태|
|(7)|수정된 엔코더 오프셋을 적용합니다.|마스터링 완료 후 수정된 원점으로 움직이는 상태|
|(8)|마스터링이 종료되었습니다.|보정된 엔코더 오프셋이 보정되고 마스터링이 종료된 상태|

</div>


#### 3.3.1.5 시험 결과 - 이미지 <span id="mastering-v1-results"></span>

<div style="width: 700px; margin: 0; text-align: left;">
  <div style="margin-bottom: 40px;">
    <img src="../../_assets/13_standby_kor.png" style="width: 500px; height: auto; display: block; margin: 0;" alt="Standby Screen">
    <div style="margin-top: 10px; font-size: 0.9em; line-height: 1.4;">
      <strong>Fig 3.3.1-2. a.</strong> 대기 화면
    </div>
  </div>

  <div style="margin-bottom: 20px;">
    <img src="../../_assets/14_mastering_end_kor.PNG" style="width: 500px; height: auto; display: block; margin: 0;" alt="Mastering End Screen">
    <div style="margin-top: 10px; font-size: 0.9em; line-height: 1.4;">
      <strong>Fig 3.3.1-2. b.</strong> 마스터링 종료 화면
    </div>
  </div>
</div>


`엔코더 오프셋(이전/이후)`에는 엔코더 오프셋 값(`bit`)이 표기됩니다.  
- `왼쪽` 칸 : `마스터링 이전`의 엔코더 오프셋 수치(보정된 엔코더 값)  
- `오른쪽` 칸 : `마스터링 이후`의 엔코더 오프셋 수치(보정된 엔코더 값)  


#### 3.3.1.6 참고 <span id="mastering-v1-notes"></span>
- 마스터링 결과값을 각도가 아닌 엔코더(bit) 단위로 표시하는 이유
  - 미세 변화 식별: 각도 단위는 0.01° 이하의 미세한 변화를 표시하지 못합니다.
  - 정밀도 확보: 마스터링은 -1.5° ~ +1.5° 사이의 초정밀 구간에서 수행되므로, 이를 정확히 표현하기 위해 더 세밀한 bit 단위를 사용합니다.

[__SOURCE](03_operation/2-error/README.md)
### 3.3.2 동작 에러 코드 <span id="mastering-v1-errors"></span>

#### 3.3.2.1 에러 화면 예시 <span id="mastering-v1-error-example"></span>
- 마스터링 수행 도중 에러 발생 시, `마스터링 진행 상태`에서 에러코드가 출력됩니다.
- ex) `ERROR_TCP_CONNECT`에러, `ERROR_MOTOR_ON_CHK`에러
    <div style="width: 700px; margin: 0; text-align: left;">
      <div style="margin-bottom: 30px;">
        <img src="../../_assets/15_err_motor_on_kor.PNG" style="width: 450px; height: auto; display: block; margin: 0;" alt="Motor ON Error">
        <div style="margin-top: 8px; font-size: 0.9em; line-height: 1.4;">
          <strong>Fig 3-2. a.</strong> Motor ON 에러 상태
        </div>
      </div>
      <div style="margin-bottom: 10px;">
        <img src="../../_assets/16_err_tcp_connect_kor.PNG" style="width: 450px; height: auto; display: block; margin: 0;" alt="TCP Connect Error">
        <div style="margin-top: 8px; font-size: 0.9em; line-height: 1.4;">
          <strong>Fig 3-2. b.</strong> TCP 연결 에러 상태
        </div>
      </div>
    </div>

#### 3.3.2.2 에러 관련 <span id="mastering-v1-error-details"></span>
- 마스터링 완료 후 엔코더 값이 `이후`칸에 표시 않으면 `확인`버튼을 눌러 재진입바랍니다.  
- 지속적으로 `ERROR_TCP_CONNECT` 가 뜨는 경우, 이더넷이 연결을 재확인바랍니다.  
    <div style="width:fit-content;">
    
    |제어기 예상 IP|오조립으로 인한 실제 제어기 IP|마스터링 키트에 설정된 IP|비고|
    |:---|:---|:---|:---|
    |192.168.1.150|192.168.3.150|192.168.1.71|실제 제어기는 3대역대, 키트는 1대역대 이므로 통신 불가|  
    - 실제 현장에서 발생했던 케이스입니다.  
    - 해당 경우, 제어기 조립을 다시 하거나, TP 의 네트워크 설정을 재설정 하거나, 마스터링 키트 IP 세팅을 3대역 폭으로 맞추면 해결할 수 있습니다.  
    - 키트 ip 세팅은 [2.2.2 접촉식 센서 통신 설정](../../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-network)를 참조해서 진행할 수 있습니다.  

    </div>

- 다음은 마스터링 수행 도중 발생 가능한 에러 리스트입니다.  
    <div style="width:fit-content;">

    |에러코드|내용|조치 사항|
    |:---|:---|:---|
    |`ERROR_MOTOR_ON_CHK`|모터 오프 상태에서 마스터링 시도|모터 온 상태에서 마스터링을 수행하세요.|
    |`ERROR_MOTOR_OFF_CHK`|마스터링 수행 시 모터 오프 감지| 마스터링 수행 시 기능 종료까지 Enable SW를 놓지 마세요. 초기 자세로 돌아가 마스터링을 재실행 하세요.|
    |`ERROR_VAL_THRESHOLD`|동작 중 Threshold 이상의 V홈을 감지하지 못함|V홈이 탐지되지 않았습니다. 1번 클릭 후 센서를 V홈 근처에 놓고 마스터링을 재진행해주세요.|
    |`ERROR_NO_SENSOR_VALS`|기록된 센서데이터가 없습니다.|초기 자세로 돌아가 마스터링을 재실행 하세요. 반복적인 문제 발생시 plug-in APP 소프트웨어를 확인하세요.|
    |`ERROR_NO_ENC_VALS`|기록된 엔코더 데이터가 없습니다.|초기 자세로 돌아가 마스터링을 재실행 하세요. 반복적인 문제 발생시 plug-in APP 소프트웨어를 확인하세요.|
    |`ERROR_TCP_RES_FAIL`| TCP/IP 통신 response fail | 접촉식 센서의 연결 상태 및 설정 환경을 확인하세요. |
    |`ERROR_TCP_RES_NULL`| TCP/IP 통신 response null | 접촉식 센서의 연결 상태 및 설정 환경을 확인하세요.|
    |`ERROR_TCP_CONNECT` | TCP/IP 통신 Open 에러 | 접촉식 센서의 연결 상태 및 설정 환경을 확인하세요. |
    |`ERROR_PLAYBACK` | Playback 실행 에러 | 제어기 재기동을 진행해주세요. |

    </div>

[__SOURCE](v2/README.md)
<h1 id="mastering-v2">4. 마스터링 V2</h1>

접촉식 센서 기반 마스터링 플러그인의 V2 버전에 대해 설명합니다. 센서 연결 및 축 선택, 마스터링 진행 그래프, 이전 스캔 및 센서 이상 감지 화면을 확인할 수 있습니다.

마스터링 V2는 제어기 SW `70.06-00`부터 지원합니다.

[__SOURCE](v2/02_about_kit/3-com_initialization/README.md)
<h2 id="mastering-v2-plugin-settings">4.1 마스터링 기능 설정</h2>

마스터링 플러그인 설치가 완료되면 TP의 설정 화면에서 마스터링을 수행할 수 있습니다.

- 설정 위치 : TP의 `홈` > `시스템` > `4: 응용 파라미터` > `마스터링`

- 마스터링 메뉴 번호는 설치된 응용 프로그램에 따라 달라질 수 있습니다.

<figure>
  <img src="../../../_assets/v2/menu.png" alt="응용 파라미터에서 마스터링 메뉴가 표시된 화면">
  <figcaption>Fig 4.1-1. 응용 파라미터의 마스터링 메뉴</figcaption>
</figure>

<figure>
  <img src="../../../_assets/v2/standby.png" alt="센서가 연결되지 않고 선택 축의 스캔이 없는 마스터링 대기 화면">
  <figcaption>Fig 4.1-2. 마스터링 대기 화면</figcaption>
</figure>

|항목|내용|
|:---|:---|
|IP 주소 / 포트 번호|[2.2 센서 초기 설정 및 연결](../../../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-setup)에서 설정한 키트의 IP 주소와 포트 번호를 입력합니다.|
|센서 값|연결 후 마지막으로 수신한 센서 값과 통신 정보를 표시합니다.|
|축 번호|마스터링을 수행할 대상 축을 표시합니다.|
|진행 상태|대기, 이동 또는 마스터링 진행 상태와 필요한 안내를 표시합니다.|
|엔코더 옵셋 전 / 후|선택 축의 마스터링 전·후 엔코더 옵셋을 표시합니다.|

TP 하단의 `확인`은 화면 설정을 저장하고 닫습니다. 저장에 실패하면 안내가 표시되며 화면에 남습니다.

[__SOURCE](v2/02_about_kit/3-com_initialization/connection.md)
### 4.1.1 센서 연결 및 축 선택 <span id="mastering-v2-sensor-connection"></span>

`IP 주소`와 `포트 번호`를 입력한 뒤 `연결`을 누릅니다.

<figure>
  <img src="../../../_assets/v2/connected.png" alt="센서 연결 후 센서 값과 연결 끊기 버튼이 표시된 화면">
  <figcaption>Fig 4.1-3. 센서 연결 완료 화면</figcaption>
</figure>

- **`연결`** : 입력한 IP 주소와 포트로 마스터링 키트에 연결합니다. 연결 중에는 중복으로 요청할 수 없습니다. 연결 후 `센서 값`이 표시되는지 확인합니다. `수신`, `주기`, `응답`은 각각 마지막 수신 후 경과 시간, 요청 주기, 응답 시간을 표시합니다.

- **`연결 끊기`** : 센서와의 통신을 종료합니다. 연결 중에는 IP 주소와 포트 번호를 변경할 수 없으므로, 연결을 끊은 뒤 수정합니다.

- **`◀` / `▶`** : 이전 축 또는 다음 축을 선택합니다. 선택한 축의 번호, 엔코더 옵셋 및 이전 스캔(보관된 경우)을 확인할 수 있습니다. 작업 중에는 축을 변경할 수 없습니다.

- **키패드 조작**: Shift <img src="../../../_assets/v2/tp630-key-shift.png" alt="" style="height: 1.35em; vertical-align: middle;"> + 방향키 <img src="../../../_assets/v2/tp630-key-direction.png" alt="" style="height: 1.6em; vertical-align: middle;"> 조합으로 선택 영역을 지정할 수 있습니다. 버튼에 초점이 있을 때 Enter <img src="../../../_assets/v2/tp630-key-enter.png" alt="" style="height: 1.35em; vertical-align: middle;">를 누르면 해당 버튼을 실행합니다.

<figure>
  <img src="../../../_assets/v2/keypad-disconnect-focus.png" alt="키패드 조작으로 연결 끊기 버튼에 노란 테두리가 표시된 마스터링 화면">
  <figcaption>Fig 4.1-4. 키패드로 선택한 ‘연결 끊기’ 버튼</figcaption>
</figure>

연결에 실패하거나 연결이 끊기면 센서 값에 `연결 끊김`이 표시됩니다. 키트의 전원·케이블과 IP 주소·포트 번호를 확인한 뒤 <strong><code>다시 연결</code></strong>을 누릅니다.

<figure>
  <img src="../../../_assets/v2/connection-error.png" alt="연결 실패 후 다시 연결 버튼이 표시된 화면">
  <figcaption>Fig 4.1-5. 센서 연결 실패 화면</figcaption>
</figure>

> 화면의 IP 주소와 포트 번호는 예시입니다. 실제 사용 시 키트에 설정된 값을 입력합니다.

{% hint style="info" %}
TP 하단의 `확인`을 눌러 마스터링 화면을 닫으면 센서 연결이 자동으로 끊어집니다.
{% endhint %}

[__SOURCE](v2/01_intro/README.md)
<h2 id="mastering-v2-workflow">4.2 마스터링 전체 과정</h2>

[1.2.1 시스템 환경](../../01_intro/2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-system-environment)과 [2. 마스터링 키트 구성 및 설정](../../02_about_kit/README.md?cont_model=${cont_model}#mastering-kit-setup)을 따라 사전 준비를 마칩니다.

{% hint style="warning" %}
**마스터링은 수동 모드, 모터 온 상태에서 수행합니다. 동작이 끝날 때까지 이네이블 스위치를 잡고 있어야 합니다.**
{% endhint %}

| 단계 | 작업 | 조작 및 확인 사항 |
| :---: | :--- | :--- |
| 1 | **축 선택** | TP에서 `홈` > `시스템` > `4: 응용 파라미터` > `마스터링`을 열고, `◀` 또는 `▶`로 대상 축을 선택합니다. |
| 2 | **시작 위치 이동** | 센서를 장착하지 않은 상태에서 육안으로 V홈 위치를 맞춥니다. |
| 3 | **센서 장착** | 로봇이 완전히 정지한 뒤 센서를 장착하고 팁이 V홈 중앙 가까이에 있는지 확인합니다. 축 위치를 다시 맞춰야 하면, 로봇이 정지한 상태에서 센서를 먼저 분리합니다. |
| 4 | **센서 연결** | 화면 상단의 `연결` 버튼을 눌러 센서값이 표시되는지 확인합니다. |
| 5 | **마스터링 시작** | `2. 마스터링 시작`을 누릅니다. 화면에서 진행 상태를 확인합니다. |
| 6 | **완료 확인** | 화면에 `저장됨`과 `옵셋 도착`이 표시되는지 확인합니다. |
| 7 | **센서 분리** | 로봇이 완전히 정지한 뒤 센서를 분리합니다. 다른 축을 마스터링하려면 같은 화면에서 해당 축을 선택하고 2단계부터 반복합니다. |
| — | **(선택) 엔코더 옵셋으로 이동** | 선택한 축을 현재 설정된 기구적 원점으로 이동할 때 사용합니다. |

{% hint style="info" %}
회전축 마스터링은 시작 위치를 기준으로 -1.5°~+1.5°를 스캔합니다. 따라서 센서를 장착하기 전에 V홈 위치를 육안으로 맞춥니다.
{% endhint %}

[__SOURCE](v2/03_operation/README.md)
<h2 id="mastering-v2-operations">4.3 마스터링 수행</h2>

접촉식 센서 기반 마스터링을 수행하는 과정을 설명합니다.  
동작 과정에서 발생하는 에러코드와 필요조치 또한 확인하실 수 있습니다.  

  - [4.3.1 동작 환경 및 과정](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v2-operation)
    - [4.3.1.1 시험 환경](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v2-environment)
    - [4.3.1.2 마스터링 시작 및 진행 상태](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v2-status-log)
    - [4.3.1.3 완료 확인](1-mastering_step/README.md?cont_model=${cont_model}#mastering-v2-results)
    - [4.3.1.4 그래프](1-mastering_step/scan.md?cont_model=${cont_model}#mastering-v2-scan-history)
    - [4.3.1.5 선택 기능](1-mastering_step/options.md?cont_model=${cont_model}#mastering-v2-options)
      - [엔코더 옵셋 이동](1-mastering_step/options.md?cont_model=${cont_model}#mastering-v2-offset-move)
      - [보정값 수동 확인](1-mastering_step/options.md?cont_model=${cont_model}#mastering-v2-offset-check)

<br>

  - [4.3.2 동작 에러 코드](2-error/README.md?cont_model=${cont_model}#mastering-v2-errors)
    - [4.3.2.1 에러 화면 예시](2-error/README.md?cont_model=${cont_model}#mastering-v2-error-example)
    - [4.3.2.2 에러 관련](2-error/README.md?cont_model=${cont_model}#mastering-v2-error-details)
    - [4.3.2.3 센서 이상 감지 및 그래프 확인](2-error/sensor-anomaly.md?cont_model=${cont_model}#mastering-v2-sensor-anomaly)



[__SOURCE](v2/03_operation/1-mastering_step/README.md)
### 4.3.1 동작 환경 및 과정 <span id="mastering-v2-operation"></span>

센서가 연결되면 선택한 축의 마스터링을 진행합니다.

#### 4.3.1.1 시험 환경 <span id="mastering-v2-environment"></span>

{% hint style="info" %}
마스터링 센서 장착 전, 육안으로 V홈 위치를 맞추십시오.
{% endhint %}

<table role="presentation" style="border: none; table-layout: fixed;">
  <tr>
    <td style="width: 60%; padding-left: 0; border: none; vertical-align: middle;">
      <figure style="width: 400px; max-width: 100%; margin: 0;">
        <div style="display: flex; gap: 10px; align-items: center;">
          <img src="../../../_assets/00_mastering_Vdent_render.png" alt="마스터링 키트 장착 렌더 이미지" style="height: 185px; max-width: 49%; object-fit: contain; object-position: left center;">
          <img src="../../../_assets/01_mastering_real_picture.png" alt="마스터링 키트 실제 체결 모습" style="height: 185px; max-width: 46%; object-fit: contain; object-position: left center;">
        </div>
        <figcaption>Fig 4.3.1-1. 센서 팁과 V홈 위치 예시</figcaption>
      </figure>
    </td>
    <td style="border: none; vertical-align: middle; padding-left: 0.5em; word-break: keep-all;">
      <p style="margin: 0;">센서를 장착하였을 때 그림과 같이 V홈 근처에 센서 팁이 위치해야 합니다.</p>
    </td>
  </tr>
</table>

{% hint style="warning" %}
**위치를 다시 맞추기 전, 로봇이 완전히 정지한 상태에서 센서를 분리하십시오.**
{% endhint %}

#### 4.3.1.2 마스터링 시작 및 진행 상태 <span id="mastering-v2-status-log"></span>

상기 V홈 일치 과정이 끝나면 `2. 마스터링 시작`을 눌러 진행합니다.

#### 4.3.1.3 완료 확인 <span id="mastering-v2-results"></span>

<figure>
  <img src="../../../_assets/v2/completed.png" alt="완료 진행 상태와 저장됨·옵셋 도착 배지를 빨간색 테두리로 표시한 마스터링 완료 화면">
  <figcaption id="mastering-v2-completed-figure">Fig 4.3.1-2. 마스터링 완료 화면</figcaption>
</figure>

화면에 표시되는 진행 상태는 다음과 같습니다.

|진행 상태|내용|
|:---|:---|
|대기중|화면에 진입했거나 작업을 기다리는 상태입니다.|
|P1 / P2로 이동|마스터링을 진행하며 두 방향에서 센서 값을 측정합니다.|
|옵셋 적용 및 이동|검출 결과로 엔코더 옵셋을 보정하고 보정된 원점으로 이동합니다.|
|마스터링이 종료 되었습니다.|옵셋 저장이 확인되고 보정된 위치까지 이동한 상태입니다.|

엔코더 옵셋 상태 표시는 다음과 같습니다.

|화면 표시|의미|
|:---|:---|
|`저장됨`|엔코더 옵셋 저장이 확인된 상태입니다.|
|`옵셋 도착`|마스터링에서 보정된 원점에 도착한 상태입니다.|
|`저장 미확인`|엔코더 옵셋 저장 여부를 확인하지 못한 상태입니다.|
|`저장 다시 확인` (버튼)|저장 여부를 다시 확인합니다. 옵셋을 다시 저장하거나 로봇을 움직이지 않습니다.|

**`저장 미확인`이면** `저장 다시 확인`을 누르십시오. `저장됨`으로 바뀌면 로봇 정지와 `옵셋 도착`을 확인한 뒤 작업을 계속하십시오.

**`저장 미확인`이 계속되면** 축 전환·로봇 이동·마스터링을 하지 마십시오. 대상 축과 오류 메시지를 유지보수 담당자에게 전달하고, 점검 후 저장 상태를 다시 확인하십시오.

[__SOURCE](v2/03_operation/1-mastering_step/scan.md)
#### 4.3.1.4 그래프 <span id="mastering-v2-scan-history"></span>

마스터링 진행 중에는 `현재 축 위치`와 `센서 값 그래프`를 표시합니다. 회전축의 현재 위치는 °, 직선축의 현재 위치는 mm로 표시합니다. 아래 그림은 회전축의 예시입니다.

<figure>
  <img src="../../../_assets/v2/scanning.png" alt="마스터링 진행 중 P1 및 P2 센서 곡선이 표시된 화면">
  <figcaption>Fig 4.3.1-3. 마스터링 진행 중 화면</figcaption>
</figure>

- **센서 곡선:** 초록 실선은 `P2 → P1`, 파란 점선은 `P1 → P2`의 센서값을 나타냅니다. 측정한 방향만 표시합니다.

- **위치 표시:** 눈금 중앙은 스캔 기준점입니다. 세로 점선은 진행 위치, 완료 후 붉은 세로선은 검출된 V홈 위치입니다.

- **V홈 값:** 스캔 기준점에서 검출 위치까지의 차이이며, 현재 축 위치나 엔코더 옵셋이 아닙니다.

<figure>
  <img src="../../../_assets/v2/v-groove-completed.png" alt="마스터링 완료 후 검출한 V홈의 위치가 붉은 세로선과 각도 값으로 표시된 그래프">
  <figcaption>Fig 4.3.1-4. V홈 검출 완료 화면</figcaption>
</figure>

플러그인을 나갔다가 다시 열면, 선택한 축에 저장된 스캔이 있을 경우 가장 최근 스캔을 불러와 `이전 스캔`으로 표시합니다.

[__SOURCE](v2/03_operation/1-mastering_step/options.md)
#### 4.3.1.5 선택 기능 <span id="mastering-v2-options"></span>

##### 엔코더 옵셋 이동 <span id="mastering-v2-offset-move"></span>

`1. 엔코더 옵셋 이동`은 선택한 축을 현재 엔코더 옵셋으로 설정된 기구적 원점으로 이동시키는 기능입니다. 이 버튼은 V홈을 탐색하지 않습니다.

<figure>
  <img src="../../../_assets/v2/offset-done.png" alt="기존 엔코더 옵셋 위치에 도착한 화면">
  <figcaption>Fig 4.3.1-5. 엔코더 옵셋 이동 완료 화면</figcaption>
</figure>

진행 상태에 `옵셋 위치로 이동 / 도착`이 표시되며, `이동됨`은 선택한 축이 설정된 기구적 원점에 도착했다는 뜻입니다.

##### 보정값 수동 확인 <span id="mastering-v2-offset-check"></span>

전 축 마스터링 후 보정값을 별도로 확인하려면 먼저 TP에서 `관리자 모드`로 진입하십시오. 그런 다음 `시스템` > `3: 로봇 파라미터` > `4: 엔코더 옵셋`에서 `보정된 엔코더`가 마스터링 화면의 `엔코더 옵셋(이후)` 값과 일치하는지 확인합니다. 보정된 원점에 도착한 상태에서는 `현재 엔코더`가 `0x400000`으로 표시됩니다.

[__SOURCE](v2/03_operation/2-error/README.md)
### 4.3.2 동작 에러 코드 <span id="mastering-v2-errors"></span>

#### 4.3.2.1 에러 화면 예시 <span id="mastering-v2-error-example"></span>

V2에서는 마스터링 진행 상태에 작업자 안내 문구를 표시합니다. 모터 오프 상태에서 시작하면 모터 상태를 확인하라는 안내가, 센서를 연결하지 않고 마스터링을 시작하면 센서 연결과 측정값을 확인하라는 안내가 표시됩니다.

<figure>
  <img src="../../../_assets/v2/no-sensor.png" alt="센서를 연결하지 않고 마스터링을 시작한 경우의 안내">
  <figcaption>Fig 4.3.2-1. 센서 미연결 안내</figcaption>
</figure>

<figure>
  <img src="../../../_assets/v2/motor-off.png" alt="모터 오프 상태에서 마스터링을 시작한 경우의 안내">
  <figcaption>Fig 4.3.2-2. 모터 오프 안내</figcaption>
</figure>

안내창의 `확인`은 해당 안내창만 닫습니다. 마스터링을 시작하거나 TP 화면을 닫는 버튼이 아닙니다.

#### 4.3.2.2 에러 관련 <span id="mastering-v2-error-details"></span>

|화면 표시 내용|확인 사항|
|:---|:---|
|센서에 연결할 수 없음|키트 전원·이더넷 케이블·IP 주소·포트를 확인합니다.|
|V홈을 찾지 못함|센서 팁이 V홈 근처에 있는지 확인합니다. 측정 범위 밖이면 보정되지 않습니다.|
|옵셋 저장을 확인할 수 없음|`저장 다시 확인`을 눌러 `저장됨`을 확인한 뒤 작업을 계속합니다.|
|제어기 상태를 확인할 수 없음|TP와 제어기의 연결 상태를 확인합니다.|

기존 에러 코드 목록은 [3.3.2 동작 에러 코드](../../../03_operation/2-error/README.md?cont_model=${cont_model}#mastering-v1-errors)를 참조하십시오. 센서 값 이상 안내가 표시된 경우 [4.3.2.3 센서 이상 감지 및 그래프 확인](sensor-anomaly.md?cont_model=${cont_model}#mastering-v2-sensor-anomaly)을 참조하십시오.

[__SOURCE](v2/03_operation/2-error/sensor-anomaly.md)
#### 4.3.2.3 센서 이상 감지 및 그래프 확인 <span id="mastering-v2-sensor-anomaly"></span>

마스터링 중 센서 값이 한 번이라도 `3000` 미만이면 이상으로 감지해 동작을 중단하고 안내 화면을 표시합니다. 센서 팁이 마스터링 블록을 벗어나면 센서 값이 이 기준 아래로 떨어질 수 있습니다.

{% hint style="info" %}
이상 감지 기준값 `3000`은 센서 초기화를 완료한 상태를 기준으로 합니다. 마스터링 전에 반드시 [2.2.1 접촉식 센서 초기화](../../../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-initialize)를 완료하십시오.
{% endhint %}

<figure>
  <img src="../../../_assets/v2/trip-confirmed.png" alt="센서 이상 감지 안내와 연결 끊기 및 그래프 보기 버튼">
  <figcaption>Fig 4.3.2-3. 센서 이상 감지 화면 (정지 확인 후)</figcaption>
</figure>

{% hint style="warning" %}
**센서 파손 위험: 로봇을 움직이지 말고, 완전 정지 후 센서와 블록을 점검하십시오.**
{% endhint %}

- **`연결 끊기`** : 정지가 확인되고 통신이 연결된 경우 센서 통신을 종료할 수 있습니다. 이 버튼은 센서를 물리적으로 분리하지 않습니다.

- **`그래프 보기`** : 정지가 확인되면 안내 화면에서 그래프로 전환할 수 있습니다. 이상 직전 값과 이상 값을 표시하며, 위치를 확인할 수 있는 경우 그래프에 이상 지점을 표시합니다. 로봇을 움직이거나 마스터링을 다시 시작하는 버튼이 아닙니다.

<figure>
  <img src="../../../_assets/v2/trip-graph.png" alt="그래프 보기 선택 후 이상 직전 값과 이상 지점을 표시한 화면">
  <figcaption>Fig 4.3.2-4. ‘그래프 보기’ 클릭 시 화면</figcaption>
</figure>

- 키패드에서 `Shift + 방향키`로 사용 가능한 버튼을 선택한 뒤 `Enter`를 누릅니다.

- 플러그인을 다시 열면, 저장된 중단 기록은 `중단된 스캔`으로 표시되며 실제 측정 구간만 보여줍니다.

<figure>
  <img src="../../../_assets/v2/interrupted.png" alt="플러그인 재진입 후 중단된 스캔과 이전 센서 이상 기록이 표시된 화면">
  <figcaption>Fig 4.3.2-5. 이상치 감지 후 플러그인 재진입 화면</figcaption>
</figure>
