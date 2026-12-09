<h2 id="mastering-v1-sensor-setup">2.2 Sensor setup and connection</h2>

#### 2.2.1 Contact sensor initialization <span id="mastering-v1-sensor-initialize"></span>

**Initialize the sensor once before mounting it on the first axis.**

1. Check the reading. Mastering cannot proceed if the mounted sensor gives a `negative` reading, as illustrated in Fig 2.2-1(a).
2. Hold the sensor off the robot, as shown in Fig 2.2-1(a), and press the `Preset` button shown in Fig 2.2-1(b).
3. Press the sensor tip and confirm that the reading is `positive`, as shown in Fig 2.2-1(c).
4. **Whenever you mount the sensor on another axis, verify that the reading is positive before starting mastering.**

<div style="width: 657px;">
  <table style="margin-left: 0; border: none; border-collapse: collapse; width: 630px; table-layout: fixed;">
    <tr>
      <td style="width: 219px; border: none; vertical-align: bottom; padding: 0 5px 0 0;">
        <img src="../../_assets/06_preset.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;" alt="Negative value">
      </td>
      <td style="width: 219px; border: none; vertical-align: bottom; padding: 0 5px;">
        <img src="../../_assets/09_preset_pressed.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;" alt="Preset button">
      </td>
      <td style="width: 219px; border: none; vertical-align: bottom; padding: 0 0 0 5px;">
        <img src="../../_assets/07_pressed.PNG" style="width: 100%; height: 160px; object-fit: cover; display: block;" alt="Positive value">
      </td>
    </tr>
    <tr style="font-size: 0.85em; line-height: 1.3;">
      <td style="border: none; padding-top: 10px; vertical-align: top; word-break: keep-all; padding-right: 5px;">
        Fig 2.2-1. a. Negative value when holding the sensor
      </td>
      <td style="border: none; padding-top: 10px; vertical-align: top; word-break: keep-all; padding: 10px 5px 0 5px;">
        b. when pressing the preset button
      </td>
      <td style="border: none; padding-top: 10px; vertical-align: top; word-break: keep-all; padding-left: 5px;">
        c. Positive value when sensor is pressed
      </td>
    </tr>
  </table>
</div>

#### 2.2.2 Contact sensor communication settings <span id="mastering-v1-sensor-network"></span>

- Install the setup utility from the mastering software package on a separate, approved PC. Registration is required to use the utility.
- `IP Search` may not work on PCs subject to company security policies.
- Connect the PC to the communication module and use the utility to configure the IP address and port.
- After configuration, use an Ethernet cable to connect the [communication module shown in Fig 2.1-1(b)](../1-kit_description/README.md?cont_model=${cont_model}#mastering-v1-kit-module) to the ${cont_model} controller.

<div style="width: 630px;">
  <table style="margin-left: 0; border: none; border-collapse: collapse; width: 630px; table-layout: fixed;">
    <tr>
      <td style="border: none; vertical-align: bottom; padding: 0;">
        <img src="../../_assets/08_ip_configuration.PNG" style="max-height: 30vh; max-width: 430px; display: block;" alt="IP configuration">
      </td>
    </tr>
    <tr>
      <td style="border: none; padding-top: 10px; font-size: 0.9em; font-weight: bold;">
        Fig 2.2-2. <a href="https://www.keyence.co.kr/download/download/confirmation/?dlAssetId=AS_135945&dlSeriesId=&dlModelId=&dlLangId=&dlLangType=en-GB" target="_blank">IP configurator</a>
      </td>
    </tr>
    <tr>
      <td style="border: none; padding-top: 10px; font-size: 0.9em; line-height: 1.6;">
        <ul style="margin: 0; padding-left: 20px; list-style-type: disc;">
          <li><code>Network Adaptor</code> : Network adaptor info for connected computer.</li>
          <li><code>IP Search Range</code> : Searching for the connected device's IP address.</li>
          <li><code>IP Address/Mac Address</code> : IP address and MAC address of the connected device</li>
          <li><code>IP Setting/Reset</code> : IP settings button (edit) and reset button (<u>only for changing IP settings</u>)</li>
        </ul>
      </td>
    </tr>
  </table>
</div>
