Welcome to the LishuiFOC wiki!

Here are the necessary steps to flash the firmware to your controller.

1. Make sure, that your controller uses the STM32FEB KC6T6 processor

2. Make sure, the you can find the three shunts, three halfbridge-drivers and the OP on the PCB. Your PCB can look completely different, it's only important, that you can find the components.

![Photo of PCB](https://www.pedelecforum.de/forum/index.php?attachments/upload_2019-3-14_21-16-4-png.237133/)
3. Wire the STLink-V2 to the white connector, or directly to the PCB.

![STLink-V2](https://www.pedelecforum.de/forum/index.php?attachments/st-link1a-jpg.103757/)
![white connector](https://www.pedelecforum.de/forum/index.php?attachments/st-link3-jpg.103760/)

4. Download and install the [Java Runtime Environment](https://www.java.com/de/download/manual.jsp) (if not already installed)

5. Download and install the [System Workbench for STM32](http://www.openstm32.org/Downloading%2Bthe%2BSystem%2BWorkbench%2Bfor%2BSTM32%2Binstaller)

6. Import the repo in Eclipse by file --> import --> git --> Projects from git --> clone URL. Copy the adress _https://github.com/stancecoke/LishuiFOC_ to the dialog window and choose an empty folder.
In eclipse, you have to adjust the reset setting:

![Screenshot eclipse debugger setting](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?w=800&tok=53d330&media=elektrotechnik:software_system_reset.png)

7. You have to disable the write protection of the controller once, this will delete the original firmware and can't be undone. You can use the [ST-Link utility](https://www.st.com/en/development-tools/stsw-link004.html), see [figure 19 of the manual](https://www.st.com/content/ccc/resource/technical/document/user_manual/e6/10/d8/80/d6/1d/4a/f2/CD00262073.pdf/files/CD00262073.pdf/jcr:content/translations/en.CD00262073.pdf)

8. Edit the [settings in the config.h](https://github.com/stancecoke/LishuiFOC/wiki/Parameters-in-the-config.h) according to your needs and then press the "Run" button to compile and flash the firmware. 

9. Essential for motors with hallsensors is the setting of SPEC_ANGLE. If you set the Display-Type to "DISPLAY_TYPE_DEBUG" the controller runs a diagnostics procedere to determine the angle at startup. The value is printed via UART. Make sure, that the wheel can turn free without load during the autodetect procedere.

**Caution: all of this project is highly experimental and all you are doing is on your own risk!**

https://www.youtube.com/embed/iYRHn77PX7U?wmode=opaque&start=0

