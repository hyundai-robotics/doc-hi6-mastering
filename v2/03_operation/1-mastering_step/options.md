#### 4.3.1.5 Optional functions <span id="mastering-v2-options"></span>

##### Going to the encoder offset <span id="mastering-v2-offset-move"></span>

`1. Go to the enc offset` moves the selected axis to the mechanical zero defined by its current encoder offset. It does not search for the V-groove.

<figure>
  <img src="../../../_assets/v2/offset-done.png" alt="Selected axis at the existing encoder offset position">
  <figcaption>Fig 4.3.1-5. Encoder offset position reached</figcaption>
</figure>

The progress message shows whether the axis is moving to or has reached the offset position. `Moved` means the selected axis has reached the configured mechanical zero.

##### Verifying the corrected value manually <span id="mastering-v2-offset-check"></span>

To verify the corrected values after mastering all axes, first enter `Administrator mode` on the TP. Then go to `System` > `3: Robot Parameters` > `4: Encoder Offset` and check that `Corrected Encoder` matches the `Encoder Offset (After)` value on the mastering screen. At the corrected mechanical zero, `Current Encoder` displays `0x400000`.
