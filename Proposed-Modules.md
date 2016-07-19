

# Quantity-Specific Modules
Discrete modules for measuring a specific type of quantity (temperature, distance, etc.). Some modules are best suited to have a sensor mounted directly on the module PCB while others are best suited for mounting on the end of a cable.

## Extension board
It may be desirable to externally mount a module. We can make a PCB and enclosure onto which a module can be mounted. The PCB and module can fit in a small enclosure. The PCB will have a connector and cable that can connect to the main device. an adapter module can be mounted in the main device to connect to the cable and pass signals from the cable to the host device. An alternative is to make both an internally mounted device and an externally device.

**Use cases**
- A UV light sensor is mounted on a module PCB. The module is connected via an extension cable and mounted outdoors to measure sunlight while the main device is indoors for observation.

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

## Camera Module
The camera module consists of a CMOS or other array and optical element.

**Use cases**
- Camera
- Motion detector
- Color detector

**Related modules and resources**
- [SparkFun CMOS Camera Module - 728x488](https://www.sparkfun.com/products/11745)
- [SparkFun LinkSprite JPEG Color Camera TTL Interface - Infrared](https://www.sparkfun.com/products/11610)

## UV Sensor
This is a simple UV sensor. The sensor should be exposed on the outside of the enclosure. It is possible to have a sensor on the end of a cable that interfaces with the module board. This way the sensor can be mounted on a surface other than the enclosure.

**Use cases**
- Monitor outdoor UV light exposure
- Monitor UV exposure of reptiles and other animals in a terrarium

**Related modules and resources**
- [SparkFun UV Sensor Breakout - ML8511](https://www.sparkfun.com/products/12705)

## RGB Sensor
SMD component that outputs data based on the presence of light throughout the visible spectrum.

**Use cases**
- Machine to sort different colored marbles or other objects
- Detect a specific color in a specific part of a TV screen to confirm presence of a logo

**Related modules and resources**
- [SparkFun RGB Light Sensor - ISL29125](https://www.sparkfun.com/products/12829)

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

## Photo Event Detector
This module is designed to output an pulse or other digital signal to indicate an event has occurred. This is in contrast to a sensor like photocell that outputs an analog signal. An example implementation might be a photo cell connected to a voltage detector that outputs a signal when photocell voltage reaches a certain threshold.

**Use case**
- Act as an optical encoder
- Use two detectors and a timer to determine an objects average speed between the two detectors

**Related modules and resources**
- [SparkFun Photo Interrupter - GP1A57HRJ00F](https://www.sparkfun.com/products/9299)
- [SparkFun Photo Interrupter Breakout Board - GP1A57HRJ00F](https://www.sparkfun.com/products/9322)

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
- [SparkFun Alcohol Gas Sensor - MQ-3](https://www.sparkfun.com/products/8880)
- [SparkFun Hydrogen Gas Sensor - MQ-8](https://www.sparkfun.com/products/10916)
- [SparkFun Carbon Monoxide Sensor - MQ-7](https://www.sparkfun.com/products/9403)

## pH Sensor
This may be complex enough to require a full sized module.

**Use cases**
- Monitor a chemical process (e.g. biomedical, etc.)
- Check aquarium water quality

**Related modules and resources**
- [SparkFun pH Sensor Kit](https://www.sparkfun.com/products/10972)

## Load Sensor
This is a module to interface with a load sensor, which measures force.

**Use cases**
- Scale for weighing objects

**Related modules and resources**
- [SparkFun SparkFun Load Cell Amplifier - HX711](https://www.sparkfun.com/products/13230)
- [SparkFun Force Sensitive Resistor 0.5"](https://www.sparkfun.com/products/9375)
- [SparkFun Force Sensitive Resistor - Small](https://www.sparkfun.com/products/9673)
- [SparkFun Load Cell - 200kg, Disc (TAS606)](https://www.sparkfun.com/products/13332)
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
- [SparkFun SoftPot Membrane Potentiometer - 200mm](https://www.sparkfun.com/products/8679)
- [SparkFun Flexiforce Pressure Sensor - 1lb.](https://www.sparkfun.com/products/8713)
- [SparkFun Piezo Vibration Sensor - Large with Mass](https://www.sparkfun.com/products/9197)
- [SparkFun Touch Potentiometer](https://www.sparkfun.com/products/13144)
- [SparkFun Capacitive Touch Keypad - MPR121](https://www.sparkfun.com/products/12017)
- [SparkFun Electret Microphone](https://www.sparkfun.com/products/8635)
- [SparkFun Piezo Vibration Sensor - Small Vertical](https://www.sparkfun.com/products/9199)
- [SparkFun Piezo Vibration Sensor - Small Horizontal](https://www.sparkfun.com/products/9198)
- [SparkFun Capacitive Touch Sensor Controller - MPR121QR2](https://www.sparkfun.com/products/9604)
- [SparkFun Piezo Element](https://www.sparkfun.com/products/10293)
- [SparkFun Capacitive Touch Sensor Breakout - MPR121](https://www.sparkfun.com/products/9695)
- [SparkFun Flexiforce Pressure Sensor - 25lbs.](https://www.sparkfun.com/products/8712)
- [SparkFun SoftPot Membrane Potentiometer - 50mm](https://www.sparkfun.com/products/8680)
- [SparkFun Touch Shield](https://www.sparkfun.com/products/12013)
- [SparkFun Pressure Sensor Breakout - MS5803-14BA](https://www.sparkfun.com/products/12909)
- [SparkFun Flexiforce Pressure Sensor - 100lbs.](https://www.sparkfun.com/products/8685)

## Soil Moisture

**Use cases**
- Monitor the moisture level of a house plant

**Related modules and resources**
- [SparkFun Soil Moisture Sensor](https://www.sparkfun.com/products/13322)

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

## Barometric Pressure

**Use cases**

**Related modules and resources**
- [SparkFun Barometric Pressure Sensor Breakout - BMP180](https://www.sparkfun.com/products/11824)
- [SparkFun Barometric Sensor Breakout - T5403](https://www.sparkfun.com/products/12039)
- [SparkFun Barometric Pressure Sensor Breakout - MPL115A1](https://www.sparkfun.com/products/9721)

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

## Barcode Scanner

**Use cases**

**Related modules and resources**

## Encoders
Rotary and linear encoders. Each module port has at least two interrupt enabled GPIO pins.

**Use cases**

**Related modules and resources**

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

# Reference Material
This page lists resources we can use for various sensors.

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
- [SparkFun Fingerprint Scanner - TTL (GT-511C3)](https://www.sparkfun.com/products/11792)
- [SparkFun Fingerprint Scanner - 5V TTL (GT-511C1R)](https://www.sparkfun.com/products/13007)
- [SparkFun Polar Heart Rate Monitor Interface](https://www.sparkfun.com/products/8661)

## Sound
- [SparkFun Sound Detector](https://www.sparkfun.com/products/12642)
- [SparkFun MEMS Microphone Breakout - INMP401 (ADMP401)](https://www.sparkfun.com/products/9868)
- [SparkFun Electret Microphone Breakout](https://www.sparkfun.com/products/12758)
- [SparkFun MEMS Microphone - INMP401 (ADMP401)](https://www.sparkfun.com/products/10028)

## Distance / motion
- [SparkFun PIR Motion Sensor (JST)](https://www.sparkfun.com/products/13285)
- [SparkFun Ultrasonic Range Finder - LV-MaxSonar-EZ1](https://www.sparkfun.com/products/639)
- [SparkFun ZX Distance and Gesture Sensor](https://www.sparkfun.com/products/12780)
- [SparkFun SST Liquid Level Sensor](https://www.sparkfun.com/products/13835)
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


## Other Stuff
- [SparkFun FLiR Dev Kit](https://www.sparkfun.com/products/13233)
- [SparkFun HMC6343 Breakout](https://www.sparkfun.com/products/12916)
- [SparkFun EasyVR Shield 3.0 - Voice Recognition Shield](https://www.sparkfun.com/products/13316)
- [SparkFun Low Current Sensor Breakout - ACS712](https://www.sparkfun.com/products/8883)
- [SparkFun MyoWare LED Shield](https://www.sparkfun.com/products/13688)
- [SparkFun Non-Invasive Current Sensor - 30A](https://www.sparkfun.com/products/11005)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 180A](https://www.sparkfun.com/products/10644)
- [SparkFun Altitude/Pressure Sensor Breakout - MPL3115A2](https://www.sparkfun.com/products/11084)
- [SparkFun Geiger Counter](https://www.sparkfun.com/products/11345)
- [SparkFun Dissolved Oxygen Kit](https://www.sparkfun.com/products/11194)
- [SparkFun Vernier Interface Shield](https://www.sparkfun.com/products/12858)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 90A](https://www.sparkfun.com/products/9028)
- [SparkFun Sensor Cable - Electrode Pads (3 connector)](https://www.sparkfun.com/products/12970)
- [NeuroSky Mindwave Mobile](https://www.sparkfun.com/products/12805)
- [SparkFun Hall-Effect Current Sensor Breakout - ACS712](https://www.sparkfun.com/products/8882)
- [SparkFun Line Sensor Breakout - QRE1113 (Analog)](https://www.sparkfun.com/products/9453)
- [SparkFun Bare Conductive Touch Board](https://www.sparkfun.com/products/13298)
- [SparkFun Electrical Conductivity Kit](https://www.sparkfun.com/products/12908)
- [SparkFun Current Sensor Breakout - INA169](https://www.sparkfun.com/products/12040)
- [SparkFun Geophone - SM-24](https://www.sparkfun.com/products/11744)
- [SparkFun Liquid Level Sensor - 8"](https://www.sparkfun.com/products/10221)
- [SparkFun Capacitive Touch Breakout - AT42QT1010](https://www.sparkfun.com/products/12041)
- [SparkFun Magnetic Door Switch Set](https://www.sparkfun.com/products/13247)
- [SparkFun Piezo Vibration Sensor - Large](https://www.sparkfun.com/products/9196)
- [SparkFun SoftPot Membrane Potentiometer - 500mm](https://www.sparkfun.com/products/8681)
- [SparkFun Load Cell - 10kg, Straight Bar (TAL220)](https://www.sparkfun.com/products/13329)
- [SparkFun Tilt Sensor - AT407](https://www.sparkfun.com/products/10289)
- [SparkFun LinkSprite JPEG Color Camera TTL Interface - 2MP](https://www.sparkfun.com/products/12804)
- [SparkFun ToF Range Finder Breakout - VL6180](https://www.sparkfun.com/products/12784)
- [SparkFun Coulomb Counter Breakout - LTC4150](https://www.sparkfun.com/products/12052)
- [SparkFun RedBot Sensor - Mechanical Bumper](https://www.sparkfun.com/products/11999)
- [SparkFun Optical Dust Sensor - GP2Y1010AU0F](https://www.sparkfun.com/products/9689)
- [SparkFun Hall Effect Sensor - US1881](https://www.sparkfun.com/products/9312)
- [SparkFun AttoPilot Voltage and Current Sense Breakout - 45A](https://www.sparkfun.com/products/10643)
- [SparkFun UDB5 - PIC UAV Development Board](https://www.sparkfun.com/products/11703)
- [SparkFun RedBot Sensor - Wheel Encoder](https://www.sparkfun.com/products/12617)
- [SparkFun H2OhNo! ATtiny Dev Board / Water Alarm](https://www.sparkfun.com/products/12069)
- [SparkFun Geiger Tube](https://www.sparkfun.com/products/8875)
- [SparkFun British Telecom Connector - BTA (female)](https://www.sparkfun.com/products/12753)
- [SparkFun Vernier Sensor - pH Sensor](https://www.sparkfun.com/products/12872)
- [SparkFun British Telecom Connector - BTD (female)](https://www.sparkfun.com/products/12754)