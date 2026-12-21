Engineering Design Log

01- project overview
  objective is to build 5-axis robotic arm whilst also learning and integrating the mechanical design,
  electronics, embedded programming and inverse kinematics

02- electronics validation
  initially, the servos did not respond to any code whatsoever. Therefore, I tested them incrementally with a homemade 5v10a powersupply converted from
  an old HP laptop charger undervolted using a buck converter to finally reach the correct amount of energy needed 
  Results:
    ESP32-S3 program execution confirmed.
    PCA9685 I2C communication established.
    Power supply output measured at approximately 5.07 V.
    Three servos successfully operated simultaneously without mechanical load.

03- Current Base dimensions
  stationary base - Ø160 × 6 mm
  bearing housing outer diameter - 145 mm
  housing height - 48mm
  supporting shoulder height - 35mm
  bearing seat diamter 125.3mm
  6820zz bearing  100x125x13 mm
  retaining ring thickness 4mm
  fasteners for it ^^ - x6 M3 screw
  bolt circle diamter - 135mm
  
^^These at the moment are prototype dimensions. Printed tolerances, bearing race clearance and structural performance require experimental verification.

05- Next development stage
  complete brass insert mounting holes
  design rotating platform and servo coupling
  make and validate base
  calculate the torque requirements for the shoulder and elbow joints
