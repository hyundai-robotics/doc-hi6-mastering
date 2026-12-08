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
