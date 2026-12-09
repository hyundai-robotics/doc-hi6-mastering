### 4.3.1 Operating conditions and procedure <span id="mastering-v2-operation"></span>

Once the sensor is connected, master the selected axis.

#### 4.3.1.1 Setup <span id="mastering-v2-environment"></span>

{% hint style="info" %}
Visually align the V-groove before mounting the mastering sensor.
{% endhint %}

<table role="presentation" style="border: none; table-layout: fixed;">
  <tr>
    <td style="width: 60%; padding-left: 0; border: none; vertical-align: middle;">
      <figure style="width: 400px; max-width: 100%; margin: 0;">
        <div style="display: flex; gap: 10px; align-items: center;">
          <img src="../../../_assets/00_mastering_Vdent_render.png" alt="Rendering of the mounted mastering kit" style="height: 185px; max-width: 49%; object-fit: contain; object-position: left center;">
          <img src="../../../_assets/01_mastering_real_picture.png" alt="Photo of the mounted mastering kit" style="height: 185px; max-width: 46%; object-fit: contain; object-position: left center;">
        </div>
        <figcaption>Fig 4.3.1-1. Example sensor tip and V-groove positions</figcaption>
      </figure>
    </td>
    <td style="border: none; vertical-align: middle; padding-left: 0.5em;">
      <p style="margin: 0;">With the sensor mounted, its tip must be near the V-groove, as shown.</p>
    </td>
  </tr>
</table>

{% hint style="warning" %}
**Before realigning the axis, wait until the robot has stopped completely and remove the sensor.**
{% endhint %}

#### 4.3.1.2 Starting mastering and monitoring progress <span id="mastering-v2-status-log"></span>

After aligning the V-groove and checking the sensor position, press `2. Start mastering`.

#### 4.3.1.3 Verifying completion <span id="mastering-v2-results"></span>

<figure>
  <img src="../../../_assets/v2/completed.png" alt="Mastering completion screen with the completion message and the Saved and Offset reached indicators outlined in red">
  <figcaption id="mastering-v2-completed-figure">Fig 4.3.1-2. Mastering complete</figcaption>
</figure>

The screen displays the following progress states.

| Progress | Meaning |
|:---|:---|
| Standby | The screen is open and ready for an operation. |
| `move to P1.` / `move to P2.` | Mastering is in progress and sensor readings are collected in both directions. |
| Applying the offset and moving | The encoder offset is corrected using the detected V-groove, and the axis moves to the corrected zero position. |
| `mastering end.` | The offset has been saved and the axis has reached the corrected position. |

The encoder offset indicators are described below.

| On-screen label | Meaning |
|:---|:---|
| `Saved` | The encoder offset was saved and verified. |
| `Offset reached` | The axis reached the mechanical zero established by mastering. |
| `Save unverified` | The plug-in could not verify that the encoder offset was saved. |
| `Recheck save` (button) | Checks whether the offset was saved. It does not save the offset again or move the robot. |

**If `Save unverified` appears,** press `Recheck save`. If it changes to `Saved`, check that the robot has stopped and that `Offset reached` is displayed before continuing.

**If `Save unverified` remains,** do not switch axes, move the robot, or run mastering. Report the affected axis and the error message to maintenance, then recheck the save status after inspection.
