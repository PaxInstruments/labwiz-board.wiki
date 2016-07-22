# Overview
The first modules should be devices for which there already exists an Eagle-based breakout board and Arduino library. This will facilitate rapid development.

The sales number for modules can help us determine what products to make.

We can have two types of breakouts. We can fit three small modules or one large one. We can make small modules for individual sensors. The large modules can be for functional devices that require more than one discrete component.

# Discrete modules
Discrete modules are simple boards. Each discrete module fits in a single slot of the three available slots of the T400D development board.

Each module may have one or more ICs as long as they are intimately related. For example, a thermocouple module may have an ADC to measure voltage from the thermocouple and a seperate IC to measure junction temperature. A good discrete module candidate will meet the following criteria.

- All components will fit onto a single discrete module board
- All components that do not need to be outside the enclosure can be housed within the enclosure
- The enclosure can be properly assembled with the module in place
- The module does not interfere with neighboring modules, the main PCB, or the enclosure
- The module can be operated at 3.3V or with a boot converter on the module operating with a 3.3V input
- The module can have any number of i2c devices
- The module can require up to one of either a lot device, analog output to MCU, or digital output to MCU
- The module requires no more than one SPI device
- There exists Arduino libraries for all module ICs
- There exists Eagle files for all IC components

## Extension board
It may be desirable to externally mount a module. We can make a PCB and enclosure onto which a module can be mounted. The PCB and module can fit in a small enclosure. The PCB will have a connector and cable that can connect to the main device. an adapter module can be mounted in the main device to connect to the cable and pass signals from the cable to the host device. An alternative is to make both an internally mounted device and an externally device.

## Seeed Grove Adapter
A simple interface adapter module that allows Seeed Studio's Grove modules to connect to the main board.

**Use cases**

**Related modules and resources**
- [Seeed Studio Grove Base Shield (pdf)](http://www.seeedstudio.com/wiki/images/0/03/Base_Shield_v2.pdf)
- [Grove modules](https://www.seeedstudio.com/grove-c-45.html)

## Alcohol gas sensor
__Status:__  In discovery phase  
__Evaluation:__ Good candidate  
__Requirements:__  Will likely require the sensor be mounted on the top panel PCB.

This alcohol gas sensor is sold by Sparkfun. From Sparkfun's description: "This alcohol sensor is suitable for detecting alcohol concentration on your breath... It has a high sensitivity and fast response time. Sensor provides an analog resistive output based on alcohol concentration. The drive circuit is very simple, all it needs is one resistor. A simple interface could be a 0-3.3V ADC."

This would probably require a ninety degree PCB on the top panel.

Simple schematic for similar sensor:  


**Related modules and resources**
- [SparkFun Alcohol Gas Sensor - MQ-3](https://www.sparkfun.com/products/8880)
See https://www.sparkfun.com/products/8880, http://shieldlist.org/gfxhax/drinkshield and https://code.google.com/p/drinkshield/

## UV Sensor

**Use cases**
- A UV light sensor is mounted on a module PCB. The module is connected via an extension cable and mounted outdoors to measure sunlight while the main device is indoors for observation.

**Related modules and resources**
- [Adafruit Analog UV Light Sensor Breakout - GUVA-S12SD](https://www.adafruit.com/products/1918)
- [Adafruit SI1145 Digital UV Index / IR / Visible Light Sensor](https://www.adafruit.com/products/1777)
- [Adafruit VEML6070 UV Index Sensor Breakout](https://www.adafruit.com/products/2899)
- [Adafruit Analog UV Light Sensor Breakout - GUVA-S12SD](https://www.adafruit.com/products/1918)

## IR Transceiver
The IR transceiver module consists of an IR emitter and detector pair. It is capable of communicating with an IR transceiver in another unit. It can also emit IR signals to control televisions and other devices. It can communicate as an IR serial port.

**Use cases**
- Home entertainment control system
- Device to device communication
- TV-B-Gone

**Related modules and resources**
- [SparkFun Programmable IR Receiver - SIS-2](https://www.sparkfun.com/products/8753)
- [SparkFun IR Receiver Diode - TSOP38238](https://www.sparkfun.com/products/10266)
- [SparkFun Infrared Emitters and Detectors](https://www.sparkfun.com/products/241)
- [SparkFun Line Sensor Breakout - QRE1113 (Digital)](https://www.sparkfun.com/products/9454)
- [SparkFun Line Follower Array](https://www.sparkfun.com/products/13582)
- [SparkFun RedBot Sensor - Line Follower](https://www.sparkfun.com/products/11769)
- [SparkFun Optical Detector / Phototransistor - QRD1114](https://www.sparkfun.com/products/246)

## Current and voltage
- [SparkFun Low Current Sensor Breakout - ACS712](https://www.sparkfun.com/products/8883)
- [SparkFun Non-Invasive Current Sensor - 30A](https://www.sparkfun.com/products/11005)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 180A](https://www.sparkfun.com/products/10644)
- [SparkFun Current Sensor Breakout - INA169](https://www.sparkfun.com/products/12040)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 90A](https://www.sparkfun.com/products/9028)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 45A](https://www.sparkfun.com/products/10643)

## Capacitive touch
- [SparkFun Capacitive Touch Breakout - AT42QT1010](https://www.sparkfun.com/products/12041)

## Particle sensor
- [SparkFun Optical Dust Sensor - GP2Y1010AU0F](https://www.sparkfun.com/products/9689)

## Camera Module
The camera module consists of a CMOS or other array and optical element.

**Use cases**
- Camera
- Motion detector
- Color detector

**Related modules and resources**
- [SparkFun CMOS Camera Module - 728x488](https://www.sparkfun.com/products/11745)
- [SparkFun LinkSprite JPEG Color Camera TTL Interface - Infrared](https://www.sparkfun.com/products/11610)
- [SparkFun LinkSprite JPEG Color Camera TTL Interface - 2MP](https://www.sparkfun.com/products/12804)
- [Adafruit Weatherproof TTL Serial JPEG Camera with NTSC Video and IR LEDs](https://www.adafruit.com/products/613)
- [Adafruit Miniature TTL Serial JPEG Camera with NTSC Video](https://www.adafruit.com/products/1386)
- [Adafruit TTL Serial JPEG Camera with NTSC Video](https://www.adafruit.com/products/397)
- [Adafruit Pixy CMUcam5 Sensor](https://www.adafruit.com/products/1906)
- [Adafruit Infragram DIY Plant Analysis Webcam](https://www.adafruit.com/products/1722)

## UV Sensor
This is a simple UV sensor. The sensor should be exposed on the outside of the enclosure. It is possible to have a sensor on the end of a cable that interfaces with the module board. This way the sensor can be mounted on a surface other than the enclosure.

**Use cases**
- Monitor outdoor UV light exposure
- Monitor UV exposure of reptiles and other animals in a terrarium

**Related modules and resources**
- [SparkFun UV Sensor Breakout - ML8511](https://www.sparkfun.com/products/12705)

## Liquid level

**Use cases**

**Related modules and resources**
- [SparkFun Liquid Level Sensor - 8"](https://www.sparkfun.com/products/10221)
- [Adafruit 12" eTape Liquid Level Sensor + extras](https://www.adafruit.com/products/464)
- [Adafruit 8" eTape Liquid Level Sensor + extras](https://www.adafruit.com/products/463)
- [SparkFun SST Liquid Level Sensor](https://www.sparkfun.com/products/13835)
- [Adafruit 12" Standard eTape Liquid Level Sensor with Plastic Casing](https://www.adafruit.com/products/2656)
- [Adafruit 12" Chemical eTape Liquid Level Sensor with Teflon Jacket](https://www.adafruit.com/products/1786)

## Joystick
- [Adafruit Analog 2-axis Thumb Joystick with Select Button + Breakout Board](https://www.adafruit.com/products/512)
- [Adafruit Mini Analog Joystick - 10K Potentiometers](https://www.adafruit.com/products/3102)
- [Adafruit PSP 2-Axis Analog Thumb Joystick](https://www.adafruit.com/products/444)
- [Adafruit 2-Axis Joystick](https://www.adafruit.com/products/245)

## RGB Sensor
SMD component that outputs data based on the presence of light throughout the visible spectrum.

**Use cases**
- Machine to sort different colored marbles or other objects
- Detect a specific color in a specific part of a TV screen to confirm presence of a logo

**Related modules and resources**
- [SparkFun RGB Light Sensor - ISL29125](https://www.sparkfun.com/products/12829)
- [Adafruit RGB Color Sensor with IR filter and White LED - TCS34725](https://www.adafruit.com/products/1334)

## Light Sensor
Simple light intensity sensing.

**Use cases**
- Detect if a refrigerator door is open
- Detect the status of a device status light (e.g. microwave, washing machine)
- Input of an automatic light dimer
- Confirm that a light timer is working properly

**Related modules and resources**
- [SparkFun Luminosity Sensor Breakout - TSL2561](https://www.sparkfun.com/products/12055)
- [SparkFun Ambient Light Sensor Breakout - TEMT6000](https://www.sparkfun.com/products/8688)
- [SparkFun Mini Photocell](https://www.sparkfun.com/products/9088)
- [SparkFun Light to Frequency Converter - TSL235R](https://www.sparkfun.com/products/9768)
- [Adafruit Photo Transistor Light Sensor](https://www.adafruit.com/products/2831)
- [Adafruit Photo cell (CdS photoresistor)](https://www.adafruit.com/products/161)

## Coin/Bill Acceptor
A module that interfaces with bill or coin acceptors.

**Use cases**

**Related modules and resources**
- [Adafruit Coin Acceptor - Programmable 4 Coin Type](https://www.adafruit.com/products/787)
- [Adafruit Coin Acceptor - Programmable 1 Coin Type](https://www.adafruit.com/products/786)

## Photo Event Detector
This module is designed to output an pulse or other digital signal to indicate an event has occurred. This is in contrast to a sensor like photocell that outputs an analog signal. An example implementation might be a photo cell connected to a voltage detector that outputs a signal when photocell voltage reaches a certain threshold.

**Use case**
- Act as an optical encoder
- Use two detectors and a timer to determine an objects average speed between the two detectors

**Related modules and resources**
- [SparkFun Photo Interrupter - GP1A57HRJ00F](https://www.sparkfun.com/products/9299)
- [SparkFun Photo Interrupter Breakout Board - GP1A57HRJ00F](https://www.sparkfun.com/products/9322)
- [Adafruit IR Break Beam Sensor - 3mm LEDs](https://www.adafruit.com/products/2167)
- [Adafruit IR (Infrared) Receiver Sensor - TSOP38238](https://www.adafruit.com/products/157)
- [Adafruit IR Break Beam Sensor - 5mm LEDs](https://www.adafruit.com/products/2168)
- [Adafruit IR distance sensor includes cable (10cm-80cm) - GP2Y0A21YK0F](https://www.adafruit.com/products/164)
- [Adafruit IR distance sensor includes cable (20cm-150cm) - GP2Y0A02YK](https://www.adafruit.com/products/1031)
- [Adafruit IR Distance Sensor - Includes Cable (100cm-500cm) - GP2Y0A710K0F](https://www.adafruit.com/products/1568)
- [Adafruit Laser Break Beam Sensor](https://www.adafruit.com/products/2122)
- [Adafruit Reflective IR Sensor with 470 and 10K Resistors](https://www.adafruit.com/products/2349)
- [Adafruit Melexis Contact-less Infrared Sensor - MLX90614 3V](https://www.adafruit.com/products/1747)

## Liquid Flow
Module to interface with liquid flow sensors.

**Use cases**
- Barbot

**Related modules and resources**
- [Adafruit Liquid Flow Meter - Plastic 1/2" NPS Threaded](https://www.adafruit.com/products/828)
- [Adafruit Liquid Flow Meter - Brass 1/2" Nominal Threaded](https://www.adafruit.com/products/833)

## Gas Sensor
There are a series of gas sensors. We can lump them all in here for now.

**Use cases**
- Monitor the CO2 levels in a greenhouse
- Monitor a beer brewing process
- Indoor air quality monitoring

**Related modules and resources**
- [SparkFun Gas Sensor Breakout Board](https://www.sparkfun.com/products/8891)
- [SparkFun Vernier Sensor - Gas Pressure Sensor](https://www.sparkfun.com/products/12874)
- [SparkFun LPG Gas Sensor - MQ-6](https://www.sparkfun.com/products/9405)
- [SparkFun Methane CNG Gas Sensor - MQ-4](https://www.sparkfun.com/products/9404)
- [SparkFun Hydrogen Gas Sensor - MQ-8](https://www.sparkfun.com/products/10916)
- [SparkFun Carbon Monoxide Sensor - MQ-7](https://www.sparkfun.com/products/9403)

## pH Sensor
This may be complex enough to require a full sized module.

**Use cases**
- Monitor a chemical process (e.g. biomedical, etc.)
- Check aquarium water quality

**Related modules and resources**
- [SparkFun pH Sensor Kit](https://www.sparkfun.com/products/10972)
- [SparkFun Vernier Sensor - pH Sensor](https://www.sparkfun.com/products/12872)

## Load Sensor
This is a module to interface with a load sensor, which measures force.

**Use cases**
- Scale for weighing objects

**Related modules and resources**
- [SparkFun SparkFun Load Cell Amplifier - HX711](https://www.sparkfun.com/products/13230)
- [SparkFun Force Sensitive Resistor 0.5"](https://www.sparkfun.com/products/9375)
- [SparkFun Force Sensitive Resistor - Small](https://www.sparkfun.com/products/9673)
- [SparkFun Load Cell - 200kg, Disc (TAS606)](https://www.sparkfun.com/products/13332)
- [SparkFun Load Cell - 10kg, Straight Bar (TAL220)](https://www.sparkfun.com/products/13329)
- [SparkFun Load Cell - 50kg, Disc (TAS606)](https://www.sparkfun.com/products/13331)
- [SparkFun Load Cell - 10kg, Wide Bar (TAL201)](https://www.sparkfun.com/products/13330)
- [SparkFun Force Sensitive Resistor - Long](https://www.sparkfun.com/products/9674)
- [SparkFun Load Sensor Combinator](https://www.sparkfun.com/products/13281)
- [SparkFun Force Sensitive Resistor - Square](https://www.sparkfun.com/products/9376)
- [SparkFun Load Sensor - 50kg](https://www.sparkfun.com/products/10245)
- [SparkFun Vernier Sensor - Dual-Range Force Sensor](https://www.sparkfun.com/products/12873)

## Flex Sensor
Module to interface with a flex sensor. This enables measurement of how much an object bends.

**Use cases**
- 

**Related modules and resources**
- [SparkFun Flex Sensor 2.2"](https://www.sparkfun.com/products/10264)
- [SparkFun Flex Sensor 4.5"](https://www.sparkfun.com/products/8606)
- [SparkFun Flexiforce Pressure Sensor - 25lbs (1" area)](https://www.sparkfun.com/products/11207)
- [SparkFun Flexiforce Pressure Sensor - 1lb.](https://www.sparkfun.com/products/8713)
- [SparkFun Piezo Vibration Sensor - Large with Mass](https://www.sparkfun.com/products/9197)
- [SparkFun Electret Microphone](https://www.sparkfun.com/products/8635)
- [SparkFun Piezo Vibration Sensor - Small Vertical](https://www.sparkfun.com/products/9199)
- [SparkFun Piezo Vibration Sensor - Small Horizontal](https://www.sparkfun.com/products/9198)
- [SparkFun Piezo Element](https://www.sparkfun.com/products/10293)
- [SparkFun Flexiforce Pressure Sensor - 25lbs.](https://www.sparkfun.com/products/8712)
- [SparkFun Touch Shield](https://www.sparkfun.com/products/12013)
- [SparkFun Bare Conductive Touch Board](https://www.sparkfun.com/products/13298)
- [Adafruit Touch screen (Nintendo DSL digitizer)](https://www.adafruit.com/products/333)
- [Adafruit Bare Conductive Touch Board](https://www.adafruit.com/products/2216)
- [SparkFun Pressure Sensor Breakout - MS5803-14BA](https://www.sparkfun.com/products/12909)
- [SparkFun Flexiforce Pressure Sensor - 100lbs.](https://www.sparkfun.com/products/8685)
- [SparkFun SoftPot Membrane Potentiometer - 50mm](https://www.sparkfun.com/products/8680)
- [SparkFun Touch Potentiometer](https://www.sparkfun.com/products/13144)
- [SparkFun SoftPot Membrane Potentiometer - 200mm](https://www.sparkfun.com/products/8679)
- [Adafruit Circular Soft Potentiometer (Ribbon Sensor)](https://www.adafruit.com/products/1069)

## Soil Moisture

**Use cases**
- Monitor the moisture level of a house plant

**Related modules and resources**
- [SparkFun Soil Moisture Sensor](https://www.sparkfun.com/products/13322)

## GPS Unit

**Use cases**

**Related modules and resources**
- [Adafruit UP501 Breadboard-friendly 66 channel GPS module w/10 Hz updates - MTK3329](https://www.adafruit.com/products/660)
- [Adafruit Coobro Geo Kit - DIY GPS Geocaching Pendant](https://www.adafruit.com/products/652)
- [Adafruit EM-406A GPS Module](https://www.adafruit.com/products/99)
- [Adafruit Flora Wearable Ultimate GPS Module](https://www.adafruit.com/products/1059)
- [Adafruit Ultimate GPS Module - 66 channel w/10 Hz updates - MTK3339 chipset](https://www.adafruit.com/products/790)
- [Adafruit Ultimate GPS Logger Shield - Includes GPS Module](https://www.adafruit.com/products/1272)
- [Adafruit Ultimate GPS FeatherWing](https://www.adafruit.com/products/3133)
- [Adafruit Ultimate GPS Breakout - 66 channel w/10 Hz updates - Version 3](https://www.adafruit.com/products/746)

## Fingerprint Scanner
Module to interface with fingerprint scanners.

**Use cases**
- Biometric access control

**Related modules and resources**
- [SparkFun Fingerprint Scanner - TTL (GT-511C3)](https://www.sparkfun.com/products/11792)
- [SparkFun Fingerprint Scanner - 5V TTL (GT-511C1R)](https://www.sparkfun.com/products/13007)
- [Adafruit Fingerprint sensor](https://www.adafruit.com/products/751)

## Inertial Measurement Unit (IMU)
Modules that uses gyros, accelerometers, or compass. This seems very popular.

**Use cases**

**Related modules and resources**
- [SparkFun 9 Degrees of Freedom - Razor IMU](https://www.sparkfun.com/products/10736)
- [SparkFun 9 Degrees of Freedom IMU Breakout - LSM9DS1](https://www.sparkfun.com/products/13284)
- [SparkFun Triple Axis Accelerometer Breakout - ADXL335](https://www.sparkfun.com/products/9269)
- [SparkFun Triple Axis Accelerometer and Gyro Breakout - MPU-6050](https://www.sparkfun.com/products/11028)
- [SparkFun Triple Axis Accelerometer Breakout - ADXL345](https://www.sparkfun.com/products/9836)
- [SparkFun 9 Degrees of Freedom - Sensor Stick](https://www.sparkfun.com/products/10724)
- [SparkFun 6 Degrees of Freedom IMU Digital Combo Board - ITG3200/ADXL345](https://www.sparkfun.com/products/10121)
- [SparkFun Triple Axis Accelerometer Breakout - MMA8452Q](https://www.sparkfun.com/products/12756)
- [SparkFun Triple Axis Magnetometer Breakout - HMC5883L](https://www.sparkfun.com/products/10530)
- [SparkFun 6 Degrees of Freedom Breakout - LSM6DS3](https://www.sparkfun.com/products/13339)
- [SparkFun Triple Axis Accelerometer Breakout - ADXL362](https://www.sparkfun.com/products/11446)
- [SparkFun Triple Axis Accelerometer Breakout - ADXL377](https://www.sparkfun.com/products/12803)
- [SparkFun Triple Axis Magnetometer Breakout - MAG3110](https://www.sparkfun.com/products/12670)
- [SparkFun Triple Axis Accelerometer Breakout - LIS331](https://www.sparkfun.com/products/10345)
- [SparkFun 3-Axis Gyro/Accelerometer IC - MPU-6050](https://www.sparkfun.com/products/10937)
- [SparkFun Triple Axis Accelerometer - LIS331HH](https://www.sparkfun.com/products/9755)
- [SparkFun 3-Axis MEMS Accelerometer - MMA8452Q](https://www.sparkfun.com/products/10953)
- [SparkFun Triple Axis Accelerometer - ADXL345](https://www.sparkfun.com/products/9045)
- [SparkFun Triple Axis Accelerometer Breakout - ADXL337](https://www.sparkfun.com/products/12786)
- [SparkFun Tri-Axis Gyro Breakout - L3G4200D](https://www.sparkfun.com/products/10612)
- [SparkFun RedBot Sensor - Accelerometer](https://www.sparkfun.com/products/12589)
- [SparkFun Single Axis Accelerometer Breakout - ADXL193 (+/-250g)](https://www.sparkfun.com/products/9332)
- [SparkFun Triple-Axis Digital-Output Gyro Breakout - ITG-3200](https://www.sparkfun.com/products/11977)
- [SparkFun 6 Degrees of Freedom Breakout - LSM303C](https://www.sparkfun.com/products/13303)
- [Adafruit Triple-Axis Accelerometer - ±2/4/8g @ 14-bit - MMA8451](https://www.adafruit.com/products/2019)
- [Adafruit LIS3DH Triple-Axis Accelerometer (+-2g/4g/8g/16g)](https://www.adafruit.com/products/2809)
- [Adafruit ADXL326 - 5V ready triple-axis accelerometer (+-16g analog out)](https://www.adafruit.com/products/1018)
- [Adafruit ADXL377 - High-G Triple-Axis Accelerometer (+-200g Analog Out)](https://www.adafruit.com/products/1413)
- [Adafruit ADXL335 - 5V ready triple-axis accelerometer (+-3g analog out)](https://www.adafruit.com/products/163)
- [Adafruit ADXL345 - Triple-Axis Accelerometer (+-2g/4g/8g/16g) w/ I2C/SPI](https://www.adafruit.com/products/1231)

## Human Interface
A series of modules to interface with human interface sensors (e.g. EMG, muscle, etc.).

**Use cases**
- Monitor body performance
- Medical device development

**Related modules and resources**
- [Adafruit Muscle Sensor Surface EMG Electrodes - H124SG Covidien - Pack of 6](https://www.adafruit.com/products/2773)
- [Adafruit Pulse Sensor Amped](https://www.adafruit.com/products/1093)
- [Adafruit MyoWare Muscle Sensor](https://www.adafruit.com/products/2699)
- [Adafruit Heart Rate Educational Starter Pack with Polar Wireless Sensors](https://www.adafruit.com/products/1077)

## Keypad Interface
Module to interface with various numeric keypads.

**Use cases**
- Electronic door lock
- Password keeper

**Related modules and resources**
- [Adafruit 3x4 Phone-style Matrix Keypad](https://www.adafruit.com/products/1824)
- [Adafruit Membrane 1x4 Keypad + Extras](https://www.adafruit.com/products/1332)
- [Adafruit Membrane 3x4 Matrix Keypad + extras - 3x4](https://www.adafruit.com/products/419)
- [Adafruit Membrane LED Keypad + extras](https://www.adafruit.com/products/1333)

## Barometric Pressure

**Use cases**

**Related modules and resources**
- [SparkFun Barometric Pressure Sensor Breakout - BMP180](https://www.sparkfun.com/products/11824)
- [SparkFun Barometric Sensor Breakout - T5403](https://www.sparkfun.com/products/12039)
- [SparkFun Barometric Pressure Sensor Breakout - MPL115A1](https://www.sparkfun.com/products/9721)
- [SparkFun Altitude/Pressure Sensor Breakout - MPL3115A2](https://www.sparkfun.com/products/11084)
- [Adafruit BMP085 Barometric Pressure/Temperature/Altitude Sensor- 5V ready](https://www.adafruit.com/products/391)
- [Adafruit BMP180 Barometric Pressure/Temperature/Altitude Sensor- 5V ready](https://www.adafruit.com/products/1603)
- [Adafruit BMP280 I2C or SPI Barometric Pressure & Altitude Sensor](https://www.adafruit.com/products/2651)
- [Adafruit MPL3115A2 - I2C Barometric Pressure/Altitude/Temperature Sensor](https://www.adafruit.com/products/1893)
- [Adafruit MPL115A2 - I2C Barometric Pressure/Temperature Sensor](https://www.adafruit.com/products/992)
- [Adafruit BMP183 SPI Barometric Pressure & Altitude Sensor](https://www.adafruit.com/products/1900)

## Temperature - Thermocouple
Thermocouples have a wide temperature range (_[what range?]_). The T400 uses K-type thermocouples.

**Use cases**

**Related modules and resources**
- [SparkFun Thermocouple Type-K - Glass Braid Insulated (Bare Wire)](https://www.sparkfun.com/products/251)
- [SparkFun Thermocouple Connector - PCC-SMP-K](https://www.sparkfun.com/products/13612)
- [SparkFun Thermocouple Breakout - MAX31855K](https://www.sparkfun.com/products/13266)
- [SparkFun Temperature Sensor - TMP36](https://www.sparkfun.com/products/10988) (PCB-mounted sensor)
- [SparkFun Digital Temperature Sensor Breakout - TMP102](https://www.sparkfun.com/products/11931) (PCB-mounted sensor)
- [SparkFun One Wire Digital Temperature Sensor - DS18B20](https://www.sparkfun.com/products/245) (PCB-mounted sensor)
- [Adafruit Round Force-Sensitive Resistor (FSR) - Interlink 402](https://www.adafruit.com/products/166)
- [Adafruit Thermocouple Amplifier MAX31855 breakout board (MAX6675 upgrade) - v2.0](https://www.adafruit.com/products/269)
- [Adafruit Contact-less Infrared Thermopile Sensor Breakout - TMP007](https://www.adafruit.com/products/2023)
- [Adafruit Contact-less Infrared Thermopile Sensor Breakout - TMP006](https://www.adafruit.com/products/1296)
- [Adafruit Analog Output K-Type Thermocouple Amplifier - AD8495 Breakout](https://www.adafruit.com/products/1778)
- [Adafruit Thermocouple Amplifier with 1-Wire Breakout Board - MAX31850K](https://www.adafruit.com/products/1727)
- [Adafruit Thermocouple Type-K Glass Braid Insulated - K](https://www.adafruit.com/products/270)

## Temperature - IR

**Use cases**

**Related modules and resources**
- [SparkFun Infrared Thermometer - MLX90614](https://www.sparkfun.com/products/9570)
- [SparkFun Infrared Temperature Breakout - TMP006](https://www.sparkfun.com/products/11859)
- [SparkFun IR Thermometer Evaluation Board - MLX90614](https://www.sparkfun.com/products/10740)

## Temperature - RTD
Resistive temperature devices have the benefit of low cost and high accuracy. This is great if you know your general measurement range.

**Use cases**

**Related modules and resources**
- [SparkFun Thermistor 10K](https://www.sparkfun.com/products/250)
- [SparkFun Vernier Sensor - Stainless Steel Temperature Probe](https://www.sparkfun.com/products/12871)
- [SparkFun Temperature Sensor - Waterproof (DS18B20)](https://www.sparkfun.com/products/11050)

## Temperature - Analog

**Use cases**

**Related modules and resources**
- [Adafruit Panel Temperature Meter / -30 to +70 °C](https://www.adafruit.com/products/576)
- [Adafruit High Temp Waterproof DS18B20 Digital temperature sensor + extras](https://www.adafruit.com/products/642)
- [Adafruit DS18B20 Digital temperature sensor + extras](https://www.adafruit.com/products/374)
- [Adafruit Waterproof DS18B20 Digital temperature sensor + extras](https://www.adafruit.com/products/381)
- [Adafruit MCP9808 High Accuracy I2C Temperature Sensor Breakout Board](https://www.adafruit.com/products/1782)
- [Adafruit TMP36 - Analog Temperature sensor - TMP36](https://www.adafruit.com/products/165)

## RFID

**Use cases**

**Related modules and resources**
- [SparkFun RFID Starter Kit](https://www.sparkfun.com/products/13198)
- [SparkFun RFID Reader ID-12LA (125 kHz)](https://www.sparkfun.com/products/11827)
- [SparkFun RFID USB Reader](https://www.sparkfun.com/products/9963)
- [SparkFun RFID Reader ID-3LA (125 kHz)](https://www.sparkfun.com/products/11862)
- [SparkFun RFID Reader Breakout](https://www.sparkfun.com/products/13030)
- [SparkFun RFID Tag (125kHz)](https://www.sparkfun.com/products/8310)
- [SparkFun RFID Module - SM130 MIFARE® (13.56 MHz)](https://www.sparkfun.com/products/10126)
- [SparkFun RFID Evaluation Shield - 13.56MHz](https://www.sparkfun.com/products/10406)
- [SparkFun RFID Reader ID-20LA (125 kHz)](https://www.sparkfun.com/products/11828)

## Magnetic Strip Reader

**Use cases**

**Related modules and resources**
- [SparkFun Magnetic Card Reader](https://www.sparkfun.com/products/11096)
- [SparkFun Magnetic Card Blank - Low Coercivity](https://www.sparkfun.com/products/8675)
- [Adafruit Magstripe Reader - PS/2 Interface - 3 Tracks (1&2&3)](https://www.adafruit.com/products/853)

## Capacitive touch

**Use cases**

**Related modules and resources**
- [Adafruit 12-Key Capacitive Touch Sensor Breakout - MPR121](https://www.adafruit.com/products/1982)
- [Adafruit Standalone Momentary Capacitive Touch Sensor Breakout - AT42QT1010](https://www.adafruit.com/products/1374)
- [Adafruit Standalone 5-Pad Capacitive Touch Sensor Breakout - AT42QT1070](https://www.adafruit.com/products/1362)
- [Adafruit Standalone Toggle Capacitive Touch Sensor Breakout - AT42QT1012](https://www.adafruit.com/products/1375)
- [Adafruit CAP1188 - 8-Key Capacitive Touch Sensor Breakout - I2C or SPI](https://www.adafruit.com/products/1602)
- [SparkFun Capacitive Touch Sensor Breakout - MPR121](https://www.sparkfun.com/products/9695)
- [SparkFun Capacitive Touch Sensor Controller - MPR121QR2](https://www.sparkfun.com/products/9604)
- [SparkFun Capacitive Touch Keypad - MPR121](https://www.sparkfun.com/products/12017)
- [Adafruit Capacitive Trackpad/Touchpad - Microcontroller-Friendly PS/2](https://www.adafruit.com/products/837)

## Barcode Scanner

**Use cases**

**Related modules and resources**

## Encoders
Rotary and linear encoders. Each module port has at least two interrupt enabled GPIO pins.

**Use cases**

**Related modules and resources**
- [SparkFun RedBot Sensor - Wheel Encoder](https://www.sparkfun.com/products/12617)
- [Adafruit Barcode Reader/Scanner Module - CCD Camera - USB Interface](https://www.adafruit.com/products/1203)
- [Adafruit Barcode Reader/Scanner Module - CCD Camera - PS/2 Interface](https://www.adafruit.com/products/1202)
- [Adafruit Magstripe Reader - PS/2 Interface - 2 Tracks (1&2)](https://www.adafruit.com/products/854)

## Humidity
The module can measure humidity directly on the module PCB. It could also measure humidity from a wired probe. This would be good for measuring humidity inside an environmental chamber

**Use cases**

**Related modules and resources**
- [SparkFun Humidity and Temperature Sensor - RHT03](https://www.sparkfun.com/products/10167)
- [SparkFun Humidity and Temperature Sensor Breakout - Si7021](https://www.sparkfun.com/products/13763)
- [SparkFun Humidity and Temperature Sensor Breakout - SHT15](https://www.sparkfun.com/products/13683)
- [SparkFun Humidity and Temperature Sensor Breakout - HIH6130](https://www.sparkfun.com/products/11295)
- [SparkFun Humidity sensor - HH10D](https://www.sparkfun.com/products/10239)
- [SparkFun Humidity Sensor Breakout - HIH-4030](https://www.sparkfun.com/products/9569)
- [Adafruit Humidity and Temperature Sensor - SHT15 Breakout - SHT15](https://www.adafruit.com/products/1638)
- [Adafruit DHT22 temperature-humidity sensor + extras](https://www.adafruit.com/products/385)
- [Adafruit BME280 I2C or SPI Temperature Humidity Pressure Sensor](https://www.adafruit.com/products/2652)
- [Adafruit AM2302 (wired DHT22) temperature-humidity sensor](https://www.adafruit.com/products/393)
- [Adafruit Sensiron SHT31-D Temperature & Humidity Sensor Breakout](https://www.adafruit.com/products/2857)
- [Adafruit DHT11 basic temperature-humidity sensor + extras](https://www.adafruit.com/products/386)
- [Adafruit HTU21D-F Temperature & Humidity Sensor Breakout Board](https://www.adafruit.com/products/1899)
- [Adafruit AM2315 - Encased I2C Temperature/Humidity Sensor](https://www.adafruit.com/products/1293)
- [Adafruit HDC1008 Temperature & Humidity Sensor Breakout Board](https://www.adafruit.com/products/2635)
- [Adafruit Sensirion Temperature/Humidity Sensor - SHT11](https://www.adafruit.com/products/246)

# Task-Specific Modules
These are modules for a specific task (e.g. beer brewing, power supply testing, etc.).

## Reflow oven controller
- How many temperature inputs?
- How many control outputs?
- What else is needed?

**Use cases**

**Related modules and resources**

## Weather station
There are a number of weather stations out there. Let's interface with them. What would it take?

**Use cases**
- Monitor local weather data

**Related modules and resources**
- [SparkFun Weather Meters](https://www.sparkfun.com/products/8942)
- [SparkFun Weather Shield](https://www.sparkfun.com/products/12081)
- [SparkFun Atmospheric Sensor Breakout - BME280](https://www.sparkfun.com/products/13676)
- [Adafruit Anemometer Wind Speed Sensor w/Analog Voltage Output](https://www.adafruit.com/products/1733)

# Reference Material
This page lists resources we can use for various sensors.

## Geiger Counter
- [SparkFun Geiger Tube](https://www.sparkfun.com/products/8875)
- [SparkFun Geiger Counter](https://www.sparkfun.com/products/11345)
- [Adafruit Geiger Counter Kit Case](https://www.adafruit.com/products/561)
- [Adafruit Geiger Counter Kit - Radiation Sensor](https://www.adafruit.com/products/483)

## PIC Module
People love using PIC microcontrollers. We can make a full sized module that has a PIC microcontroller that interfaces with the main board and a breakout header along the top edge. We should get some input from PIC users on what they think would be useful. I've [posted an issue](https://github.com/PaxInstruments/armwiz-board/issues/29).

#
#
#
#
#
#
#
#

## Bio Medical / Biometric
- [SparkFun MyoWare Muscle Sensor Development Kit](https://www.sparkfun.com/products/13772)
- [SparkFun MyoWare Muscle Sensor](https://www.sparkfun.com/products/13723)
- [SparkFun Single Lead Heart Rate Monitor - AD8232](https://www.sparkfun.com/products/12650)
- [SparkFun Pulse Sensor](https://www.sparkfun.com/products/11574)
- [SparkFun BITalino - BioMedical Development Kit](https://www.sparkfun.com/products/12750)
- [SparkFun Biomedical Sensor Pad (10 pack)](https://www.sparkfun.com/products/12969)
- [SparkFun Polar Heart Rate Monitor Interface](https://www.sparkfun.com/products/8661)

## Sound and voice
- [SparkFun EasyVR Shield 3.0 - Voice Recognition Shield](https://www.sparkfun.com/products/13316)
- [SparkFun Sound Detector](https://www.sparkfun.com/products/12642)
- [SparkFun MEMS Microphone Breakout - INMP401 (ADMP401)](https://www.sparkfun.com/products/9868)
- [SparkFun Electret Microphone Breakout](https://www.sparkfun.com/products/12758)
- [SparkFun MEMS Microphone - INMP401 (ADMP401)](https://www.sparkfun.com/products/10028)
- [Adafruit Electret Microphone - 20Hz-20KHz Omnidirectional](https://www.adafruit.com/products/1064)
- [Adafruit Wired Miniature Electret Microphone](https://www.adafruit.com/products/1935)
- [Adafruit Silicon MEMS Microphone Breakout - SPW2430](https://www.adafruit.com/products/2716)
- [Adafruit Electret Microphone Amplifier - MAX9814 with Auto Gain Control](https://www.adafruit.com/products/1713)
- [Adafruit Electret Microphone Amplifier - MAX4466 with Adjustable Gain](https://www.adafruit.com/products/1063)

## Distance / motion
- [SparkFun PIR Motion Sensor (JST)](https://www.sparkfun.com/products/13285)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ1](https://www.sparkfun.com/products/639)
- [SparkFun ZX Distance and Gesture Sensor](https://www.sparkfun.com/products/12780)
- [SparkFun ToF Range Finder Sensor - VL6180](https://www.sparkfun.com/products/12785)
- [SparkFun Infrared Proximity Sensor Short Range - Sharp GP2Y0A41SK0F](https://www.sparkfun.com/products/12728)
- [SparkFun Infrared Proximity Sensor Long Range - Sharp GP2Y0A02YK0F](https://www.sparkfun.com/products/8958)
- [SparkFun Infrared Proximity Sensor - Sharp GP2Y0A21YK](https://www.sparkfun.com/products/242)
- [SparkFun Vernier Sensor - Motion Detector](https://www.sparkfun.com/products/12875)
- [SparkFun Vernier Sensor - Photogate](https://www.sparkfun.com/products/12876)
- [SparkFun MEMS Microphone - INMP401 (ADMP401)](https://www.sparkfun.com/products/10028)
- [SparkFun RGB and Gesture Sensor - APDS-9960](https://www.sparkfun.com/products/12787)
- [SparkFun Ultrasonic Range Finder - XL-MaxSonar-EZ0](https://www.sparkfun.com/products/9491)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ3](https://www.sparkfun.com/products/8501)
- [SparkFun Ultrasonic Range Finder - HRLV-MaxSonar-EZ0](https://www.sparkfun.com/products/11307)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ2](https://www.sparkfun.com/products/8503)
- [SparkFun Ultrasonic Range Finder - XL-MaxSonar-EZ4](https://www.sparkfun.com/products/9495)
- [SparkFun Ultrasonic Range Finder - XL-MaxSonar-WR1](https://www.sparkfun.com/products/9496)
- [SparkFun Ultrasonic Range Finder - HRXL-MaxSonar-WR](https://www.sparkfun.com/products/11724)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ4](https://www.sparkfun.com/products/8504)
- [SparkFun Ultrasonic Range Finder - HRLV-MaxSonar-EZ1](https://www.sparkfun.com/products/11308)
- [SparkFun Ultrasonic Range Finder - HRLV-MaxSonar-EZ4](https://www.sparkfun.com/products/11309)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ2](https://www.sparkfun.com/products/8503)
- [SparkFun Ultrasonic Range Finder - XL-MaxSonar-EZ3](https://www.sparkfun.com/products/9494)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ0](https://www.sparkfun.com/products/8502)
- [SparkFun ToF Range Finder Breakout - VL6180](https://www.sparkfun.com/products/12784)
- [Adafruit Maxbotix Ultrasonic Rangefinder - LV-EZ1 - LV-EZ1](https://www.adafruit.com/products/172)
- [Adafruit Maxbotix Ultrasonic Rangefinder - LV-EZ4 - LV-EZ4](https://www.adafruit.com/products/982)
- [Adafruit Maxbotix Ultrasonic Rangefinder - HR-USB-EZ1 - MB1413](https://www.adafruit.com/products/1343)
- [Adafruit Maxbotix Weather-Resistant Ultrasonic Rangefinder - MB7092 XL-MaxSonar-WRMA1](https://www.adafruit.com/products/1137)
- [Adafruit Melexis Contact-less Infrared Sensor - MLX90614 5V](https://www.adafruit.com/products/1748)
- [Adafruit Maxbotix Ultrasonic Rangefinder - HRLV-EZ0 - HRLV-EZ0](https://www.adafruit.com/products/983)
- [Adafruit Maxbotix Ultrasonic Rangefinder - HRLV-EZ4 - HRLV-EZ4](https://www.adafruit.com/products/985)
- [Adafruit Maxbotix Ultrasonic Rangefinder - LV-EZ2 - LV-EZ2](https://www.adafruit.com/products/980)
- [Adafruit Maxbotix Ultrasonic Rangefinder - HRLV-EZ1 - HRLV-EZ1](https://www.adafruit.com/products/984)
- [Adafruit Maxbotix Ultrasonic Rangefinder - LV-EZ0 - LV-EZ0](https://www.adafruit.com/products/979)
- [Adafruit Maxbotix Ultrasonic Rangefinder - LV-EZ3 - LV-EZ3](https://www.adafruit.com/products/981)

## Other Stuff
- [Adafruit 9-DOF Absolute Orientation IMU Fusion Breakout - BNO055](https://www.adafruit.com/products/2472)
- [SparkFun FLiR Dev Kit](https://www.sparkfun.com/products/13233)
- [SparkFun HMC6343 Breakout](https://www.sparkfun.com/products/12916)
- [SparkFun Dissolved Oxygen Kit](https://www.sparkfun.com/products/11194)
- [SparkFun Vernier Interface Shield](https://www.sparkfun.com/products/12858)
- [SparkFun Sensor Cable - Electrode Pads (3 connector)](https://www.sparkfun.com/products/12970)
- [NeuroSky Mindwave Mobile](https://www.sparkfun.com/products/12805)
- [SparkFun Hall-Effect Current Sensor Breakout - ACS712](https://www.sparkfun.com/products/8882)
- [SparkFun Hall Effect Sensor - US1881](https://www.sparkfun.com/products/9312)
- [SparkFun Line Sensor Breakout - QRE1113 (Analog)](https://www.sparkfun.com/products/9453)
- [SparkFun Electrical Conductivity Kit](https://www.sparkfun.com/products/12908)
- [SparkFun Geophone - SM-24](https://www.sparkfun.com/products/11744)
- [SparkFun Piezo Vibration Sensor - Large](https://www.sparkfun.com/products/9196)
- [Adafruit Piezo Buzzer - PS1240](https://www.adafruit.com/products/160)
- [Adafruit Large Enclosed Piezo Element w/Wires](https://www.adafruit.com/products/1739)
- [SparkFun SoftPot Membrane Potentiometer - 500mm](https://www.sparkfun.com/products/8681)
- [SparkFun Tilt Sensor - AT407](https://www.sparkfun.com/products/10289)
- [SparkFun Magnetic Door Switch Set](https://www.sparkfun.com/products/13247)
- [SparkFun Coulomb Counter Breakout - LTC4150](https://www.sparkfun.com/products/12052)
- [SparkFun RedBot Sensor - Mechanical Bumper](https://www.sparkfun.com/products/11999)
- [SparkFun UDB5 - PIC UAV Development Board](https://www.sparkfun.com/products/11703)
- [SparkFun H2OhNo! ATtiny Dev Board / Water Alarm](https://www.sparkfun.com/products/12069)
- [Adafruit TSL2561 Digital Luminosity/Lux/Light Sensor Breakout](https://www.adafruit.com/products/439)
- [Adafruit Plastic Water Solenoid Valve - 12V - 1/2" Nominal](https://www.adafruit.com/products/997)
- [Adafruit Fast Vibration Sensor Switch (Easy to trigger)](https://www.adafruit.com/products/1766)
- [Adafruit PIR (motion) sensor](https://www.adafruit.com/products/189)
- [Adafruit TSL2591 High Dynamic Range Digital Light Sensor](https://www.adafruit.com/products/1980)
- [Adafruit Small Enclosed Piezo w/Wires](https://www.adafruit.com/products/1740)
- [Adafruit Hall effect sensor - US5881LUA](https://www.adafruit.com/products/158)
- [Adafruit Rotary Encoder + Extras](https://www.adafruit.com/products/377)
- [Adafruit 10K Precision Epoxy Thermistor - 3950 NTC](https://www.adafruit.com/products/372)
- [Adafruit Medium Vibration Sensor Switch](https://www.adafruit.com/products/2384)
- [Adafruit Short Flex Sensor](https://www.adafruit.com/products/1070)
- [Adafruit MiCS5524 CO, Alcohol and VOC Gas Sensor Breakout](https://www.adafruit.com/products/3199)
- [Adafruit Magnetic contact switch (door sensor)](https://www.adafruit.com/products/375)
- [Adafruit Square Force-Sensitive Resistor (FSR) - Interlink 406](https://www.adafruit.com/products/1075)
- [Adafruit 10-DOF IMU Breakout - L3GD20H + LSM303 + BMP180](https://www.adafruit.com/products/1604)
- [Adafruit Tilt ball switch](https://www.adafruit.com/products/173)
- [Adafruit GA1A12S202 Log-scale Analog Light Sensor](https://www.adafruit.com/products/1384)
- [Adafruit VCNL4010 Proximity/Light sensor](https://www.adafruit.com/products/466)
- [Adafruit Slow Vibration Sensor Switch (Hard to trigger)](https://www.adafruit.com/products/1767)
- [Adafruit Potentiometer Knob - Soft Touch T18 - White](https://www.adafruit.com/products/2047)
- [Adafruit Adafruit ALS-PT19 Analog Light Sensor Breakout](https://www.adafruit.com/products/2748)
- [Adafruit Long Flex sensor](https://www.adafruit.com/products/182)
- [Adafruit Brass Liquid Solenoid Valve - 12V - 1/2 NPS](https://www.adafruit.com/products/996)
- [Adafruit 9-DOF IMU Breakout - L3GD20H + LSM303](https://www.adafruit.com/products/1714)
- [Adafruit L3GD20H Triple-Axis Gyro Breakout Board - L3GD20/L3G4200 Upgrade - L3GD20H](https://www.adafruit.com/products/1032)
- [Adafruit Sensor pack 900](https://www.adafruit.com/products/176)
- [Adafruit Sharp GP2Y0D810Z0F Digital Distance Sensor with Pololu Carrier - GP2Y0D810Z0F](https://www.adafruit.com/products/1927)
- [Adafruit Linear SoftPot (Ribbon Sensor) - 100mm](https://www.adafruit.com/products/178)
- [Adafruit Soil Temperature/Moisture Sensor - SHT10](https://www.adafruit.com/products/1298)
- [Adafruit Extra-long force-sensitive resistor (FSR) - Interlink 408](https://www.adafruit.com/products/1071)
- [Adafruit Chirp! The Plant Watering Alarm](https://www.adafruit.com/products/1965)
- [Adafruit Foot switch](https://www.adafruit.com/products/423)
- [Adafruit DIY Sensor Film Kit - 4x6" Small Kit](https://www.adafruit.com/products/1917)
- [Adafruit PJRC Prop Shield with Motion Sensor for Teensy 3.2 and Teensy-LC](https://www.adafruit.com/products/3085)
- [Adafruit Leap Motion Controller with SDK](https://www.adafruit.com/products/2106)

## ITEM
**Use cases**
**Related modules and resources**