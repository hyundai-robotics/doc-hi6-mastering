### 4.3.2 Errors and troubleshooting <span id="mastering-v2-errors"></span>

#### 4.3.2.1 Example messages <span id="mastering-v2-error-example"></span>

V2 shows operator messages in the mastering progress area. If you start with the motors off, the screen asks you to check the motor state. If you start without connecting the sensor, it asks you to check the sensor connection and readings.

<figure>
  <img src="../../../_assets/v2/no-sensor.png" alt="Message displayed when mastering is started without a sensor connection">
  <figcaption>Fig 4.3.2-1. Sensor not connected</figcaption>
</figure>

<figure>
  <img src="../../../_assets/v2/motor-off.png" alt="Message displayed when mastering is started with the motors off">
  <figcaption>Fig 4.3.2-2. Motors off</figcaption>
</figure>

`OK` in a message closes only that message. It does not start mastering or close the TP screen.

#### 4.3.2.2 Troubleshooting <span id="mastering-v2-error-details"></span>

| On-screen condition | What to check |
|:---|:---|
| Cannot connect to the sensor | Check kit power, the Ethernet cable, the IP address, and the port. |
| V-groove not found | Check that the sensor tip is near the V-groove. Mastering cannot correct the offset if the V-groove is outside the scan range. |
| Offset save cannot be verified | Press `Recheck save`. Continue only after `Saved` appears. |
| Controller status cannot be read | Check communication between the TP and the controller. |

For the legacy error codes, see [3.3.2 Error codes](../../../03_operation/2-error/README.md?cont_model=${cont_model}#mastering-v1-errors). If a sensor anomaly message appears, see [4.3.2.3 Sensor anomaly detection and graph inspection](sensor-anomaly.md?cont_model=${cont_model}#mastering-v2-sensor-anomaly).
