#### 4.3.2.3 Sensor anomaly detection and graph inspection <span id="mastering-v2-sensor-anomaly"></span>

If any sensor reading falls below `3000` during mastering, the plug-in detects an anomaly, stops the operation, and displays a message. The reading can fall below this threshold if the sensor tip moves off the mastering block.

{% hint style="info" %}
The `3000` threshold assumes that the sensor has been initialized. Complete [2.2.1 Contact sensor initialization](../../../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}#mastering-v1-sensor-initialize) before performing mastering.
{% endhint %}

<figure>
  <img src="../../../_assets/v2/trip-confirmed.png" alt="Sensor anomaly message with Disconnect and View graph buttons">
  <figcaption>Fig 4.3.2-3. Sensor anomaly screen after the robot has stopped</figcaption>
</figure>

{% hint style="warning" %}
**Risk of sensor damage: Do not move the robot. Wait until it has stopped completely, then inspect the sensor and the block.**
{% endhint %}

- **`Disconnect`:** Ends communication with the sensor after the robot has stopped, if the sensor is still connected. It does not physically remove the sensor.

- **`View graph`:** Opens the graph after the robot has stopped. It shows the reading immediately before the anomaly, the triggering reading, and the anomaly position if available. It does not move the robot or restart mastering.

<figure>
  <img src="../../../_assets/v2/trip-graph.png" alt="Graph showing the previous and triggering readings and the anomaly position">
  <figcaption>Fig 4.3.2-4. Screen after selecting View graph</figcaption>
</figure>

- On the keypad, use `Shift + an arrow key` to select an available button, then press `Enter`.

- When you reopen the plug-in, a saved interruption is marked `Interrupted scan`. The graph shows only the part of the scan that was measured.

<figure>
  <img src="../../../_assets/v2/interrupted.png" alt="Restored interrupted scan and previous sensor anomaly record after reopening the plug-in">
  <figcaption>Fig 4.3.2-5. Reopening the plug-in after a sensor anomaly</figcaption>
</figure>
