## Clustering of subsystems:

# identifying the Sub Systems:
* 1.Cargo Movement Unit
* 2.Bluetooth Module Unit.
* 3.Power Supply And Conveyor Unit.

## Interaction Between The Systems

# Cargo Movement Unit:
|Unit|Interaction|Bluetooth Module Unit|Power Supply And Conveyor Unit|
|--|--|--|--|
|Cargo Movement Unit|Material|No|Yes|
|Cargo Movement Unit|Data|No|Yes|
|Cargo Movement Unit|Energy|No|Yes|
 
* cargo Movement Doesn't Need Material
* Lifting The cargo Needs Conveyor  to Transfer The Cargo To Another Place

# Bluetooth Module Unit:
|Unit|Interaction|Cargo Movement Unit|Power Supply And Conveyor Unit|
|--|--|--|--|
|Bluetooth Module Unit|Material|Yes|Yes|
|Bluetooth Module Unit|Data|Yes|No|
|Bluetooth Module Unit|Energy|No|Yes|

* Bluetooth Module Is Used To Control The DC Motor
* It Is Also Used To Control The Sensors Such As IR And Ultrasonic Sensor

# Power Supply And conveyor Unit
|Unit|Interaction|Bluetooth Module Unit|Power Supply And Conveyor Unit|
|--|--|--|--|
|Cargo Movement Unit|Material|Yes|Yes|
|Cargo Movement Unit|Data|Yes|No|
|Cargo Movement Unit|Energy|No|Yes|

* Energy Must Be Given To Lifter To Lift The Cargo
* Energy Must Be Given To Bluetooth Module To Control DC Motor

 
 

