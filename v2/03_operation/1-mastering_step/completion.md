#### 4.3.1.3 Verifying completion

<figure>
  <img src="../../../_assets/v2/completed-en.png" alt="Mastering completion screen with the completion message and the Saved and Offset reached indicators outlined in red">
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
