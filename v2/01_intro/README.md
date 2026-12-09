<h2 id="mastering-v2-workflow">4.2 Mastering workflow</h2>

Before you start, follow [1.2.1 System requirements](../../01_intro/2-about_contact_based_mastering/README.md?cont_model=${cont_model}#mastering-v1-system-environment) and [2. Mastering kit setup](../../02_about_kit/README.md?cont_model=${cont_model}#mastering-kit-setup).

{% hint style="warning" %}
**Perform mastering in manual mode with the motors on. Hold the enabling switch until the operation ends.**
{% endhint %}

| Step | Task | What to do |
| :---: | :--- | :--- |
| 1 | **Select the axis** | On the teach pendant (TP), open `Home` > `System` > `4: Application Parameters` > `Mastering` and select the axis with `◀` or `▶`. |
| 2 | **Align the starting position** | Visually align the V-groove with the sensor removed. |
| 3 | **Mount the sensor** | Once the robot has stopped completely, mount the sensor and check that the tip is near the center of the V-groove. If you need to realign the axis, remove the sensor first while the robot is stationary. |
| 4 | **Connect the sensor** | Press `Connect` at the top of the screen and check that a sensor reading appears. |
| 5 | **Start mastering** | Press `2. Start mastering` and monitor the progress on the screen. |
| 6 | **Verify completion** | Check that `Saved` and `Offset reached` are displayed. |
| 7 | **Remove the sensor** | Once the robot has stopped completely, remove the sensor. To master another axis, select it on the same screen and repeat from step 2. |
| - | **Optional: Go to the encoder offset** | Move the selected axis to its currently configured mechanical zero. |

{% hint style="info" %}
For a rotary axis, mastering scans from -1.5° to +1.5° relative to the starting position. Visually align the V-groove before mounting the sensor.
{% endhint %}
