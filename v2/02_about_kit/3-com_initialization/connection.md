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
