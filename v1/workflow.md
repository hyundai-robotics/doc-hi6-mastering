<h2 id="mastering-v1-flow">3.2 Mastering workflow</h2>

1. Enter `Engineer mode` (`R` + `314`).
2. Align the axis visually for encoder offset correction.
3. Correct the encoder offset with the plug-in:
   1. Open the mastering plug-in.
   2. On the [standby screen](settings.md?cont_model=${cont_model}#mastering-v1-plugin-settings), enter the axis number and press `OK`.
   3. Reopen the mastering plug-in.
   4. Turn the motors on and press `1. Go to the enc offset`.
   5. Mount the sensor.
   6. Check that the sensor tip is near the V-groove.
   7. Press `2. Start mastering`.
   8. Press `OK` when mastering is complete.
   9. Remove the sensor.
   10. To master another axis, repeat from substep 1.
4. After mastering all axes, move to the updated corrected encoder zero:
   - Open `System` > `3: Robot Parameters` > `4: Encoder Offset` > `Robot Move`.
   - Press `Shift` + `OK`, then `OK`.
5. Verify the corrected encoder offset:
   - Check that `Corrected Encoder` matches `Encoder Offset (After)`.
   - Check that `Current Encoder` is `0x400000`.
