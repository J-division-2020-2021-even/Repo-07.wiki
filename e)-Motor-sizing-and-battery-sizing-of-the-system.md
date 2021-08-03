# Motor sizing
## 1) Servo motors (robotic arm): 
### F = mg(Co-effient of friction)
### m= mass of the plates= 50g= 0.05kg
### Co-efficient of friction= 0.45
### g= acceleration due to gravity=9.8kg-m/s^2
### F= 0.05×9.8×0.45= 0.2205N
### Torque(T)= F×d/2= 0.55125N-m (where d=0.5)
### Taking the factor of safety= 1.2
### We get, T= 0.11025N-m= 1.125kg-cm
### By refering the specification table, the current drawn would be 650mA
### Specifications of the selected servo motor:
### Operated voltage= 5V
### Stall torque= 1.125kg-m
### Stall current= 650mA
### Model: TowerProSG-90

## 2)DC motors (conveyer belt):
### F=mg(Co-effient of friction)
### m= mass of the belt= 2kgs for 2 motors
### Therefore, for one motors, 1kg
### m= 1kg
### g=acceleration due to gravity= 9.8kg-m/s^2
### F= 1×9.8×0.9=8.82N
### T= F×d/2= 8.82×0.15/2=0.6615N-m  (where d=0.15)
### We know that T= 0.6615×100/9.8kg-cm= 6.75kg-cm
### We take the factor of safety= 1.5
### Therefore, T= 10.125kg-cm
### By refering to the specifications table, 
### Operating voltage= 12V
### Rpm= 10
### Shaft diameter= 6mm
### Torque= 12kg-cm
### Maximum load current= 450mA

# Battery sizing
### Total load currents for servo motor=4(650)= 2600mA= 2.6Amp
### Total load current for DC motor= 2(450)= 900mA= 0.9Amp
### Therefore, an adapter at 5V and at 0.9Amp is used. (Adapter 1)
### And an adapter at 12V and at 2.6Amp is used. (Adapter 2)