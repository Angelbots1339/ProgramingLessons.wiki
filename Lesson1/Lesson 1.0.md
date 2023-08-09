## Overview
---
In this lesson you will learn the basics of a single motor system. Initializing and using a [[Talon FX]] motor controller. And connected in [[Simulation]] to a sim [Joystick](https://docs.wpilib.org/en/stable/docs/software/basic-programming/joystick.html) controller

## Table of Contents  
1. [[Lesson 1.0#Part 1.1 initialization]]
2. [[Lesson 1.0#Part 1.2 Configuration]]
3. [[Lesson 1.0#Part 1.3 Control]]
4. [[Lesson 1.0#]]


## Part 1.1: initialization 
___
### Info
To access motors in code we use helpful classes created by vendors to communicate with the motor. These deal with the low level [[CAN bus]] communications allowing us to focus on high level control commands (like moving the motor at a certain speed). For the [[Talon FX]] we will be using the a wrapper class from CTRE's [TalonFX](https://api.ctr-electronics.com/phoenix6/release/java/com/ctre/phoenixpro/hardware/TalonFX.html) class.

The [TalonFX](https://api.ctr-electronics.com/phoenix6/release/java/com/ctre/phoenixpro/hardware/TalonFX.html)controller intakes two parameters in its constructor the `int deviceId` (a unique id set in phoenix tuner to identify each motor on the [[CAN bus]]) and `string canbus` (the string identifier for the [[CAN bus]] that the motor is connected to usually ether the [[roboRIO]] or a [CANivore](https://store.ctr-electronics.com/canivore/)which is given a name in phoenix tuner). Excluding the seconded parameter uses the default  [[CAN bus]] aka the [[roboRIO]].
`new TalonFX(0, "")`

### Task
Create and initialize a TalonFX object with the device id 6 on the [[roboRIO]]'s [[CAN bus]] 
and return the motor in the `getTalonFX1ForTest()` method
```
@Override
  public TalonFX getTalonFXForTest() {
    return ADD MOTOR HERE;
  }
```

### Test
[[How to run tests]]
Expected result
![[Pasted image 20230808114436.png]]

### Tips


<details>
  <summary><h3 ```xml
style="display:inline"
```>Solution</h3></summary>
``` 
public TalonFX motor1 = new TalonFX(6);    
@Override
public TalonFX getTalonFXForTest() {
	// TODO Auto-generated method stub
	return motor1;
}
```
</details>


## Part 1.2: Configuration 
***
### Info
After the inislization  phase comes the configuration phase. This generally still happens pre robot function and runs a set of [[CAN bus]] commands to configure the CAN devices. In the case of a motor controller specifically the Talon FX this can be used to configure many critical features of the talon. 

##### Configs/Configurators 
CTRE devices objects have a `getConfigurator()` method that returns a device-specific `Configurator` object. The `Configurator` is used to retrieve, apply, and factory default the configs of a device. Configs take the form of a device-specific `Configuration` class that group configuration data of devices in a meaningful way. These classes are [Passive Data Structures](https://en.wikipedia.org/wiki/Passive_data_structure). In our case the  `TalonFXConfiguration`, has subgroups of configs such as `MotorOutputConfigs`, or `CurrentLimitsConfigs`.  

##### Applying Configs
Configs can be applied to a device by calling `apply()` on the `Configurator` with a `Configuration` object.
```
TalonFXConfigurator talonFXConfigurator = motor1.getConfigurator();
TalonFXConfiguration talonFxConfigs = new TalonFXConfiguration();

talonFxConfigs.SoftwareLimitSwitch.ForwardSoftLimitEnable = true;
talonFXConfigurator.apply(motorConfigs);
```


##### We will set the following configs:
`TalonFXConfiguration.MotorOutut.Inverted` which sets the desired direction of rotation rotation when given on a positive control value (we will go in to the form of this value more in Part 1.3: Control). 

`TalonFXConfiguration.MotorOutput.NeutralMode` this specific the behavior of a motor when it is not being controlled by the program. And can ether be in `NeutralModeValue.Brake` where will apply increased friction restricting movement of the motor. or `NeutralModeValue.Coast` which does nothing to the shaft and allow free movement.

`TalonFXConfiguration.CurrentLimits` In particular we will edit the `SupplyCurrentLimitEnable`, `SupplyCurrentLimit`, `SupplyCurrentThreshold`,  and `SupplyTimeThreshold` parameters. These allow us to restrict the amount of current used by the motors to protect them from burning out.  When the `SupplyCurrentLimitEnable` is true and the motor current is above the `SupplyCurrentThreshold` it starts a timer if it stays above the limit for the length `SupplyTimeThreshold` then it limits the current to the `SupplyCurrentLimit`. For those interested in the other current limit  [Supply vs Stator](https://www.chiefdelphi.com/t/current-limiting-talonfx-values/374780/10)

### Task
Config the motor to turn clockwise when given a positive input, to restrict movement when its not given an input, and to have a supply current limit of 25 amps a threshold of 40 and a time threshold of 0.1.
### Tips
- Change config params before applying them
- Place your code in the constructor of the subsystem

### Test
[[How to run tests]]
Expected result
![[Pasted image 20230808155512.png]]

<details>
  <summary><h3 ```xml
style="display:inline"
```>Solution</h3></summary>
```
public Drive() {
	TalonFXConfiguration talonFXConfiguration = new TalonFXConfiguration()
	TalonFXConfigurator talonFXConfigurator = motor1.getConfigurator();
	
	talonFXConfiguration.MotorOutput.Inverted = InvertedValue.Clockwise_Positive;
	
	talonFXConfiguration.MotorOutput.NeutralMode = NeutralModeValue.Brake;
	talonFXConfiguration.CurrentLimits.SupplyCurrentLimitEnable = true
	talonFXConfiguration.CurrentLimits.SupplyCurrentLimit = 25;
	talonFXConfiguration.CurrentLimits.SupplyCurrentThreshold = 40;
	talonFXConfiguration.CurrentLimits.SupplyTimeThreshold = 0.1;
	talonFXConfigurator.apply(talonFXConfiguration);}
```
</details>

## Part 1.3: Control
***
### Info
After the motor has been insilized and configure it is ready to be to controlled for and used for its desired system.  At a base level control comes in a few forms. [Duty Cycle](https://en.wikipedia.org/wiki/Duty_cycle) control (In phoinex 5 was percentage based control) esently feeds a percentage of the current buss voltage (current voltage of the battery typically 12 in FRC)(input of -1 -> 1 aka -100% -> 100%). Voltage based control gives the motor a specified voltage limited by the current buss voltage (input of in FRC -12 -> 12). There is also [FOC](https://en.wikipedia.org/wiki/Vector_control_(motor)) based control but is only for Phoinex pro and its classes should be ignored.

##### Open vs Closed loop
Apart from the base level control stated above control methods are separated in to two groups. Open loop where it is a direct use of the base level control above aka a blind input where you just blindly drive the motor without collage of the output. And, Closed loop where you set specified goals for the motor (like a speed or a position) and then the motor takes in info from a rotary sensor and adjusts its input to the motor accordingly based on some [function](https://en.wikipedia.org/wiki/PID_controller) allowing the motor to each the goal. But for now we will just focus on open loop control.

##### Applying a control request
Control takes the for of child class of the abstract class `ControlRequest` the open loop class include `DutyCycleOut` and `VoltageOut`. And can me set using the `setControl` method
```
// Command motor1 to 100% of duty cycle
motor1.setControl(new DutyCycleOut(1.0));
```

##### Simulation 
In a case like this where the lessons are preformed without hardware where simulation can be used instead. In this case the following code can be added after the pervious lessons code in the constructor of the drive system. Replace motor1 with the name of your motor
```
TalonFXSimState motor1SimState = motor1.getSimState();
motor1SimState.setSupplyVoltage(12);
```
[[How to run simulation]]

##### Input
In this case the function `runMotor(double percentOutput)` supply's the direct double output from axis 0 on the joystick on port 0 supply's a -1 to 1 value. This should be the a and d key if you followed the [[How to run simulation]] guide 

### Task
Have the motor run a voltage control request based on axis 0 on the joystick on port 0 with a max of 6 and a min of -6 volts. And check to make sure the motor responds correctly by graphing the output of the motor in simulation.  
[[How to Graph In Simulation]]
Should look like this![[Pasted image 20230809134649.png]]
A: Pressing d key down
B: Pressing no key 
C: pressing a key down 

##### Bonus question: why does the graph spike and then lower?
<details>
  <summary>Answer </summary>
It is the current limiting at work set in part 1.2 
</details>

### Tips
- Remember the units and bounds for the output you get from  `runMotor(double percentOutput)` and the input you need for `VoltageOut`
- Make sure to place the code  
```
runMotor(double percentOutput){
	//HERE
}
```

### Test
[[How to run tests]]
Expected result
![[Pasted image 20230809140502.png]]

<details>
  <summary><h3 ```xml
style="display:inline"
```>Solution</h3></summary>
```
@Override
public void runMotor(double percentOutput) {
	motor1.setControl(new VoltageOut(percentOutput * 6));    
}
```
</details>
## Part 1.4 Signals
***
### Info
The final main interaction with motor controls is receiving information back from the motor from its internal sensors and feedback systems.  This information is sent in status signals from the motor through the [[CAN bus]] on regular intervals(this interval can be individually set for specific signals). There are a few signals we will take a look at. 
`getPosition`: This is the total number of rotation the motor has gone since it was initialized or reset. It is recorded from a internal encoder in the falcon.
`getVelocity`: This is calculated from change in position over time and is given in Rotations per second. (Specifically they use a rolling avg and the paramter can be set in the config)
`getFault_SupplyCurrLimit`: Signals also include stiky faults. A sticky fault is a fault that occurred at one point and may or may not have been resolved since. This includes issues such as overvoltage, over heating, unstable voltage, that might have occerd at some point in the motors powerd lifcylce. In this case `getFault_SupplyCurrLimit` tells you if at any point the the motor triped the supply current limit set in configuration

##### `StatusSignal`
The `StatusSignal` [Java](https://api.ctr-electronics.com/phoenix6/release/java/com/ctre/phoenix6/StatusSignal.html))is a signal object that provides APIs to reach the signals explained above 

The device object provides getters for all available signals. Each getter returns a `StatusSignal` that is typed appropriately for the signal. (aka for talonfx `getPosition`, `getFault_SupplyCurrLimit` )

```
StatusSignal supplyVoltageSignal = m_device.getSupplyVoltage();
```
The value of the signal can be retrieved from the `StatusSignal` by calling `getValue()`.
```
double supplyVoltage = supplyVoltageSignal.getValue();
```

##### Network tables 