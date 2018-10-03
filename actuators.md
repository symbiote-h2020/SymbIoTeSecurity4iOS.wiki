# What is an actuator?

Actuators are active smart devices, that can turn on/off, or change settings. A simplest example of an actuator is a switch that can be operated via SymbIoTe platform, or a RGB light that can change color via SymbIoTe online interaction. 

# How to use  

For easy interaction with actuators one can use `ActuatorManager` class. Init the object with core interface url. By default the url is set to symbiote-open "https://symbiote-open.man.poznan.pl/coreInterface".

To send a request to an actuator use method `public func sendRequest(_ smartDeviceId: String, capability: Capability, valuesList: [ActuatorsValue])`

# Result

As a result the method posts notification (with `NotificationCenter`) with OK status or error information.

# Input parameters

`smartDeviceId` is unique (eg. "589dc62a9bdddb2d2a7ggab8") and `capability` is the setting user wants to set - both are stored `SmartDevice` class and are required  while listing devices (see [Search resources](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS/wiki/Search-for-Core-Resources)  )

Some devices may have many capabilities therefore we must specify what we are setting.

`valuesList` is the list of setting (the ActuatorsValue class needs name and value) so for example resulting JSON that will be send to change RGB lights will look like:
```
        ["RGBCapability":[
            ["r":5],
            ["g":5],
            ["b":5]
            ]]
```

