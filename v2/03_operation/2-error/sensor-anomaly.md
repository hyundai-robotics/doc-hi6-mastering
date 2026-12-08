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
