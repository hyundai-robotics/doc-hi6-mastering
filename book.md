
[__SOURCE](0-about-this-manual/README.md)
# About the Manual

[__SOURCE](0-about-this-manual/precautions.md)
# Precautions

{% include file="en/precautions.md" %}

[__SOURCE](0-about-this-manual/safety-notice.md)
# Safety Cautions

{% include file="en/safety-notice.md" %}

[__SOURCE](01_intro/README.md)
# 1. Introduction

This chapter introduces robot mastering and explains the method that uses a digital contact sensor.

For details on setting up and using the ${cont_model} robot controller, see the [TP630 Operation Manual](https://hrbook-hrc.web.app/#/view/doc-hi6-operation/en-tp630/README?cont_model=${cont_model}).

- [1.1 About Robot Mastering](1-about_mastering/README.md?cont_model=${cont_model})
- [1.2 Contact sensor-based robot mastering](2-about_contact_based_mastering/README.md?cont_model=${cont_model})
  - [1.2.1 System requirements](2-about_contact_based_mastering/system-requirements.md?cont_model=${cont_model})
  - [1.2.2 Operating conditions](2-about_contact_based_mastering/operating-conditions.md?cont_model=${cont_model})
  - [1.2.3 How it works](2-about_contact_based_mastering/how-it-works.md?cont_model=${cont_model})

[__SOURCE](01_intro/1-about_mastering/README.md)
<h2 id="mastering-v1-about">1.1 About Robot Mastering</h2>

<div style="width: 630px; line-height: 1.5; word-break: keep-all;">
  <ul style="margin: 0; padding-left: 20px;">
    <li>Mastering improves robot accuracy by compensating for the mechanical zero position of each axis.</li>
    <li>It must be performed when the mechanical zero is first defined or changes due to axis twisting, component replacement, or wear.</li>
    <li><strong>Mastering vs. Calibration</strong>
      <ul style="list-style-type: circle; padding-left: 20px;">
        <li>Mastering: Establishes the mechanical zero reference for coordinate calculations.</li>
        <li>Calibration: Corrects positional errors based on the established zero.</li>
        <li>Calibration must always follow mastering.</li>
      </ul>
    </li>
  </ul>

  <br>

  <div style="width: 630px; margin: 10px 0; background-color: #fcfcfc; padding: 5px 0;">
    This manual uses a <strong>digital contact sensor</strong> for mastering. The sensor, attached to each axis, detects the V-groove by moving within a range of <strong>-1.5° to +1.5°</strong> from the starting point. The detected V-groove position is then corrected to the mechanical origin.
  </div>
</div>

<br>

<figure style="text-align: left; width: 100%; margin: 0;">
  <img src="../../_assets/12_mastering_concept_eng.PNG" style="width: 630px; margin-left: 25px;" alt="Mastering Concept">
  
  <figcaption style="font-size: 0.9em; margin-left: 0px; white-space: nowrap;">
    Fig 1-1. a. Starting point(axis distortion status), b. V-groove detection during mastering
  </figcaption>
</figure>

[__SOURCE](01_intro/2-about_contact_based_mastering/README.md)
<h2 id="mastering-v1-contact">1.2 Contact sensor-based robot mastering</h2>

The mastering kit uses a digital contact sensor to locate the mechanical zero of each axis more precisely.

- [1.2.1 System requirements](system-requirements.md?cont_model=${cont_model})
- [1.2.2 Operating conditions](operating-conditions.md?cont_model=${cont_model})
- [1.2.3 How it works](how-it-works.md?cont_model=${cont_model})

[__SOURCE](01_intro/2-about_contact_based_mastering/system-requirements.md)
### 1.2.1 System requirements

- **Robot** equipped with mastering blocks
- **${cont_model} robot controller** with the mastering plug-in installed
- **Mastering kit** with a contact sensor, communication module, and power adapter

[__SOURCE](01_intro/2-about_contact_based_mastering/operating-conditions.md)
### 1.2.2 Operating conditions

- Set the robot to `Manual mode` and turn the motors on.
- Hold the enabling switch until the operation ends.

[__SOURCE](01_intro/2-about_contact_based_mastering/how-it-works.md)
### 1.2.3 How it works

The contact sensor locates the center of the V-groove on each axis's mastering block. The plug-in updates the encoder offset to set that point as mechanical zero. See [Fig 1-1](../1-about_mastering/README.md?cont_model=${cont_model}).

[__SOURCE](02_about_kit/README.md)
<h1 id="mastering-kit-setup">2. Mastering kit setup</h1>

This chapter lists the components of the contact-based mastering kit and explains how to set up the sensor and install the mastering plug-in.

- [2.1 Kit components](1-kit_description/README.md?cont_model=${cont_model})
  - [2.1.1 Contact sensor components](1-kit_description/components.md?cont_model=${cont_model})
  - [2.1.2 Contact sensor connections and specifications](1-kit_description/connections-and-specifications.md?cont_model=${cont_model})

- [2.2 Sensor setup and connection](2-kit_initialization/README.md?cont_model=${cont_model})
  - [2.2.1 Contact sensor initialization](2-kit_initialization/sensor-initialization.md?cont_model=${cont_model})
  - [2.2.2 Contact sensor communication settings](2-kit_initialization/communication-settings.md?cont_model=${cont_model})

- [2.3 Controller setup](3-com_initialization/README.md?cont_model=${cont_model})
  - [2.3.1 Installing the mastering plug-in](3-com_initialization/installation.md?cont_model=${cont_model})

[__SOURCE](02_about_kit/1-kit_description/README.md)
<h2 id="mastering-v1-kit-components">2.1 Kit components</h2>

- [2.1.1 Contact sensor components](components.md?cont_model=${cont_model})
- [2.1.2 Contact sensor connections and specifications](connections-and-specifications.md?cont_model=${cont_model})

[__SOURCE](02_about_kit/1-kit_description/components.md)
### 2.1.1 Contact sensor components

- **Sensor and communication module**
    <table style="margin-left: 0; border: none; border-collapse: collapse; width: 430px; table-layout: fixed;">
      <tr>
        <td style="width: 215px; border: none; vertical-align: bottom; padding: 0;">
          <img src="../../_assets/02_sensor.PNG" style="height: 180px;" alt="Contact sensor">
        </td>
        <td style="width: 215px; border: none; vertical-align: bottom; padding: 0;">
          <img src="../../_assets/03_communication_module.PNG" style="height: 180px;" alt="Communication module">
        </td>
      </tr>
      <tr style="white-space: nowrap; font-size: 0.9em;">
        <td style="border: none; padding-top: 5px;">
          Fig 2.1-1.&nbsp;&nbsp;a. Contact sensor
        </td>
        <td style="border: none; padding-top: 5px;">
          b. Communication module
        </td>
      </tr>
    </table>

- **Power adapter and Ethernet cable**
    <table style="margin-left: 0; border: none; border-collapse: collapse; width: 430px; table-layout: fixed;">
      <tr>
        <td style="width: 215px; border: none; vertical-align: bottom; padding: 0;">
          <img src="../../_assets/04_power_adapter.PNG" style="height: 180px;" alt="power adapter">
        </td>
        <td style="width: 215px; border: none; vertical-align: bottom; padding: 0;">
          <img src="../../_assets/05_lan_cable.PNG" style="height: 180;" alt="ethernet cable">
        </td>
      </tr>
      <tr style="white-space: nowrap; font-size: 0.9em;">
        <td style="border: none; padding-top: 5px;">
          Fig 2.1-2.&nbsp;&nbsp;a. Power adapter
        </td>
        <td style="border: none; padding-top: 5px;">
          b. ethernet cable
        </td>
      </tr>
    </table>

- **Software:** The package includes a mastering app and a controller setup program.

[__SOURCE](02_about_kit/1-kit_description/connections-and-specifications.md)
### 2.1.2 Contact sensor connections and specifications

- Connect the sensor as shown in [Fig 2.1-1(b)](components.md?cont_model=${cont_model}).
- The mastering kit has the interface specifications below.
    <div style="width: fit-content;">

    |feature|detail|
    |:----|:----|
    |`Sensor Type`| `Digital contact` |
    |`Protocol`| `Ethernet` (TCP/IP) |
    |`Cycle`| `5 msec` |

    </div>

<br>
<br>

[__SOURCE](02_about_kit/2-kit_initialization/README.md)
<h2 id="mastering-v1-sensor-setup">2.2 Sensor setup and connection</h2>

- [2.2.1 Contact sensor initialization](sensor-initialization.md?cont_model=${cont_model})
- [2.2.2 Contact sensor communication settings](communication-settings.md?cont_model=${cont_model})

[__SOURCE](02_about_kit/2-kit_initialization/sensor-initialization.md)
### 2.2.1 Contact sensor initialization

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

[__SOURCE](02_about_kit/2-kit_initialization/communication-settings.md)
### 2.2.2 Contact sensor communication settings

- Install the setup utility from the mastering software package on a separate, approved PC. Registration is required to use the utility.
- `IP Search` may not work on PCs subject to company security policies.
- Connect the PC to the communication module and use the utility to configure the IP address and port.
- After configuration, use an Ethernet cable to connect the [communication module shown in Fig 2.1-1(b)](../1-kit_description/components.md?cont_model=${cont_model}) to the ${cont_model} controller.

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

[__SOURCE](02_about_kit/3-com_initialization/README.md)
<h2 id="mastering-v1-controller-setup">2.3 Controller setup</h2>

Install the mastering plug-in, then open it from the `Application Parameters` menu on the teach pendant (TP).

- [2.3.1 Installing the mastering plug-in](installation.md?cont_model=${cont_model})

[__SOURCE](02_about_kit/3-com_initialization/installation.md)
### 2.3.1 Installing the mastering plug-in

See the App Installer manual for your controller model: [Hi6](https://hrbook-hrc.web.app/#/view/doc-hrc-installer/en/README?cont_model=Hi6) or [Hi7](https://hrbook-hrc.web.app/#/view/doc-hrc-installer/en/README?cont_model=Hi7). The steps below use Hi6 as an example.

**Prepare the installation USB drive**

1. Extract `hrc_installer.zip` to the root of the USB drive.
2. Copy the `mastering` folder to `hi6/apps/Install_Apps/` on the USB drive, alongside `hrc_installer.cfg`.
3. Add `rcopy $(AppDir)/mastering $(RemoteAppsDir)` to `hrc_installer.cfg`.

**Install from the TP**

1. Connect the USB drive to the TP.
2. Open `Home` > `Service` > `10: App` and select `USB` under `Location`.
3. Select `Install_Apps`, press `F4: Run`, then press `START` on the installer screen.
4. Check that the installation log shows `PASS` and `NG=0`. Select `Exit` and reboot the controller.

After installation, see the settings for your version: [3.1 Mastering plug-in settings (V1)](../../v1/settings.md?cont_model=${cont_model}) or [4.1 Mastering plug-in settings (V2)](../../v2/02_about_kit/3-com_initialization/README.md?cont_model=${cont_model}).

[__SOURCE](v1/README.md)
<h1 id="mastering-v1">3. Mastering V1</h1>

This chapter covers the original mastering plug-in. Use the table of contents to find the screen settings and operating procedures.

[__SOURCE](v1/settings.md)
<h2 id="mastering-v1-plugin-settings">3.1 Mastering plug-in settings</h2>

On the TP, open `Home` > `System` > `4: Application Parameters` > `Mastering`.

<figure>
  <img src="../_assets/10_mastering_app_eng.PNG" style="height: 300px;" alt="Mastering in the Application Parameters menu">
  <figcaption>Fig 3.1-1. Mastering app</figcaption>
</figure>

If the mastering app does not appear in the application list, reboot only the TP.

**Save the IP address and port**

1. Enter the IP address and port configured in [2.2 Sensor setup and connection](../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}), and enter the axis number as shown in [Fig 3.1-2](standby-screen.md?cont_model=${cont_model}).
2. Press `Shift` + `OK` to save the settings to the controller.

[__SOURCE](v1/standby-screen.md)
### Mastering standby screen

<figure>
  <img src="../_assets/11_standbymode_eng.PNG" style="height: 300px;" alt="Mastering standby screen">
  <figcaption>Fig 3.1-2. Mastering standby screen</figcaption>
</figure>

- `IP Address`: Enter the mastering kit IP address.
- `Port Number`: Enter the mastering kit port.
- `Joint Number`: Enter the number of the axis to master.
- `Mastering Status`: Shows the progress of the operation.
- `Encoder Offset (Before / After)`: Shows the selected axis's encoder offset in bits before and after mastering.

See [3.1 Mastering plug-in settings](settings.md?cont_model=${cont_model}) for how to save the settings.

[__SOURCE](v1/workflow.md)
<h2 id="mastering-v1-flow">3.2 Mastering workflow</h2>

1. Enter `Engineer mode` (`R` + `314`).
2. Align the axis visually for encoder offset correction.
3. Correct the encoder offset with the plug-in:
   1. Open the mastering plug-in.
   2. On the [standby screen](standby-screen.md?cont_model=${cont_model}), enter the axis number and press `OK`.
   3. Reopen the mastering plug-in.
   4. Turn the motors on and press `1. Go to the enc offset`.
   5. Mount the sensor.
   6. Check that the sensor tip is near the V-groove.
   7. Press `2. Start mastering`.
   8. Press `OK` when mastering is complete.
   9. Remove the sensor.
   10. To master another axis, repeat from substep 1.
4. After mastering all axes, move to the updated corrected encoder zero:
   - Open `System` > `3: Robot parameter` > `4: Encoder offset` > `Moving`.
   - Press `Shift` + `OK`, then `OK`.
5. Verify the corrected encoder offset:
   - Check that `Corrected encoder` matches `Encoder Offset (After)`.
   - Check that `Current encoder` is `0x400000`.

[__SOURCE](03_operation/README.md)
<h2 id="mastering-v1-operations">3.3 Performing mastering</h2>

This section describes the V1 mastering procedure, error codes, and troubleshooting.

- [3.3.1 Operating conditions and procedure](1-mastering_step/README.md?cont_model=${cont_model})
  - [3.3.1.1 Environment](1-mastering_step/environment.md?cont_model=${cont_model})
  - [3.3.1.2 Procedure summary](1-mastering_step/procedure-summary.md?cont_model=${cont_model})
  - [3.3.1.3 Detailed procedure](1-mastering_step/detailed-procedure.md?cont_model=${cont_model})
  - [3.3.1.4 Status bar log](1-mastering_step/status-bar-log.md?cont_model=${cont_model})
  - [3.3.1.5 Results](1-mastering_step/results.md?cont_model=${cont_model})
  - [3.3.1.6 Reference](1-mastering_step/reference.md?cont_model=${cont_model})

- [3.3.2 Error codes](2-error/README.md?cont_model=${cont_model})
  - [3.3.2.1 Example error screens](2-error/example-screens.md?cont_model=${cont_model})
  - [3.3.2.2 Error summary](2-error/error-summary.md?cont_model=${cont_model})

[__SOURCE](03_operation/1-mastering_step/README.md)
### 3.3.1 Operating conditions and procedure <span id="mastering-v1-operation"></span>

- [3.3.1.1 Environment](environment.md?cont_model=${cont_model})
- [3.3.1.2 Procedure summary](procedure-summary.md?cont_model=${cont_model})
- [3.3.1.3 Detailed procedure](detailed-procedure.md?cont_model=${cont_model})
- [3.3.1.4 Status bar log](status-bar-log.md?cont_model=${cont_model})
- [3.3.1.5 Results](results.md?cont_model=${cont_model})
- [3.3.1.6 Reference](reference.md?cont_model=${cont_model})

[__SOURCE](03_operation/1-mastering_step/environment.md)
#### 3.3.1.1 Environment

{% hint style="warning" %}
**Before mastering, visually align the `V-groove` on the target axis and initialize its `encoder offset`. Skipping this step can damage the sensor tip or cause an `ERROR_VAL_THRESHOLD` error.**
{% endhint %}
- Perform mastering in manual mode with the motors on.
- Hold the enabling switch until the operation ends.
- Use `Engineer mode` (`R` + `314`) to check or correct encoder offsets.

<br>

[__SOURCE](03_operation/1-mastering_step/procedure-summary.md)
#### 3.3.1.2 Procedure summary

1. Enter `engineer mode`<br>
2. Encoder offset correction - by direct teaching<br>
3. Encoder offset correction - by using plugin<br>
    (1) Enter the mastering plugin.<br>
    (2) On the [standby screen](../../v1/standby-screen.md?cont_model=${cont_model}), enter the joint number > `OK`<br>
    (3) Re-entry into the mastering plug-in.<br>
    (4) Turn the motors on and click the `1. Go to the enc offset` button.<br>
    (5) Mount the sensor on the joint.<br>
    (6) Make sure the end of the sensor is near the `V-groove`.<br>
    (7) Click the `2. Start mastering` button.<br>
    (8) Click `OK` when finished.<br>
    (9) Please remove the sensor.<br>
    (10) If there are additional axes that need to be mastered, proceed again from (1).<br>
4. After mastering of all axes is completed, move to the updated encoder origin.
5. Check whether encoder offset is corrected after mastering.<br>

<br>

[__SOURCE](03_operation/1-mastering_step/detailed-procedure.md)
#### 3.3.1.3 Detailed procedure

1. Visually align the axes and correct the encoder offsets.<br>
    - Enter `Engineer mode` on the TP (`R` + `314`). Open `System` > `3: Robot parameter` > `4: Encoder offset` and select `Moving`.<br>
    - Check the alignment marks on all axes. If they are noticeably out of alignment, jog the affected axes until the marks align before resetting their encoder offsets.<br>
    - Initialize the encoder offsets on the same screen:<br>
        (1) When resetting individual joint:<br>
        → Select the corresponding joint’s `Corrected encoder` value > `Reset one` > `Shift + OK` > `OK`<br>
        (2) When resetting all joint:<br>
        → Click `Reset all` > `Shift + OK` > `OK`<br>

2. Encoder offset correction - by using plugin<br>
    (1) After completing the steps in 1, enter the mastering plugin<br>
        &rightarrow; `TP` > `system` > `4: Application parameter` > `Mastering`<br>
    (2) Enter the joint number in `Joint Number` and press `OK`.<br>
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
    (6) Check that the sensor tip is near the V-groove.<br>
        &rightarrow; If the tip is not near the V-groove, remove the sensor and repeat the visual alignment and offset initialization in step 1.<br>
    (7) Press `2. Start mastering`.<br>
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

[__SOURCE](03_operation/1-mastering_step/status-bar-log.md)
#### 3.3.1.4 Status bar log

<div style="width:fit-content;">

|Order|Mastering status|Contents|
|:---:|:---:|:---|
|(1)|Standby|Initial image when entering the mastering app.|
|(2)|go to the offset pose...|The state when '`1.Go to the enc offset`' button is pressed.|
|(3)|reached the offset pose.|Complete message after '`1.Go to the enc offset`' operation.|
|(4)|Start mastering.|The first state of '`2.Start mastering`' button is pressed.|
|(5)|move to P1.|The state of moving to p1 direction after '`2.Start mastering`' button is pressed.|
|(6)|move to P2.|The state of moving to p2 direction after '`2.Start mastering`' button is pressed.|
|(7)|apply corrected enc offset.|The state of moving to the modified origin after mastering is completed.|
|(8)|mastering end.|The state of mastering is finished.|

</div>

<br>

[__SOURCE](03_operation/1-mastering_step/results.md)
#### 3.3.1.5 Results

- The encoder offset value is displayed on the `Encoder Offset(Before/After)` by the unit of `bit(hexa)`.
  - `Left block` : `Pre`-encoder offset value `before mastering`.<br>
  - `Right block` : `Post`-encoder offset value `after mastering`.<br>
    <div style="width: 630px;">
      <table style="margin-left: 0; border: none; border-collapse: collapse; width: 500px; table-layout: fixed;">
        <tr>
          <td style="border: none; padding: 0;">
            <img src="../../_assets/13_standby_eng.png" style="width: 100%; height: auto; display: block;" alt="Standby mode">
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 8px 0 20px 0; font-size: 0.9em;">
            Fig 3.3.1-2. a. Standby mode image
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 0;">
            <img src="../../_assets/14_mastering_end_eng.png" style="width: 100%; height: auto; display: block;" alt="Mastering complete">
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 8px 0 10px 0; font-size: 0.9em;">
            Fig 3.3.1-2. b. Mastering complete image
          </td>
        </tr>
      </table>
    </div>

[__SOURCE](03_operation/1-mastering_step/reference.md)
#### 3.3.1.6 Reference

- The reason of using `bit` for display encoder offset values.
  - It is intuitive to display angle differences when comparing mastery results, however changes of smaller than 0.01 cannot be assessed.
  - The current mastering process shifts the origin by between -1.5 and 1.5 degrees.
  - It is more accurate to display the encoder value in bit units in order to convey these minute variances.

[__SOURCE](03_operation/2-error/README.md)
### 3.3.2 Error codes <span id="mastering-v1-errors"></span>

- [3.3.2.1 Example error screens](example-screens.md?cont_model=${cont_model})
- [3.3.2.2 Error summary](error-summary.md?cont_model=${cont_model})

[__SOURCE](03_operation/2-error/example-screens.md)
#### 3.3.2.1 Example error screens

- If an error occurs during mastering operation, an error code is output in 'Mastering Progress Status'.
- ex) `ERROR_TCP_CONNECT`, `ERROR_MOTOR_ON_CHK`
    <div style="width: 630px;">
      <table style="margin-left: 0; border: none; border-collapse: collapse; width: 500px; table-layout: fixed;">
        <tr>
          <td style="border: none; padding: 0;">
            <img src="../../_assets/15_err_motor_on_eng.png" style="width: 100%; height: auto; display: block;" alt="Error: Motor ON">
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 8px 0 25px 0; font-size: 0.9em; line-height: 1.4;">
            Fig 3.3.2-1. a. Error: Motor must be ON for mastering.
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 0;">
            <img src="../../_assets/16_err_tcp_connect_eng.png" style="width: 100%; height: auto; display: block;" alt="Error: TCP Connection">
          </td>
        </tr>
        <tr>
          <td style="border: none; padding: 8px 0 10px 0; font-size: 0.9em; line-height: 1.4;">
            Fig 3.3.2-1. b. Error: TCP connection failed with the sensor.
          </td>
        </tr>
      </table>
    </div>

<br>

[__SOURCE](03_operation/2-error/error-summary.md)
#### 3.3.2.2 Error summary

This is a list of errors that can occur while performing mastering operations.<br>

<div style="width: fit-content;">

|Error Code|Contents|Todo List|
|:---|:---|:---|
|`ERROR_MOTOR_ON_CHK`|Try mastering with the motor off.|Perform mastering with the motor on.|
|`ERROR_MOTOR_OFF_CHK`|Motor off detection when performing mastering.|When performing mastering, do not release the Enable SW until the function ends. Return to the initial position and re-execute mastering.|
|`ERROR_VAL_THRESHOLD`|`V-groove` was not detected during mastering.|V-home was not detected. After clicking button 1, place the sensor near the `V-groove` and resume mastering.|
|`ERROR_NO_SENSOR_VALS`|There is no sensor data recorded.|Return to the initial position and re-execute mastering. If repeated problems occur, check the plug-in APP software.|
|`ERROR_NO_ENC_VALS`|There is no encoder data recorded.|Return to the initial position and re-execute mastering. If repeated problems occur, check the plug-in APP software.|
|`ERROR_TCP_RES_FAIL`| TCP/IP communication response fail. | Check the connection status and setting environment of the contact sensor. |
|`ERROR_TCP_RES_NULL`| TCP/IP communication response null. | Check the connection status and setting environment of the contact sensor. |
|`ERROR_TCP_CONNECT` | TCP/IP communication connection fail. | Check the connection status and setting environment of the contact sensor. |
|`ERROR_PLAYBACK` | Playback Error. | Please restart the controller. |

</div>

[__SOURCE](v2/README.md)
<h1 id="mastering-v2">4. Mastering V2</h1>

This chapter covers the V2 contact sensor-based mastering plug-in: connecting the sensor, selecting an axis, viewing live and previous scans, and handling sensor anomalies.

Mastering V2 is supported from controller software version `70.06-00`.

The V2 screenshots were captured in the English interface of the Hi6 simulator.

[__SOURCE](v2/02_about_kit/3-com_initialization/README.md)
<h2 id="mastering-v2-plugin-settings">4.1 Mastering plug-in settings</h2>

After you install the plug-in, open `Home` > `System` > `4: Application parameter` > `Mastering` on the TP. The Mastering menu number depends on which applications are installed.

<figure>
  <img src="../../../_assets/v2/menu-en.png" alt="Mastering in the Application Parameters menu">
  <figcaption>Fig 4.1-1. Mastering in the Application Parameters menu</figcaption>
</figure>

<figure>
  <img src="../../../_assets/v2/standby.png" alt="Mastering standby screen with the sensor disconnected and no saved scan for the selected axis">
  <figcaption>Fig 4.1-2. Mastering standby screen</figcaption>
</figure>

| Field | Description |
|:---|:---|
| IP address / Port | Enter the kit IP address and port configured in [2.2 Sensor setup and connection](../../../02_about_kit/2-kit_initialization/README.md?cont_model=${cont_model}). |
| Sensor value | After connection, shows the last sensor reading and communication timing. |
| Axis number | Shows which axis is selected for mastering. |
| Progress | Shows standby, movement, or mastering progress and any relevant messages. |
| Encoder offset (Before / After) | Shows the selected axis's encoder offset before and after mastering. |

Press `OK` at the bottom of the TP screen to save the settings and close the screen. If the settings cannot be saved, a message appears and the screen stays open.

[__SOURCE](v2/02_about_kit/3-com_initialization/connection.md)
### 4.1.1 Connecting the sensor and selecting an axis <span id="mastering-v2-sensor-connection"></span>

Enter the IP address and port, then press `Connect`.

<figure>
  <img src="../../../_assets/v2/connected.png" alt="Connected sensor showing a sensor value and the Disconnect button">
  <figcaption>Fig 4.1-3. Sensor connected</figcaption>
</figure>

- **`Connect`:** Connects to the mastering kit at the specified IP address and port. Wait for the current connection attempt to finish before trying again. Check that a `Sensor value` appears. The timing indicators show the time since the last reading, the request cycle, and the reply time.

- **`Disconnect`:** Ends communication with the sensor. Disconnect before changing the IP address or port.

- **`◀` / `▶`:** Selects the previous or next axis. The screen shows the selected axis number, encoder offset, and previous scan, if one is saved. You cannot change axes during an operation.

- **Keypad:** Press Shift <img src="../../../_assets/v2/tp630-key-shift.png" alt="" style="height: 1.35em; vertical-align: middle;"> + an arrow key <img src="../../../_assets/v2/tp630-key-direction.png" alt="" style="height: 1.6em; vertical-align: middle;"> to move the focus. Press Enter <img src="../../../_assets/v2/tp630-key-enter.png" alt="" style="height: 1.35em; vertical-align: middle;"> to activate the focused button.

<figure>
  <img src="../../../_assets/v2/keypad-disconnect-focus.png" alt="Disconnect button outlined in yellow after selection with the keypad">
  <figcaption>Fig 4.1-4. Disconnect button selected with the keypad</figcaption>
</figure>

If the connection fails or drops, `Connection lost` appears in the sensor value field. Check kit power, the cable, the IP address, and the port, then press **`Reconnect`**.

<figure>
  <img src="../../../_assets/v2/connection-error.png" alt="Sensor connection failure with the Reconnect button visible">
  <figcaption>Fig 4.1-5. Sensor connection failure</figcaption>
</figure>

> The IP address and port in the figures are examples. Use the values configured on your kit.

{% hint style="info" %}
Closing the mastering screen with `OK` automatically disconnects the sensor.
{% endhint %}

[__SOURCE](v2/01_intro/README.md)
<h2 id="mastering-v2-workflow">4.2 Mastering workflow</h2>

Before you start, follow [1.2.1 System requirements](../../01_intro/2-about_contact_based_mastering/system-requirements.md?cont_model=${cont_model}) and [2. Mastering kit setup](../../02_about_kit/README.md?cont_model=${cont_model}).

{% hint style="warning" %}
**Perform mastering in manual mode with the motors on. Hold the enabling switch until the operation ends.**
{% endhint %}

| Step | Task | What to do |
| :---: | :--- | :--- |
| 1 | **Select the axis** | On the teach pendant (TP), open `Home` > `System` > `4: Application parameter` > `Mastering` and select the axis with `◀` or `▶`. |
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

[__SOURCE](v2/03_operation/README.md)
<h2 id="mastering-v2-operations">4.3 Performing mastering</h2>

This section covers the procedure for contact sensor-based mastering and what to check if a message or error appears.

- [4.3.1 Operating conditions and procedure](1-mastering_step/README.md?cont_model=${cont_model})
  - [4.3.1.1 Setup](1-mastering_step/setup.md?cont_model=${cont_model})
  - [4.3.1.2 Starting mastering and monitoring progress](1-mastering_step/starting-and-progress.md?cont_model=${cont_model})
  - [4.3.1.3 Verifying completion](1-mastering_step/completion.md?cont_model=${cont_model})
  - [4.3.1.4 Graph](1-mastering_step/scan.md?cont_model=${cont_model})
  - [4.3.1.5 Optional functions](1-mastering_step/options.md?cont_model=${cont_model})
    - [Going to the encoder offset](1-mastering_step/encoder-offset-move.md?cont_model=${cont_model})
    - [Verifying the corrected value manually](1-mastering_step/verify-corrected-value.md?cont_model=${cont_model})

- [4.3.2 Errors and troubleshooting](2-error/README.md?cont_model=${cont_model})
  - [4.3.2.1 Example messages](2-error/example-messages.md?cont_model=${cont_model})
  - [4.3.2.2 Troubleshooting](2-error/troubleshooting.md?cont_model=${cont_model})
  - [4.3.2.3 Sensor anomaly detection and graph inspection](2-error/sensor-anomaly.md?cont_model=${cont_model})

[__SOURCE](v2/03_operation/1-mastering_step/README.md)
### 4.3.1 Operating conditions and procedure <span id="mastering-v2-operation"></span>

Once the sensor is connected, master the selected axis.

- [4.3.1.1 Setup](setup.md?cont_model=${cont_model})
- [4.3.1.2 Starting mastering and monitoring progress](starting-and-progress.md?cont_model=${cont_model})
- [4.3.1.3 Verifying completion](completion.md?cont_model=${cont_model})

[__SOURCE](v2/03_operation/1-mastering_step/setup.md)
#### 4.3.1.1 Setup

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

[__SOURCE](v2/03_operation/1-mastering_step/starting-and-progress.md)
#### 4.3.1.2 Starting mastering and monitoring progress

After aligning the V-groove and checking the sensor position, press `2. Start mastering`.

[__SOURCE](v2/03_operation/1-mastering_step/completion.md)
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

[__SOURCE](v2/03_operation/1-mastering_step/scan.md)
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

[__SOURCE](v2/03_operation/1-mastering_step/options.md)
#### 4.3.1.5 Optional functions <span id="mastering-v2-options"></span>

- [Going to the encoder offset](encoder-offset-move.md?cont_model=${cont_model})
- [Verifying the corrected value manually](verify-corrected-value.md?cont_model=${cont_model})

[__SOURCE](v2/03_operation/1-mastering_step/encoder-offset-move.md)
##### Going to the encoder offset

`1. Go to the enc offset` moves the selected axis to the mechanical zero defined by its current encoder offset. It does not search for the V-groove.

<figure>
  <img src="../../../_assets/v2/offset-done-en.png" alt="Selected axis at the existing encoder offset position">
  <figcaption>Fig 4.3.1-5. Encoder offset position reached</figcaption>
</figure>

The progress message shows whether the axis is moving to or has reached the offset position. `Moved` means the selected axis has reached the configured mechanical zero.

[__SOURCE](v2/03_operation/1-mastering_step/verify-corrected-value.md)
##### Verifying the corrected value manually

To verify the corrected values after mastering all axes, first enter `Administrator mode` on the TP. Then go to `System` > `3: Robot parameter` > `4: Encoder offset` and check that `Corrected encoder` matches the `Encoder Offset (After)` value on the mastering screen. At the corrected mechanical zero, `Current encoder` displays `0x400000`.

[__SOURCE](v2/03_operation/2-error/README.md)
### 4.3.2 Errors and troubleshooting <span id="mastering-v2-errors"></span>

- [4.3.2.1 Example messages](example-messages.md?cont_model=${cont_model})
- [4.3.2.2 Troubleshooting](troubleshooting.md?cont_model=${cont_model})

[__SOURCE](v2/03_operation/2-error/example-messages.md)
#### 4.3.2.1 Example messages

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

[__SOURCE](v2/03_operation/2-error/troubleshooting.md)
#### 4.3.2.2 Troubleshooting

| On-screen condition | What to check |
|:---|:---|
| Cannot connect to the sensor | Check kit power, the Ethernet cable, the IP address, and the port. |
| V-groove not found | Check that the sensor tip is near the V-groove. Mastering cannot correct the offset if the V-groove is outside the scan range. |
| Offset save cannot be verified | Press `Recheck save`. Continue only after `Saved` appears. |
| Controller status cannot be read | Check communication between the TP and the controller. |

For the legacy error codes, see [3.3.2 Error codes](../../../03_operation/2-error/README.md?cont_model=${cont_model}). If a sensor anomaly message appears, see [4.3.2.3 Sensor anomaly detection and graph inspection](sensor-anomaly.md?cont_model=${cont_model}).

[__SOURCE](v2/03_operation/2-error/sensor-anomaly.md)
#### 4.3.2.3 Sensor anomaly detection and graph inspection <span id="mastering-v2-sensor-anomaly"></span>

If any sensor reading falls below `3000` during mastering, the plug-in detects an anomaly, stops the operation, and displays a message. The reading can fall below this threshold if the sensor tip moves off the mastering block.

{% hint style="info" %}
The `3000` threshold assumes that the sensor has been initialized. Complete [2.2.1 Contact sensor initialization](../../../02_about_kit/2-kit_initialization/sensor-initialization.md?cont_model=${cont_model}) before performing mastering.
{% endhint %}

<figure>
  <img src="../../../_assets/v2/trip-confirmed.png" alt="Sensor anomaly message with Disconnect and View graph buttons">
  <figcaption>Fig 4.3.2-3. Sensor anomaly screen after the robot has stopped</figcaption>
</figure>

{% hint style="warning" %}
**Risk of sensor damage: Do not move the robot. Wait until it has stopped completely, then inspect the sensor and the block.**
{% endhint %}

- **`Disconnect`:** Ends communication with the sensor after the robot has stopped, if the sensor is still connected. It does not physically remove the sensor.

- **`View graph`:** Opens the graph after the robot has stopped. It shows the reading immediately before the anomaly, the triggering reading, and the anomaly position if available. It does not move the robot or restart mastering.

<figure>
  <img src="../../../_assets/v2/trip-graph.png" alt="Graph showing the previous and triggering readings and the anomaly position">
  <figcaption>Fig 4.3.2-4. Screen after selecting View graph</figcaption>
</figure>

- On the keypad, use `Shift + an arrow key` to select an available button, then press `Enter`.

- When you reopen the plug-in, a saved interruption is marked `Interrupted scan`. The graph shows only the part of the scan that was measured.

<figure>
  <img src="../../../_assets/v2/interrupted.png" alt="Restored interrupted scan and previous sensor anomaly record after reopening the plug-in">
  <figcaption>Fig 4.3.2-5. Reopening the plug-in after a sensor anomaly</figcaption>
</figure>
