Harmonia is a small-scale research submarine being developed and built by Masters of Marine Engineering students at the University of Adelaide, as part of the research project component of their course.  This wiki is intended to document the software code used to operate the submarine and also record details about the construction, and outline research uses of the submarine.

Harmonia is 1.2m long and is based on a submarine kit developed for the [Subs in Schools](https://rea.org.au/programs/subs-in-schools/) program. The kit has been extended and the control system extensively modified to include numerous sensors including pressure sensors, leak sensors, IMU, RPM, power (voltage and current), real time clock, RF communication, SD card reader/writer and is managed by an Arduino Mega microcontroller with bluetooth (Bluno) as well as an Arduino Leonardo which acts as a slave and collects sensor data from the aft section of the pressure hull.

A ground up control system is being developed for the on-board microcontroller using C++ in Visual Studio with the vMicro plugin. This will be supported by desktop control software (written in C#) that will both send control commands to the submarine as well as receive the sensor data in real time via the RF transceiver. The received data will be inserted into a PostgreSQL database with Timescale plugin. The entire system forms part of a digital twin environment that is being developed and tested as part of the research project.


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/eugen/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/eugen/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



metadata_id | data_notes | source_type | source_desc | data_label | data_unit | expected_min_value | expected_max_value
-- | -- | -- | -- | -- | -- | -- | --
17 | battery pushrod position (0-100) | 1 | Battery pot. pushrod position | BatteryPosition |   | 0 | 100
18 | air bag pressure in PSI | 1 | Ait bag pressure as recorded by adafruit pressure sensor | AirBagPressure | hPa |   |  
19 | pressure reading from external   pressure sesnor | 1 | Bar02 Ultra High Resolution 10m Depth/Pressure Sensor | WaterPressure | hPa |   |  
20 | distance from range finder to   sub | 2 | DFRobot Distance Sensor (50m/80m) | Range | m |   |  
21 | pump status +ve value means   inflating, -ve value means deflating | 3 | the current pump value | PumpStatus |   | -255 | 255
22 | main motor throttle +ve means   forward propellor direction -ve means reverse prop direction | 3 | current throttle value | MainMotorThrottle |   |   |  
23 | power meter bus voltage | 1 | bus voltage as measured by ina219 power sensor | BusVoltage |   |   |  
24 | power meter shunt voltage | 1 | shunt voltage as measured by ina219 power sensor | ShuntVoltage |   |   |  
25 | power meter current in mA | 1 | current as measured by ina219 power sensor located between battery and   ESC | Current |   |   |  
26 | power meter power value in mW | 1 | power as measured by ina219 power sensor located between battery and ESC | Power |   |   |  
13 | RTC datetime as zulu time | 1 | RTC time comes from the (Gravity: I2C SD2405 RTC Module) | Datetime |   |   |  
1 | depth reading from external   pressure sesnor | 1 | Bar02 Ultra High Resolution 10m Depth/Pressure Sensor | Depth |   |   |  
2 | fwd leak sensor - digital mode   recording 0 for no water and 1 for water | 1 | Grove - Water Sensor (Seeed Studio) | LeakFwd |   | 0 | 1
3 | aft leak sensor - digital mode   recording 0 for no water and 1 for water | 1 | Grove - Water Sensor (Seeed Studio) | LeakAft |   | 0 | 1
4 | FSM software control state | 3 | Control state as recorded by onboard microcontroller | StateActual |   |   |  
5 | control command issued by remote | 4 | HarmoniaRemote - user initiated command | StateSet |   |   |  
7 | RPM of main motor | 1 | Hall effect sensor and magnet | RPM |   | 0 | 20000
10 | internal air pressure | 1 | Pressure sensor spl06-007 | InternalPressure |   |   |  
11 | internal temperature aft PH | 1 | Pressure sensor spl06-007 | InternalTempAft | C |   |  
12 | internal temperature fwd PH | 1 | IMU | InternalTempFwd | C |   |  
14 | x orientation (heading) | 1 | IMU | Heading | degrees |   |  
15 | y orientation (pitch) | 1 | IMU | Pitch | degrees |   |  
16 | z orientation (roll) | 1 | IMU | Roll | degrees |   |  
27 | calculated dive rate - only   available in static trim mode | 1 | dive rate during static trim | DiveRate | cm/s | -5 | 5



</body>

</html>


[[https://user-images.githubusercontent.com/25494253/210119342-586aaa83-51d0-4d38-9862-64524e6e1410.png | width=350px]]
