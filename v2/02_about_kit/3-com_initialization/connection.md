### 4.1.1 Connecting the sensor and selecting an axis <span id="mastering-v2-sensor-connection"></span>

Enter the IP address and port, then press `Connect`.

<figure>
  <img src="../../../_assets/v2/connected.png" alt="Connected sensor showing a sensor value and the Disconnect button">
  <figcaption>Fig 4.1-3. Sensor connected</figcaption>
</figure>

- **`Connect`:** Connects to the mastering kit at the specified IP address and port. Wait for the current connection attempt to finish before trying again. Check that a `Sensor value` appears. The timing indicators show the time since the last reading, the request cycle, and the reply time.

- **`Disconnect`:** Ends communication with the sensor. Disconnect before changing the IP address or port.

- **`◀` / `▶`:** Selects the previous or next axis. The screen shows the selected axis number, encoder offset, and previous scan, if one is saved. You cannot change axes during an operation.

- **Keypad:** Press Shift <img src="../../../_assets/v2/tp630-key-shift.png" alt="" style="height: 1.35em; vertical-align: middle;"> + an arrow key <img src="../../../_assets/v2/tp630-key-direction.png" alt="" style="height: 1.6em; vertical-align: middle;"> to move the focus. Press Enter <img src="../../../_assets/v2/tp630-key-enter.png" alt="" style="height: 1.35em; vertical-align: middle;"> to activate the focused button.

<figure>
  <img src="../../../_assets/v2/keypad-disconnect-focus.png" alt="Disconnect button outlined in yellow after selection with the keypad">
  <figcaption>Fig 4.1-4. Disconnect button selected with the keypad</figcaption>
</figure>

If the connection fails or drops, `Connection lost` appears in the sensor value field. Check kit power, the cable, the IP address, and the port, then press **`Reconnect`**.

<figure>
  <img src="../../../_assets/v2/connection-error.png" alt="Sensor connection failure with the Reconnect button visible">
  <figcaption>Fig 4.1-5. Sensor connection failure</figcaption>
</figure>

> The IP address and port in the figures are examples. Use the values configured on your kit.

{% hint style="info" %}
Closing the mastering screen with `OK` automatically disconnects the sensor.
{% endhint %}
