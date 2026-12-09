#### 4.3.1.4 Graph <span id="mastering-v2-scan-history"></span>

During mastering, the screen shows the `Current joint position` and the sensor reading graph. Position is shown in degrees (°) for rotary axes and millimeters (mm) for linear axes. The figure shows a rotary axis.

<figure>
  <img src="../../../_assets/v2/scanning.png" alt="Sensor traces for the P1 and P2 moves during mastering">
  <figcaption>Fig 4.3.1-3. Mastering in progress</figcaption>
</figure>

- **Sensor traces:** The solid green line shows readings for `P2 → P1`. The dashed blue line shows readings for `P1 → P2`. A trace is displayed only for a direction that has been measured.

- **Position markers:** The center of the scale is the scan reference position. The vertical dashed line marks progress; after completion, the solid red vertical line marks the detected V-groove.

- **`V-groove midpoint from start`:** The difference between the scan reference and the detected position. It is not the current joint position or the encoder offset.

<figure>
  <img src="../../../_assets/v2/v-groove-completed-en.png" alt="Completed graph with a red vertical line and the angular value for the detected V-groove">
  <figcaption>Fig 4.3.1-4. V-groove detected</figcaption>
</figure>

When you reopen the plug-in, it loads the most recent saved scan for the selected axis, if one exists, and displays it as `Previous scan`.
