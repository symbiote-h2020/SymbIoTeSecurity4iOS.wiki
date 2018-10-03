# Overview

To get observation results from sensors you need to use `ObservationsManager`
Init the object with core interface url. By default the url is set to symbiote-open "https://symbiote-open.man.poznan.pl/coreInterface".

Than simply call `public func getObservations(forDevice: SmartDevice!)` method.
The method requests security token, find the address of observation storage and parse JSONs from API. 

# Input parameters

The input parameter is an object of `SmartDevice` class. To get the list of SmartDevices see [Search for core resources](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS/wiki/Search-for-Core-Resources)  

# Result

The method creates two data containers, a simple array of object type `Observation` and a dictionary where keys are locations of observations:
```
    public var currentObservations: [Observation] = [Observation]()
    public var observationsByLocation: [String: [Observation]] = [String: [Observation]]()
```
The observations manager keeps those data structures for later use as class public properties.
The request is of course asynchronous and other classes are notified about request completed by `NotificationCenter`  



