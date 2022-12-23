## Abstract
The present development of rain water sensing window is very helpful to protect the interior
of houses as it works automatically by sensing the water. It is particularly very helpful
device to use in rainy season. The concept of sensing rain water to close the window is not
new. It has been developed to use in the automobile sector. But this invention can be use
successfully for domestic purpose. This system can evaluate whether the water particles are
contracting with the window or not and sensing this it will close automatically to protect
the interior of the house.
Key Words : Mechatronics, Water sensing, Window, Rain water.

![image](https://user-images.githubusercontent.com/119474058/209135277-6a42bb9b-9446-4d6b-95b9-068efb355b80.png)




## 1. INTRODUCTION
Nowadays, so many advanced equipments are used to make life easier and comfortable. Those
equipments are related with different engineering field (e.g. electrical, mechanical etc.) In order
to protect the household in rainy season, this device has been developed. The field of this work
is mechatronics, which is a combination of mechanical and electronics has had great advancement
in the past few years. Mechatronics is implementing in this development to construct an
automatic controlled commercial window. Hashim et al. [1] tried to develop a new wiper system
to wipe rain water from vehicle’s windscreen. In older system, wiper was used to control
manually and the process of pulling up the wiper was quite difficult. So, objective of their work
was to modify the system by providing automatic wiping system. They developed an automatic
control system by using a Peripheral interface controller and water sensor. Their system could
manage to achieve the aim as it could remove rain water automatically from outside the car. The
rain sensing automatic power window has a rain sensor, a motor operating circuit, a pair of motors
and a driver mechanism for sliding type windows. Powered by 12V DC power from a
transformer, motors have enough torque to move the windows back and forth as required. When
rain falls on the sensor, it sends signals to the circuit. The microcontroller is programmed with
Matlab, which acts as a relay for the circuit that sends signal to the motor driver which gives
power to the motors. The windows are sliding windows with smooth bearings to reduce drag and
74
Guha, Talapatra and Das
friction for proper sliding movement.
The aim of this project was to develop a rain sensing automatic window mechanism for house
hold. This project has been done derived for introducing automatic rain sensing windows of luxury
cars and has been modified for application in commercial house window. The same principle
works for both.
## 2. METHOD OF DEVELOPMENT
The rain sensor is a PCB board having parallel metal strips. Two terminals are connected to the
board, both on separate strips. When water falls on this board the circuit gets completed and it
starts conducting electricity as water acts like a conductor. The rain sensor is a trigger for the
circuit board. When signals are sent to the microcontroller circuit, it sends command to the motor
driver. The microcontroller is connected with a crystal oscillator. The crystal oscillator contains a
piezo electric material such as quartz. The piezo electric crystal vibrates with a frequency of 12
MHz. This vibration is converted into precise electrical signals. These signals reset the internal
clock of the microcontroller.
The motor driver is a microcontroller which can rotate the motor shaft as per requirement
depending on the signals from the microcontroller. The window frame holds a window pane with
ball bearings for smooth movement. Two motors are positioned at the ends of the frame, and
connected to them is a chain or a rope and pulley assembly. The motors are so connected that
they rotate in the some direction i.e. anti-clockwise or clockwise. This, in turn, gives motion to the
chain or rope and pulley assembly. The window pane is connected to the rope or chain such that
motion gained from the rotation of the motor shaft also gives motion to the window pane. Also
to toggle the circuit off, there is a limit switch at the end of the window path, so that when the
window closes, it hits the toggle which breaks the circuit, and thus stops the motors. The most
commonly used rain water sensing window in automotive industry is based on internal reflection.
From the interior an infrared light is beamed with 45° into the windshield. A rain sensor was
constructed by using a PCB (printed circuit board) strip and wires. The PCB strip has parallel
conducting strips connected with two wires.
When rain drops fall on the PCB strip it conducts current through it which completes the circuit.
In this case, the PCB is connected with an Arduino programmed microcontroller. Microcontroller
ATMEL AT89552 used for this project. A voltage regulator controls the range of voltage
fluctuation through the circuit. An L293D dual H bridge motor driver is used to drive the motors
in either direction. A 12 MHz crystal oscillator is used to reset the internal clock of the microcontroller. Diodes are used for unidirectional flow of current, resistors are used for resistance in
circuit for different components and transistors are used as switching device. The circuit is
prepared on a breadboard and switches are provided for manual opening and closing of the
window as per requirement. A 10 rpm DC motor is used for the window pane movement. A limiter
is used at the end of the window to break the circuit when the window reaches the extreme point.
A sensor detects rain droplets and sends signals to the microcontroller. The microcontroller is preprogrammed with Arduino. Signals are sent to the motor driver which acts as a relay to electric
75
Development of a rain water sensing window
motors. Motors operate with rope and pulley mechanism. The window is a sliding mechanism
window. The windows are clamped to the rope at certain points. When the motors rotate, the rope
and pulley mechanism gets into action. This gives closing or opening motion to the window pane.
220V AC power is derived from the household circuit; a transformer converts power to 12V DC
appropriate for the circuit.






|SL.NO | List of electric components| List of mechanical components| Mechanism | Link| name         |
|------|----------------------------|------------------------------|-----------|-----------------|------|
|1| Rain sensor| Thermal sensor|              Linkage mechanism         |    https://www.linkayl.com/automatic-closing-of-your-home-windows-in-case-of-rain/ |  samarth uppin|
|2|Battery|   Foam sheet, Acrylic sheets               |   Hydraulic mechanism          |       https://www.aliexpress.com/item/4000113250263.html         | samarth uppin   |                               
|3|      Buzzer    |  gripper, wheels, clamps              | works on Arduino and Bluetooth             |https://circuitdigest.com/electronic-circuits/automatic-rain-sensing-car-wiper|  saakshi lokhande|                                        
|4|       Arduino uno    |     Actuators            |      based on Arduino and is Bluetooth controlled            |   https://nevonprojects.com/rain-sensing-automatic-car-wiper-project/| shreya      joshi      |                      |                          |                       | 
|5|        Wires ,dc motors    |   linear actuators               |    linear actuator mechanism           |      https://www.youtube.com/watch?v=MIwaS4qhD6w          | jayant nandyal                         |                          |                         |  
|6|   Servo motors         |     Nuts, bolts, aluminum, solar panels are the materials used   |     Gravitational and inertia force of the counter weight mounted mechanism.             | https://youtube.com/watch?v=QXDEisiMZkE&feature=share             |  adarsh hiregoudar                       |                           
|7|power supply 12v -20v,electromagnetic plunger  |  gears, springs, belts, pulleys ,composites                    |       Lorentz force       |     https://youtu.be/Xv3F5ISOHJU              | saakshi lokhande                    |

