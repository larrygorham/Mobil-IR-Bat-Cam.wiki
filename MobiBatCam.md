Welcome to the Mobil-IR-Bat-Cam wiki!

1. Hardware

![MotoBatCam](https://github.com/user-attachments/assets/f1ef9aff-2ca5-4bf6-8ae9-4f1d5c9e117e)

The MotiBatCam system was an addon to an existing little brown bat colony consisting of a 4” x 6” pole 16’ tall with two attached “Bat Bunker” bat boxes from batmanagement.com.  The recording system consists of the solar panel, camera, IR lights, control box, battery box and connection wires.  
Recording is automatically performed each day according to sunset and sunrise times stored in a text file in the control box computer. Video is stored on a uSD card in the control box that is switched every few days with a fresh card.  The video files and an info file for each event are taken off the uSD card and stored in the cloud. This recorder is capable of storing many videos. Using a low-res camera an entire season can fit on one terabyte card.

![BatBoxes](https://github.com/user-attachments/assets/2e332201-804f-4337-8214-80059482776c)

In order to reproduce the MotiBatCam system it is important to design the entire layout beginning with the solar panel. This design used a 3/4" marine plywood mounting board that is attached to the top of the pole using cantilevered brackets to provide some shade for the bat box on the south side. An easier side mount is also available when there is acceptable sun time. We chose a few degrees more than the local latitude for the solar panel angle. The solar panel and all parts are detailed in the Parts List at the end of this Wiki.

![BatBox](https://github.com/user-attachments/assets/97b549e3-e4a1-4bd1-904a-b98bfae5bb7b)

This is an example of one bat box from batmanagement.com. There are other manufactures but this one uses all the correct construction techniques.

![CameraLights](https://github.com/user-attachments/assets/bd10ad67-9371-44e2-a14f-f1d27a7e2deb)

Our camera and IR lights are mounted on this 2 x 4 support about 4 feet from the bat box entrance. Also the camera/lights are high enough from the ground to be reasonably secure. This dimension must be part of the positioning and the camera lens specification. Our version uses the included 3.6mm lens with the IR lights and filter removed from the waterproof can. The frequency of the IR lights that come with the camera are visible to the bats so they had to go. The filter automatically flips back and forth around sunset so that had to go also. I also installed a 270 ohm resistor inside the can just touching the glass plate covering the lens. When the camera is energized this resistor heats the glass to prevent due from condensing on the front. This resistor might need to be adjusted depending on the expected humidity. Aluminum flashing was added between the camera/lights and the bat boxes to prevent predators from climbing the pole. This complete system is shown at the end.


![Control_Box](https://github.com/user-attachments/assets/5540fdf6-178d-46ab-bdf3-3d53855352d5)

The waterproof control box is positioned for easy access and attached with deck screws through holes drilled in the back. The cover requires a key to open the box so it is very secure. The control parts are described later.

![Battery_Box](https://github.com/user-attachments/assets/28f9f676-1fb6-489f-b9f6-a732d506f6c2)

The waterproof battery box is mounted to the pole using a two foot threaded rod bent into a U shape. The box has two holes in the back where the rod is inserted for mounting nuts and washers. The box is stainless steel with locks so that it is also very secure. A small lead-acid car battery is the preferred storage.

![controlBox](https://github.com/user-attachments/assets/316b12f6-63d5-432a-b242-b2bbec118657)

The Control Box contains the Switch Plate, Compute Stack, Solar Charge Controller and uSD Drive. Everything except the uSD Drive are mounted on a Backing Board which is attached to bolts welded to the back of the box. The three switches provide isolation for solar panel, battery and IR lights. Instead of a Switch Plate these switches could be mounted on the backing board. The Compute Stack is mounted to the Backing Board just below the Switch Plate. The Solar Charge Controller is mounted to the Backing Board under the Compute Stack . The Solar Charge Controller is wired to the solar panel switch and the battery switch. WARNING: The solar panel switch should never be on unless the battery switch is on. This protects the Solar Charge Controller from damage. The uSD drive is shown mounted on the left side of the control box. To provide control for the Raspberry Pi a USB dongle is installed for keyboard/mouse and the HDMI cable shown hanging out of the box will drive a monitor.

![computer](https://github.com/user-attachments/assets/5c674bc5-12a7-4e5e-957c-bef66737985e)

The compute stack starts with a Raspberry PI 4b computer mounted to the backing board. Then the fan module (or hat) switches are set to run in auto with led switches off. It is mounted to the  Raspberry PI header and the WittyPi power controller is mounted on the fan module header. This version also shows a white circuit board that is no longer needed. It's only function is to house the small LCA710 chip which is a solid state relay (SSR) for power to the IR Lights. Pin 1 is wired to GPIO23 through a 30 ohm resistor. The 40 pin header on the WittyPi is a pass through from the Raspberry Pi and its associated GPIO23 pin. Pins 2 and 5 are grounded. The load side of the LCA710 pins 4 an 6 go the IR Light switch. The LCA710 can handle up to 1.8 amps. Before powering the WittyPi, a CR2032 battery should be installed in the holder to provide backup power for the clock. 

![CPU_plain](https://github.com/user-attachments/assets/9a96e90c-2cf9-41c0-b2b4-61b1e6dbf2fe)

This is a picture of another version of MotiBatCam only to show the 40 pin header on the WittyPi 

![MobiBatCam_Summer](https://github.com/user-attachments/assets/891f6441-fb02-429c-a6f9-baf1c4d92ded)

This is a picture of the entire system operating in the Summer of 2025

2. Parts List (Approximate Cost)

Camera - ELP-USBGS5MP01-V100, Global Shutter IR (Amazon)  		        167.00 USD

Waterproof capsule from SVPRO USB camera	(Amazon) 			40.00

IR Light 940nm UQISOVI     (Amazon) 26.00 x 2					52.00

Computer - Raspberry Pi 4B - 2GByte (Amazon)  					63.00

Smart Cooling Fan - 	SeenGreat PWM 	   					33.00

Power Manager, Real Time Clock - WittyPi 4,  	UUGear			        58.00

USB SD drive - various								10.00

Solar Collector 100 Watts	(Amazon)					160.00

Solar Panel Mount, Regony      Home Depot 					30.00

Battery,  lead acid								150.00

Solar Battery controller, LiTime 20 Amp PWM   Amazon				43.00

Secure System Enclosure, Steel, Vevor.com					53.00

Marine plywood platform 							100.00

Hardware, electrical wire,							150.00

Tax, Shipping 									100.00

Total										1209.00 USD

2.1 Camera

The camera used for the first installation and shown in the pictures is the ELP-USBFHD06H-DL36 listed as SVPRO. It is run in low-res mode to improve the frame rate in low light. The IR lights did not provide enough light to run the camera at the prescribed 30 fps so the camera drops back to about 17 fps during darkness. This waterproof version is 40.00 USD on Amazon and using the public domain ThruTracker software bats were tracked successfully. The ELP-USBGS5MP01-V100 has a global shutter and always runs at 30 fps even at higher resolutions. The disadvantage is that it is not waterproof and must be installed in the SVPRO waterproof capsule listed above after it's camera is removed. This is a bit tedious but with some care it will work out.

3. Software

3.1 Before booting install a usb uSD drive with a 128 GB or larger exFAT formatted card. **** THIS IS IMPORTANT   *******

3.2 Plug in a usb camera

3.3 Attach 12 v power to the WittyPi, plug in monitor/keyboard/mouse and press the start switch on the side of the WittyPi.
 
    This switch should always be used to safely power the Raspberry PI up and down. DO NOT power the Raspberry PI directly. Connect to WiFi.

3.4 MobiBatCam requires the bullseye OS.  Type cat /etc/os-release to confirm that. A later OS may require some fixes.

3.5 If the clock is not correct  type   sudo timedatectl set-ntp true

3.6 Download the 4 zip files from here and unzip them to your Raspberry Pi home directory. 

3.7 Download the latest software wget https://www.uugear.com/repo/WittyPi4/install.sh 

3.8 Install the software sudo sh install.sh

3.9 cd to the wittypi directory and type ./wittyPi.sh which runs the handler.

3.10 Select 1 followed by 2 followed by 3  followed by 13 that will set up the onboard clock

3.11 The MobiBatCam system cannot write to that uSD until the /etc/fstab file has been updated to the installed drive. 

    Use the one below that fits and replace larry with your UID: and GID:

    df -h   locate the efile system name

    sudo nano /etc/fstab

    /dev/sdb1 /mnt/usb1 exfat defaults,noatime,nofail,uid=larry,gid=larry,umask=077  
  
    /dev/sda1 /mnt/usb1 exfat defaults,noatime,nofail,uid=larry,gid=larry,umask=077 

3.12 In the Raspberry pi configuration performance menu select Overlay File System and switch on Boot Partition (prevents writing to the Boot).

3.13 In the Interface menu select on SSH, SPI, I2C, Serial Port and Serial Console. sudo reboot

3.14 Open a terminal and type ./kl   followed by ./kl followed by sudo killall fpsA  ***  This is required on all manual boots. ***

3.15 If the cooling fan is not running low speed (barely hear it) then restart it: 

    SG-FAN-HAT  installation: 

    https://seengreat.com/wiki/127/sg-fan-hat-b

    cd  /home/larry/lg-master/democodes/raspberry_pi/c

    make

    /home/larry/lg-master/democodes/raspberry_pi/c/main & 


4.0 Testing

MotiBatCam and the recorder program fpsA.cpp is set up to run the entire 2025 bat season using riseSet2025epoch.txt. To do a quick end to end test the following changes will schedule and record 3 short videos and their associated status files.

***************************************************************

FULL QUICK TEST   MobiBatCam Using a test beginTimes.txt instead of riseSet2025epoch.txt 

Open terminal cd raspberry-pi-opencv\twoCore

sudo nano fpsA.cpp  change duration 7200 to 60, Save and exit

g++ fpsA.cpp -o fpsA `pkg-config --cflags --libs opencv4`  -lwiringPi

Open terminal  cd wittypi

sudo cp runsettingsTest.txt runsettings.txt 

echo 1 > runNumber.txt

p0Run   builds a beginTimes.txt  based on runSettings.txt and runNumber.txt, 

WMCCrun will shut down, restart, record 60 seconds and repeat 2 more times

RETURN TO NORMAL SETUP

Open terminal, cd raspberry-pi-opencv\twoCore

sudo nano fpsA.cpp  change duration 60 to 7200, Save and exit

g++ fpsA.cpp -o fpsA `pkg-config --cflags --libs opencv4`  -lwiringPi

Open terminal  cd wittypi

sudo cp runsettingsBku.txt runsettings.txt 

echo 1 > runNumber.txt

********************************************************************* 

