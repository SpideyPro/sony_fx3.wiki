# Sony FX3 Setup Guide

## Table of Contents
* [Assumptions](#assumptions)
* [General Notes](#general-notes-about-the-wonderstick-fx3)
* [“Jesus Settings” — AKA Double Check These Settings!](#jesus-settings--aka-double-check-these-settings)
    * [RAW Settings](#raw-settings)
    * [4K Non-RAW Settings](#4k-non-raw-settings)
* [Changing “Usual” Settings](#changing-Usual-settings)
* [Base Settings for RAW or 4K External Output](#base-settings-for-raw-or-4k-external-output)
    * [RAW External Recording Menu Settings to Check](#raw-external-recording-menu-settings-to-check)
    * [4K External Recording Menu Settings to Check](#4k-external-recording-menu-settings-to-check)
* [Networking and Camera Control Settings](#networking-and-camera-control-settings)
    * [General Network Settings](#general-network-settings)
    * [Connecting To The Camera](#connecting-to-the-camera)
* [Atomos Settings](#atomos-settings)


## Assumptions
* Project frame rate of 23.98
* Intending to record 4K RAW 16-bit
    * Alternate settings detailed to record 4K non-RAW 10-bit externally

## General Notes About The Wonderstick FX3
* Default settings located on a dedicated SD card
    * 2398_RAW - camera defaults for external 23.98FPS RAW recording
    * 2398EXT4 - camera defaults for external 4K 23.98FPS non-raw recording
* The default settings disable all button not the camera except for the front, top and shutter buttons to be used as a record trigger
* RAW Output is 4K 16-bit
    * ProRes RAW compresses to 12-bit
* 4K Output is 4K 10-bit


## “Jesus Settings” — AKA Double Check These Settings!
### RAW Settings

<details>
<summary>
When recording RAW, the RAW settings output dictates the frame rate that is being transmitted!
</summary>

* Setup
    * External Output
        * HDMI Output Settings
            * RAW Output Setting
                * **23.98**
<details>
<summary>
Screenshot Sony FX3 4K Output Setting HDMI Only
</summary>

![Sony FX3 RAW Output Setting](https://github.com/SpideyPro/sony_fx3/blob/0b0fff40757aac110ee440944ab849ebb15cee6a/images/SonyFX3_RAW_Output_Setting.jpeg)
</details>
</details>

### 4K Non-RAW Settings
<details>
<summary>
The same is true for 4K output via HDMI.
</summary>

* Setup
    * External Output
        * HDMI Output Settings
            * Rec. Media dur HDMI Output
                * **Off**
            * 4K Output Set. (HDMI Only)
                * **23.98p 10-bit**
            * RAW Output
                * **Off**
<details>
<summary>
Screenshot Sony FX3 4K Output Setting HDMI Only]
</summary>

![Sony FX3 4K Output Setting HDMI Only](https://github.com/SpideyPro/sony_fx3/blob/28f8fd22e3bb8e3a50af71690ffe46acbecda256/images/SonyFX3_4K_Output_Set_HDMI_Only.jpeg)
</details>
</details>

### Changing “Usual” Settings
To change normal settings (shutter, white balance), press the MENU button on the back of the camera, go to MAIN1 and MAIN2 for access to “normal” settings.

<details>
<summary>
Main 1 Menu
</summary>

![Sony FX3 Main 1 Menu](https://github.com/SpideyPro/sony_fx3/blob/718d257a398dfb9128c247c26ca7ae450f0ad0a5/images/SonyFX3_Main1.jpeg)
</details>

<details>
<summary>
Main 2 Menu
</summary>

![Sony FX3 Main 2 Menu](https://github.com/SpideyPro/sony_fx3/blob/718d257a398dfb9128c247c26ca7ae450f0ad0a5/images/SonyFX3_Main2.jpeg)
</details>

In MY MENU, you’ll find menus with shortcuts to some other settings.
The MY MENUs are structured as:

| Menu | Function | Description |
| --- | --- | --- | 
| My Menu 1 | Format | Format media
| | Recover Image DB | Recover the image database if needed
| My Menu 2 | HDMI Output Settings | Opens HDMI output settings
| | S&Q Settings | Off speed settings (base rate and sensor rate)
| | Select LUT | Select a LUT for display
| | Manage LUTs | Import LUTs
| | Pixel Mapping | Dead pixel mapping
| | Sensor Cleaning | Clean the sensor
| My Menu 3 | File/Folder Settings | Folder naming settings
| | File Settings | File naming settings
| | Time Code Format | 
| | Time Code Preset | Set the timecode time
| | Time Code Run | Free or Rec Run
| | Time Code Make | Preset or Regen
| My Menu 4 | Save/Load Settings | Save/Load settings from card
| My Menu 5 | Marker Display | Display markers
| | Aspect Marker | Aspect ratio
| | Center Marker | Center mark
| | Safety Zone | Safety
| My Menu 6 | Wi-Fi Connect | Enable/disable Wi-Fi
| | PC Remote Function | 
| | Access Point Set. | Select
| | Access Authen. Info | User/Pass to connect to camera
| | Bluetooth Function | Enable/disable bluetooth
| | Bluetooth Rmt Ctrl | Enable/disable bluetooth remote control


## Base Settings for RAW or 4K External Output
### RAW External Recording Menu Settings to Check
<details>
<summary>
RAW Output Settings List
</summary>

* Shooting
    * Image Quality/Record
        * File Format
            * **XAVC S-I 4K**
        * Movie Settings
            * Rec Frame Rate
                * **23.98**
        * Log Shooting Setting
            * Log Shooting
                * **Cine EI**
            * Color Gamut
                * **S-Gamut3.Cine/S-Log3**
    * Media
        * Video Recording Media (2nd line)
            * **Slot 1**
        * Auto Switch Media
            * **Off**
    * File
        * Write Serial Number
            * **Off**
        * File Settings
            * File Name Format
                * **Cam ID + Reel#**
            * Cam ID + Reel# Settings
                * Camera ID
                    * _**A**_
                * Reel Number
                    * _**001**_
    * TC/UB
        * Time Code Run
            * **Free Run**
        * Time Code Make
            * **Preset**
* Setup
    * External Output
        * HDMI Output Settings
            * Rec. Media dur HDMI Output
                * **On**
            * RAW Output
                * **On**
            * RAW Output Setting
                * **23.98**
            * Time Code Output
                * **On**
            * REC Control
                * **On**
        * CTRL FOR HDMI
            * **On**
</details>

### 4K External Recording Menu Settings to Check
<details>
<summary>
4K Output Settings List
</summary>

* Shooting
    * TC/UB
        * Time Code Run
            * **Free Run**
        * Time Code Make
            * **Preset**
* Setup
    * External Output
        * HDMI Output Settings
            * Rec. Media dur HDMI Output
                * **Off**
            * 4K Output Set. (HDMI Only)
                * **23.98p 10-bit**
            * RAW Output
                * **Off**
            * RAW Output Setting
                * **23.98p**
            * Time Code Output
                * **On**
            * REC Control
                * **On**
        * CTRL FOR HDMI
            * **On**
</details>

## Networking and Camera Control Settings
You can connect to the Sony FX3 via WiFi for general camera control and settings.

Bluetooth is used only to create and setup a direct WiFi connection.

**Only one device can be connected and controlling the camera at a time!**
Multiple connections is not supported. Therefore, coordinate who will be responsible for camera control.

With that said, in general it's most convenient to join the camera to a WiFi network.
This allows for the camera and controlling device to come in and out of a WiFi network as well as simplifies handing off control to someone else as it's a matter of a previous controller disconnecting from the camera.

Regardless, in order to utilize camera control, you'll need to download and install Sony's [Monitor & Control](https://creatorscloud.sony.net/catalog/en-us/monitorcontrol/index.html?s_tc_caqr=from_web_help) app for [iOS](https://itunes.apple.com/us/app/id1643900558?mt=8)/[Android](https://play.google.com/store/apps/details?id=jp.co.sony.playmemoriesmobile.proremote)

### General Network Settings
To cover the bases, set the following network settings to setup the camera for network connections
<details>
<summary>
Network Settings List
</summary>

* Network
    * {Phone} Cnct./PC Remote
        * PC Remote Function
            * PC Remote
                * **On**
    * Wi-Fi
        * Wi-Fi Connect
            * **On**
        * Access Point Set.
            * **Browse for your desired network**
        * Wi-Fi Frequency Band
            * **5GHz**
    * Bluetooth
        * Bluetooth Function
            * **On**
        * Access Point Set.
            * **Browse for your desired network**
    * Network Option
        * Airplane Mode
            * **Off**
        * Access Authen. Settings
            * **On**
        * Access Authen. Info
            * User
            * Pass
</details>

Setting up and notating the **Access Authen. Settings** will allow connections to the camera without having to approve a connection on the camera.

### Connecting To The Camera
The two methods to connect wirelessly for camera control in order of preference are:
<details>
<summary>
WiFi Network
</summary>

1. Install Sony's [Monitor & Control](https://creatorscloud.sony.net/catalog/en-us/monitorcontrol/index.html?s_tc_caqr=from_web_help) app for [iOS](https://itunes.apple.com/us/app/id1643900558?mt=8)/[Android](https://play.google.com/store/apps/details?id=jp.co.sony.playmemoriesmobile.proremote)
2. Open [Monitor & Control](https://creatorscloud.sony.net/catalog/en-us/monitorcontrol/index.html?s_tc_caqr=from_web_help)
   - Select **Bluetooth pairing (Wi-Fi)** as the connection method
   - Once the camera is discovered, select **Connect**
     - On the camera, select to allow the connection
</details>

<details>
<summary>
WiFi Direct Connection via Bluetooth Setup
</summary>

1. Install Sony's [Monitor & Control](https://creatorscloud.sony.net/catalog/en-us/monitorcontrol/index.html?s_tc_caqr=from_web_help) app for [iOS](https://itunes.apple.com/us/app/id1643900558?mt=8)/[Android](https://play.google.com/store/apps/details?id=jp.co.sony.playmemoriesmobile.proremote)
2. Set the WiFi network the camera should connect to
3. Upon successful connection, setup [Monitor & Control](https://creatorscloud.sony.net/catalog/en-us/monitorcontrol/index.html?s_tc_caqr=from_web_help)
   - Select **Wi-FI** as the connection method
   - Once the camera is discovered, select **Connect**
     - Enter the username and password per the **Access Authen. Info** settings on the camera
</details>

### Atomos Settings
The following settings will get your Atomos recorder setup for recording and triggering with the camera.

These settings are specific to the Sony FX3. They can be used as a guide for other cameras.

The Atomos unfortunately won’t match the clip name to the camera.

However, you can set  the File settings such that you have placeholders you can use to rename files before downloading.
I’d suggest using the following;
* Unit name = camera designator
* Scene = reel number

The base Atomos settings set you up for RAW recording. If you feed a 4K non-RAW signal to the Atomos, you’ll only need to change the recording codec.

<details>
<summary>
Base Atomos Settings
</summary>

* Input
    * Source
        * Input
            * HDMI
    * Trigger
        * Source
            * HDMI
    * Camera Ourput
        * Log/HDR
            * Enabled
        * Camera
            * Sony
        * Gamma
            * S-Log3
        * Gamut
            * S-Gamt3.Cine
<details>
<summary>
Screenshot Atomos Input Settings
</summary>

![Atomos Input Settings](https://github.com/SpideyPro/sony_fx3/blob/66f1c493ad31199e30523bc03db29ffec660bffc/images/Atomos_Settings_Input.jpeg)
</details>

* Output
    * Video Out
        * SDI 3G Type
            * Auto
    * Output Options
        * 4K To 2K Output
            * On
        * DCI Crop
            * Off
        * SDI Compatibility Mode
            * Enabled
<details>
<summary>
Screenshot Atomos Output Settings
</summary>

![Atomos Output Settings](https://github.com/SpideyPro/sony_fx3/blob/66f1c493ad31199e30523bc03db29ffec660bffc/images/Atomos_Settings_Output.jpeg)
</details>

* Record
    * Record Format
        * 4.2Kp23.98
    * Codec
        * Codec Format
            * ProRes RAW
        * Compression
            * ProRes RAW HQ
<details>
<summary>
Screenshot Atomos Record Settings
</summary>

![Atomos Output Settings](https://github.com/SpideyPro/sony_fx3/blob/66f1c493ad31199e30523bc03db29ffec660bffc/images/Atomos_Settings_Record.jpeg)
</details>

* Timecode
    * Source
        * HDMI
<details>
<summary>
Screenshot Atomos Record Settings
</summary>

![Atomos Timecode Settings](https://github.com/SpideyPro/sony_fx3/blob/66f1c493ad31199e30523bc03db29ffec660bffc/images/Atomos_Settings_Timecode.jpeg)
</details>

* File
    * Format
        * Scene/Shot/Take
    * Unit Name
        * {Set to camera designator}
    * Scene
        * {Match to roll number}
<details>
<summary>
Screenshot Atomos File Settings
</summary>

![Atomos File Settings](https://github.com/SpideyPro/sony_fx3/blob/66f1c493ad31199e30523bc03db29ffec660bffc/images/Atomos_Settings_File.jpeg)
</details>

</details>