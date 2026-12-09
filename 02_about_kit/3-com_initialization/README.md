<h2 id="mastering-v1-controller-setup">2.3 Controller setup</h2>

Install the mastering plug-in, then open it from the `Application Parameters` menu on the teach pendant (TP).

#### 2.3.1 Installing the mastering plug-in <span id="mastering-v1-plugin-install"></span>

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

After installation, see the settings for your version: [3.1 Mastering plug-in settings (V1)](../../v1/settings.md?cont_model=${cont_model}#mastering-v1-plugin-settings) or [4.1 Mastering plug-in settings (V2)](../../v2/02_about_kit/3-com_initialization/README.md?cont_model=${cont_model}#mastering-v2-plugin-settings).
