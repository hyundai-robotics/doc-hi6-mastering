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
