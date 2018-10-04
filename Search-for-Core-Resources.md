# Overview

Create an object of `SearchResourcesManager` in order to be served by Core (search) `let srm = SearchResourcesManager()` providing core interface url. By default the url is set to symbiote-open `"https://symbiote-open.man.poznan.pl/coreInterface"`.

And simply call `getCoreResourcesList` method with dictionary `[String:String]` of search parameters.
The call of `public func getCoreResourcesList(_ params: [String:String])` will start a series of steps like acquisition of security token building of http headers etc. The resulting list of devices is stored in the manager as class property `public var devicesList: [SmartDevice]`. The library will do it automatically but if you need a deeper understanding of the whole process, please reefer to [Security in clinent request](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.1-Security) 

# Input parameters
The search parameters must be provided in for of `[String:String]` dictionary.
The list of possible keys:
```
Query parameters {
         platform_id:           String
         platform_name:         String
         owner:                 String
         name:                  String
         id:                    String
         description:           String
         location_name:         String
         location_lat:          Double
         location_long:         Double
         max_distance:          Int
         observed_property:     [String]
         resource_type: 	String
         should_rank:           Bool
}
```

So for example the following code:
```
let params = ["locationName": "Vienna",
              "platformName": "OpenIoT"]
srm.getCoreResourcesList(params)
```

will result in a query url: `https://symbiote-open.man.poznan.pl/coreInterface/query?platformName=OpenIoT&locationName=Vienna`


# Result

The method creates an array of `SmartDevice` objects
`public var devicesList: [SmartDevice] = []`
The manager keeps this data structures for later use as class public properties. The request is of course asynchronous and other classes are notified about request completed by NotificationCenter

The `SmartDevice` class parse JSON form API and keeps all the data about each SmartDevice 
