# Contents
This page contains a list and description of every program within the TeamCode folder.
Depending on the documentation contained within each program their descriptions here may reference that documentation.
## [DoubleMathKing](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DoubleMathKing.java)
_Tele-Op_

Contains a basic functioning drive train control.

_Requires Mapping_: motor1, motor2, motor3, and motor4.
## [DoubleMathKingGyro](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DoubleMathKingGyro.java)
_Tele-Op_

Contains a more complicated experimental drive train control with artificial acceleration and angle compensation.

_Required Mapping_: motor1, motor2, motor3, motor4, and gyro.
## [Drive Now](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DriveNow.java)
_Tele-Op/D_

An antiquated drive train control scheme. Currently inoperable and used ad hoc for mapping. A more proper mapping program is needed.

_Required Mapping_: motor1, motor2, motor3, and motor4.
## [Gyro Test](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/GyroTest.java)
_Tele-Op_

A test for the integrating gyro scope. Will include heading reset.

_Required Mapping_: gyro
## [MFC](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/MFC.java#L7)
_Tele-Op/D_

Depreciated Omni-directional control mapping. Utilized arctangent and angles from (0, 360) to determine 1 of 8 sectors for eight directional movement. Replaced by DoubleMathKing due to simplicity.

_Required Mapping_: motor1, motor2, motor3, and motor4
## [RegisterOpModes](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RegisterOpModes.java)
_Op Mode Management_

Manual Op-Mode registration is handled here.
## [TeamBoolean](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/TeamBoolean.java)
_Tele-Op/D_

Similar solution to MFC but far simpler, utilizing signage and value of x and y to determine quadrant or axis. Would require correct mapping as the boolean is properly intact.
_Required Mapping_: motor1, motor2, motor3, and motor4.
## [TouchTest](https://github.com/Giantlightbulb/Pixel-Logic-Robotics-Programming/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/TouchTest.java)
_Tele-Op_

Touch test for the touch sensor.
_Required Mapping_: digitaltouch.
