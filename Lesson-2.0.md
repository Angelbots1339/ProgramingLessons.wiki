## Overview
---
In this lesson you will learn the basics of Command-Based Programming by creating and running simple autonomous routines. All the code will be done in the `Auto` and `AutoFactory` classes located at `src\main\java\frc\robot\command\s.

#### Command Based
Command-Based Programming is the design pattern we use to structure our robot code. It is based around two core abstractions: Subsystems, which you learned about in [[Lesson-1.0]], and Commands. [Read the WPI Docs to learn more](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html).

>[!info] **Commands**
> **Commands** represent actions the robot can take. Commands run when scheduled, until they are interrupted or their end condition is met. See [Commands](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html#commands) for more info.

>[!info] Subsystems
**Subsystems** represent independently-controlled collections of robot hardware (such as motor controllers, sensors, pneumatic actuators, etc.) that operate together. They allow for more organized and modular code. Subsystems back the resource-management system of command-based: **<ins>only one command can use a given subsystem at the same time</ins>**. 

![[subsystems-and-commands.drawio.svg]]

>[!info] Command Scheduler
The **Command Scheduler** handles everything to do with running commands, such as starting, ending, and interrupting them. It ensures there are no conflicts, so that every subsystem is only running a single command at a time. 

## Table of Contents  
1. [[Lesson-2.0#Part 2.1 initialization]]
2. [[Lesson-2.0#Part 2.2 Configuration]]
3. [[Lesson-2.0#Part 2.3 Control]]
4. [[Lesson-2.0#Part 2.4 Signals]]


## Part 2.1: Creating a Command 
___
### Info

There are lots of convenience features and different ways to create and run commands. If you are curious, you can read the [WPI command based docs](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html).

The first way of creating commands is having a separate file for each one. Take a look in `Auto.java` for an example. There are 4 default methods along with a constructor:

```java
// Called when the command is initially scheduled.
@Override
public void initialize() {}

// Called every time the scheduler runs while the command is scheduled.
@Override
public void execute() {}

// Called once the command ends or is interrupted.
@Override
public void end(boolean interrupted) {} 

// Returns true when the command should end.
@Override
public boolean isFinished() {

return false;

}
```





### Task


### Test
[[How to run tests]]
Expected result

![[Pasted image 20230808114436.png]]

### Tips

<details>
  <summary>Solution</summary>
  
  ```java
public TalonFX motor1 = new TalonFX(6);    
@Override
public TalonFX getTalonFXForTest() {
	// TODO Auto-generated method stub
	return motor1;
}
```
</details>


## Part 2.2: Configuration 
***
### Info

```java
StartEndCommand myCommand = new StartEndCommand();

myCommand.withTimeout(5)
```

### Task

### Tips

### Test
[[How to run tests]]
Expected result

![[Pasted image 20230808155512.png]]

<details>
  <summary>Solution</summary>
  
  ```java
public Drive() {
	TalonFXConfiguration talonFXConfiguration = new TalonFXConfiguration()
	TalonFXConfigurator talonFXConfigurator = motor1.getConfigurator();
	
	talonFXConfiguration.MotorOutput.Inverted = InvertedValue.Clockwise_Positive;
	
	talonFXConfiguration.MotorOutput.NeutralMode = NeutralModeValue.Brake;
	talonFXConfiguration.CurrentLimits.SupplyCurrentLimitEnable = true
	talonFXConfiguration.CurrentLimits.SupplyCurrentLimit = 25;
	talonFXConfiguration.CurrentLimits.SupplyCurrentThreshold = 40;
	talonFXConfiguration.CurrentLimits.SupplyTimeThreshold = 0.1;
	talonFXConfigurator.apply(talonFXConfiguration);
}
```
  
</details>

## Part 2.3: Control
***
### Info


### Task

### Tips

### Test
[[How to run tests]]
Expected result

![[Pasted image 20230809140502.png]]

<details>
  <summary>Solution</summary>
  
  ```java
@Override
public void runMotor(double percentOutput) {
	motor1.setControl(new VoltageOut(percentOutput * 6));    
}
```
</details>

## Part 2.4 Signals
***
### Info


### Task

### Tips


### Test 
[[How to run tests]]

![[Pasted image 20230816131126.png]]

<details>
  <summary>Solution</summary>
  
  ```java
StatusSignal<Double> velocity = motor1.getVelocity();
StatusSignal<Double> position = motor1.getPosition();
StatusSignal<Boolean> currentLimit = motor1.getFault_SupplyCurrLimit();
@Override
public void periodic() {
	velocity.refresh();
	position.refresh();
	currentLimit.refresh();
	
	 SmartDashboard.putNumber("Velocity", velocity.getValue());
	 SmartDashboard.putNumber("Position", position.getValue());SmartDashboard.putBoolean("Current Limit", currentLimit.getValue());
	
	//code from previous lessons
  }
```
</details>


Closing 