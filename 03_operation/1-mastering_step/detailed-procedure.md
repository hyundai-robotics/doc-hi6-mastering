#### 3.3.1.3 Detailed procedure

1. Encoder offset correction - by direct teaching<br>
    1-a) Jog robot to align V-groove/scale bar (via TP, Teaching Pendant).<br>
    1-b) Reset encoder offsets for individual or all joints at the aligned position.<br>
    - Enter the encoder offset setup page<br>
    &rightarrow; `TP` > Enter the `Engineer Mode` (R-Button + 314) > `System` > `3: Robot parameter` > `4: Encoder offset`<br>
    - Proceed with encoder offset initialization<br>
        (1) When resetting individual joint:<br>
        → Click `Corrrected encoder` value of the corresponding joint > Click `Reset one` > `Shift + OK` > `OK`<br>
        (2) When resetting all joint:<br>
        → Click `Reset all` > `Shift + OK` > `OK`<br>

2. Encoder offset correction - by using plugin<br>
    (1) After completing the steps in 1, enter the mastering plugin<br>
        &rightarrow; `TP` > `system` > `4: Application parameter` > `Mastering`<br>
    (2) Enter the joint number in `Joint Number` > Click `Confirm`<br>
    (3) Re-enter the mastering plugin to make sure the joint settings are correct.<br>
    (4) If it's okay, `motor on` > `enable switch on` > Click `Go to the enc offset`.<br>
        &rightarrow; Move to the origin position of the previously set.<br>
    (5) Mount the sensor on the joint entered in (2).<br>
        <div style="width: 630px;">
          <table style="margin-left: 0; border: none; border-collapse: collapse; width: 630px; table-layout: fixed;">
            <tr>
              <td style="width: 315px; border: none; vertical-align: bottom; padding: 0 5px 0 0;">
                <img src="../../_assets/00_mastering_Vdent_render.png" style="width: 100%; height: 200px; object-fit: cover; display: block;" alt="Render image">
              </td>
              <td style="width: 315px; border: none; vertical-align: bottom; padding: 0 0 0 5px;">
                <img src="../../_assets/01_mastering_real_picture.png" style="width: 100%; height: 200px; object-fit: cover; display: block;" alt="Real image">
              </td>
            </tr>
            <tr>
              <td colspan="2" style="border: none; padding-top: 8px; font-size: 0.9em; white-space: nowrap;">
                Fig 3.3.1-1. Mastering sensor installation image (left: render image, right: real image)
              </td>
            </tr>
          </table>
        </div>
    (6) Make sure the sensor tip is near the V groove.<br>
        &rightarrow; If it is not located in the V groove, remove the sensor and repeat the visual alignment and offset initialization in step 1.<br>
    (7) 2. Click the `2. Start Mastering`.<br>
    (8) When mastering is complete, click `OK`.<br>
    (9) Remove the sensor.<br>
    (10) If there are additional joint to mastering, proceed again from (1).<br>

3. After mastering of all axes is completed, move to the updated encoder origin.
    - `TP` > `system` > `3: Robot parameter` > `4: Encoder offset` > `Moving` > `Shift + OK` > `OK`<br>
    - The `Corrected encoder` has already been updated, so its value will not change even if the robot moves to the origin.<br>

4. Check whether encoder offset is corrected after mastering.<br>
    - `TP` > `system` > `3: Robot parameter` > `4: Encoder offset`<br>
    - Please check whether the encoder offset value updated through mastering is the same as the `Corrected encoder` value.<br>
    - Check whether the `Current encoder` value for each axis is `0x400000`.<br>

<br>
