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
