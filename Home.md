Welcome to the LishuiFOC wiki!

### Necessary steps to flash the firmware to your controller.

1. Make sure, that your controller uses the STM32FEB or STM32F103 or any compatible clone processor

2. Make sure, the you can find the three shunts, three halfbridge-drivers and the OP on the PCB. Your PCB can look completely different, it's only important, that you can find the components.

![Photo of PCB](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?w=600&tok=63eacb&media=elektrotechnik:ncm_mit_beschriftung.png/)
3. Wire the STLink-V2 to the white connector, or directly to the PCB.

![STLink-V2](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?w=600&tok=250f1b&media=elektrotechnik:bild_stlink-verbindung.jpg/)
![white connector](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?w=600&tok=52e1d0&media=elektrotechnik:bild_programmier-anschluss.jpg)

4. Download and install the [Java Runtime Environment](https://www.java.com/de/download/manual.jsp) (if not already installed)

5. Download and install the [System Workbench for STM32](http://www.openstm32.org/Downloading%2Bthe%2BSystem%2BWorkbench%2Bfor%2BSTM32%2Binstaller). Start Eclipse once to extract the compiler. (in path C:\Ac6\SystemWorkbench\eclipse.exe by default)

6. Download the [repo from github](https://github.com/stancecoke/LishuiFOC/archive/master.zip) and extract it. 

7. Download and install the [ST-Link Utility](https://www.st.com/en/development-tools/stsw-link004.html) Caution, there is an issue with some contributions of the [utility](https://community.st.com/s/question/0D53W00000Koh4BSAR/stlink-utility-upgrade-cannot-start-mfc140dll-not-found).

8. Doubleclick on JavaConfigurator.jar to open the configuration tool.

![Screenshot GUI](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?cache=&media=elektrotechnik:guibasicsettings.png)

9. Power the controller with appropriate external power supply. Turn on the controller using controller display.

10. click on "unlock controller" once, to disable the read/write protection. Caution, the original firmware is deleted and can't be undone!

11. Adjust your settings for the parameters, then click on "compile & flash". Don't touch the parameters in the "advanced" tab, if you don't know what you are doing!


### If you want to add new features to the firmware open the project in Eclipse:

1. Import the repo in Eclipse by file --> import --> git --> Projects from git --> clone URL. Copy the adress _https://github.com/stancecoke/LishuiFOC_ to the dialog window and choose an empty folder.
In eclipse, you have to adjust the reset setting:

![Screenshot eclipse debugger setting](https://www.pedelecforum.de/wiki/lib/exe/fetch.php?w=800&tok=53d330&media=elektrotechnik:software_system_reset.png)

2. You have to disable the write protection of the controller once, this will delete the original firmware and can't be undone. You can use the [ST-Link utility](https://www.st.com/en/development-tools/stsw-link004.html), see [figure 19 of the manual](https://www.st.com/content/ccc/resource/technical/document/user_manual/e6/10/d8/80/d6/1d/4a/f2/CD00262073.pdf/files/CD00262073.pdf/jcr:content/translations/en.CD00262073.pdf)

### Main parameter to be adjusted to your individual motor

The firmware has an "autodetect" function. This function runs the motor in open loop and sets the right specific angle in the emulated EEPROM. You can use any hallsensor- and phase combination. To start the autodetect, make sure that the wheel can turn free without load, pull the brake lever and give full throtte while starting the system for 10 seconds. The wheels starts turning slowly. **Release the throttle and brake lever** After a few seconds it stops again and it'll perform the KV detection by spinning the motor at max speed. Then the procedure is finished. If the motor runs in the wrong direction, set the "Reverse" option in the GUI.

If you don't have a brake switch and a throttle on your system, you can start the autodetect routine by activating the autodetect and debug option in the GUI. The controller runs the autodetect at every start then. You have to run it only once, so you can disable the option again after one start.  
  
**Caution: all of this project is highly experimental and all you are doing is on your own risk!**

https://www.youtube.com/embed/iYRHn77PX7U?wmode=opaque&start=0

