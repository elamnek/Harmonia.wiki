Harmonia is a small-scale research submarine being developed and built by Masters of Marine Engineering students at the University of Adelaide, as part of the research project component of their course.  This wiki is intended to document the software code used to operate the submarine and also record details about the construction, and outline research uses of the submarine.

Harmonia is 1.2m long and is based on a submarine kit developed for the [Subs in Schools](https://rea.org.au/programs/subs-in-schools/) program. The kit has been extended and the control system extensively modified to include numerous sensors including pressure sensors, leak sensors, IMU, RPM, power (voltage and current), real time clock, RF communication, SD card reader/writer and is managed by an Arduino Mega microcontroller with bluetooth (Bluno) as well as an Arduino Leonardo which acts as a slave and collects sensor data from the aft section of the pressure hull.

A ground up control system is being developed for the on-board microcontroller using C++ in Visual Studio with the vMicro plugin. This will be supported by desktop control software (written in C#) that will both send control commands to the submarine as well as receive the sensor data in real time via the RF transceiver. The received data will be inserted into a PostgreSQL database with Timescale plugin. The entire system forms part of a digital twin environment that is being developed and tested as part of the research project.

The following is a list of data collected by Harmonia I (at 1Hz):

![image](https://user-images.githubusercontent.com/25494253/221802629-0ba64ef8-20b0-4dab-ac4e-fd303bf68538.png)



The following diagram shows a high-level Digital Twin architecture:

[[https://user-images.githubusercontent.com/25494253/210119342-586aaa83-51d0-4d38-9862-64524e6e1410.png | width=250px]]
