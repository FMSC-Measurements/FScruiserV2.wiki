# New WMDC installation on FS Windows 10 PC and connecting to Windows Mobile device

As we transition from FScruiser V2 (Windows Mobile) to FScruiser V3 (Android) during the next few years, there remains the need for connecting our older field data recorders to our Forest Service PC's using Microsoft's Windows Mobile Device Center (WMDC) to transfer timber cruise and other data files.

***

This guide and its screenshots uses the Juniper Systems Allegro 2 as the example.

***

## Disable _Advanced Network Functionality_ on your Windows Mobile device

![Figure 1 - Allegro2 Main Screen](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Allegro2_main.png)

Figure 1 - Tap the _Settings_ (gray gear) icon from the Allegro2 Main Screen<br /><br />

![Figure 2 - Allegro2 Settings Screen](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Allegro2_settings.png)

Figure 2 - Tap the _Connections_ icon from the Allegro2 Settings Screen><br /><br />

![Figure 3 - Allegro2 Connections Screen](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Allegro2_connections.png)

Figure 3 - Tap the _USB to PC_ icon from the Allegro2 Settings Screen<br /><br />

![Figure 4 - Allegro2 USB to PC Screen](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Allegro2_network.png)

Figure 4 - make sure _ActiveSync_ is selected and _Enable advanced network functionality_ is **not** selected (**not** checked). Then tap the OK button.<br /><br />

## Install Microsoft's Windows Mobile Device Center (WMDC) on your Forest Service Windows 10 PC

![Figure 5 - Software Center screen](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Software_Center_WMDC_1.png)

Figure 5 - From your Windows Start menu, open the Software Center and search for _Windows Mobile Device Center_ and click the Windows Mobile Device Center record.<br /><br />

![Figure 6 - Software Center screen - Install WMDC](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Software-Center_WMDC_2.png)

Figure 6 - Click the _Install_ button<br /><br />

![Figure 7 - Software Center Installation Complete notification](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Complete_WMDC.png)

Figure 7 - When Software Center is finished doing it's part, it will post an _Installation complete_ notification<br /><br />

![Figure 8 - Microsoft WMDC License Terms](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/WMDC_License.png)

Figure 8 - Before WMDC completes the installation, it will post Microsoft's License Terms. Click the _Accept_ button.<br /><br />

## Connecting your mobile device to your PC using WMDC

![Figure 9 - WMDC first connecting your mobile device](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/WMDC_Connecting.png)

Figure 9 - Connect your Allegro 2 to your PC using the cable that came with it. Or, place the Allegro 2 securely into it's cradle. A WMDC window will appear on your PC showing a spinning green _Connecting_ icon at the bottom-left.<br /><br />

![Figure 10 - Open WMDC from the Windows Start Menu](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Start_Menu_WMDC.png)

Figure 10 - If WMDC doesn't connect automatically, start WMDC from your PC's Windows Start Menu (search for _Windows Mobile Device Center_, select it, then select _Open_.<br /><br />

## WMDC and File Management 101

![Figure 11 - WMDC first connection to Allegro 2](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/WMDC_Connect-Device.png)

Figure 11 - The WMDC window on your PC after it successfully connects to your Allegro 2. Note the spinning green icon at the bottom-left is now a check mark and it says _Connected_. Always select the bottom of the two options - _Connect without setting up your device_.<br /><br />

![Figure 12 - WMDC Select File Management](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/WMDC_%20File_Management.png)

Figure 12 - Select _File Management_ for routine cruise file transfer and management.<br /><br />

![Figure 13 - WMDC Select Browse the contents of your device](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/WMDC_Browse_Device.png)

Figure 13 - Select _Browse the contents of your device_<br /><br />

![Figure 14 - Windows File Explorer showing Allegro](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Explorer_Allegro_1.png)

Figure 14 - A standard Windows File Explorer window will appear showing the contents of your mobile device. Internal storage is where you will keep active cruise files. SD card is where you will save backup copies (see _Backup Settings_ in the [FScruiser V2 User Guide](https://www.fs.fed.us/fmsc/ftp/measure/cruising/FScruiser/Version2/Documentation/FScruiserV2UserGuide_20141030.pdf) for more information).<br /><br />

![Figure 15 - Windows File Explorer showing where active cruise files should be stored](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/images/Explorer_CruiseFiles.png)

Figure 15 - On the mobile device, active cruise files should be stored in internal storage > My Documents > CruiseFiles

     \ > My Documents > CruiseFiles<br /><br />

If you are still having trouble getting WMDC to work using these instructions, please refer to the [Windows 10](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/ConnectingToDevice.md#windows-10) section of the [Connecting to Device](https://github.com/FMSC-Measurements/FScruiserV2/blob/master/Documentation/UserGuide/ConnectingToDevice.md) guide. It will have you download and install a patch that may fix the connection issue.

If all else fails, please email your Regional Measurement Specialist and the [Forest Management Service Center](https://www.fs.fed.us/forestmanagement/contact/index.shtml).
