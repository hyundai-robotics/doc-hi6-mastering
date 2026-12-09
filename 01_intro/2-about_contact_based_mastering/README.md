<h2 id="mastering-v1-contact">1.2 Contact sensor-based robot mastering</h2>

The mastering kit uses a digital contact sensor to locate the mechanical zero of each axis more precisely.

#### 1.2.1 System requirements <span id="mastering-v1-system-environment"></span>

- **Robot** equipped with mastering blocks
- **${cont_model} robot controller** with the mastering plug-in installed
- **Mastering kit** with a contact sensor, communication module, and power adapter

#### 1.2.2 Operating conditions <span id="mastering-v1-conditions"></span>

- Set the robot to `Manual mode` and turn the motors on.
- Hold the enabling switch until the operation ends.

#### 1.2.3 How it works <span id="mastering-v1-summary"></span>

The contact sensor locates the center of the V-groove on each axis's mastering block. The plug-in updates the encoder offset to set that point as mechanical zero. See [Fig 1-1](../1-about_mastering/README.md?cont_model=${cont_model}#mastering-v1-about).
