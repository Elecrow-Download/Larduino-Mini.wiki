Larduino Mini is a new Arduino mainboard compatible with original Arduino interfaces. Larduino Mini compatible to Arduino existing program, shield and IDE.
In addition, it has more special function. it can working on overclocking state in some applications, the maximum operating frequency is 32Mhz, which is two times the ordinary Arduino.
Programable internal 32MHz calibrated oscillator can help you achieve the seamless switching operating frequency(125Khz to 32Mhz) in your application.
Larduino Mini cost low, but powerful, it can satisfy the user demand for low cost DIY.

![1](https://www.elecrow.com/wiki/images/thumb/4/49/Larduino_Mini_Top.jpg/450px-Larduino_Mini_Top.jpg)

Features:
SparkingTeamLogo.jpg
Ultra low price, high performance.
Compatible to Arduino existing program, shield and IDE.
Compatible to original Arduino Pro Mini layout and dimension.
Operating clock can reach up to 32MHz(default：16Mhz).
Programable internal 32MHz Calibrated Oscillator.
Surport operating voltage: 3.3V/5V.
I2C and Serial Grove compatible connector.
Wide input voltage range(RAW Pin)：6-16V.
Internal temperature sensor.
Interface Function:

![2](https://www.elecrow.com/wiki/images/thumb/f/fe/LarduinoMiniBoardInterface.jpg/700px-LarduinoMiniBoardInterface.jpg)

Specifications:
Processor: LGT8F88A
Flash Memory: 8 KB
SRAM: 2 KB
Data FLASH（EEPROM like: 504 Byte
Maximum operating clock	32 Mhz
Operating voltage: 1.8~5.5 V
IO pin drive current MAX（Output): 63.1 mA(1)
IO pin drive current MAX（Sink); 80 mA(2)

How to use?
Step 1: Install new version Arduino IDE in your computer.
(Surport Arduino 1.0.X and Arduino 1.5.X)

![3](https://www.elecrow.com/wiki/images/f/f7/ArduinoIDE_1.0.5.jpg)

Step 2: Download the Larduino Mini Support Package.
PS: Before do this, please make sure your Arduino IDE is closed.
Unzip the support package file, and move the two Folders(libraries and hardware) to:
MacOSX： /Users/user/Documents/Arduino
Windows: C:\Users\<USERNAME>\Documents\Arduino
Linux/Ubuntu: /home/<USERNAME>/sketchbook
You can check Arduino->File->Preferences to find your support file installation directory.

![4](https://www.elecrow.com/wiki/images/b/b2/ArduinoIDE_Preferences.jpg)

In my OS, the support package Installed here.

![5](https://www.elecrow.com/wiki/images/e/eb/PackageInstallLoation.jpg)

Step 4: Connect Larduino board to your computer with a USB-Serial adapter and USB cable.
We recommend you to use our USB Transformer, if you used other USB-Serial adapter, please skip step 5, find and Install your hardware driver by yourself.

![6](https://www.elecrow.com/wiki/images/thumb/f/f2/USBTransCon2Larduino.jpg/746px-USBTransCon2Larduino.jpg)

Step 5: Install the driver of the USB Transformer in your OS.
Detailed installation please refer to our WIKI of USB Transformer.

Step 6: After the driver installation is complete, open the Arduino IDE.
1. Select the board: Click Tools -> Board -> Larduino-Core w/ LGT8F88A.

![7](https://www.elecrow.com/wiki/images/a/a3/LarduinoSelectBoard.jpg)

2. Select the COM: Click Tools -> Serial Port -> COMX(which connected with Larduino Mini.)

![8](https://www.elecrow.com/wiki/images/1/1d/LarduinoSelectCOMX.jpg)

Step 7: An example of program: Click File -> Examples -> which you want.
Now, let's do a LED flash test.
1. Open the blink example.

![9](https://www.elecrow.com/wiki/images/2/29/SelectBlinkLib.jpg)

2. Upload the blink example to Larduino.

![10](https://www.elecrow.com/wiki/images/6/62/UploadBlinkProgram.jpg)

3. LED is flashing.
Enjoy yourself!

![11](https://www.elecrow.com/wiki/images/thumb/4/47/USBTransCon2LarduinoPowOn.jpg/746px-USBTransCon2LarduinoPowOn.jpg)

PS:
The flash size of the Larduino Mini is 7168 Byte(include bootloader), so some of the bigger application may not support at now.
We will launch bigger flash size version of Larduino in the near future, please pay attention to us.















