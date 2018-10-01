This function has 3 forms

`public func getAvailableAams() -> [String:Aam]`
 Returns all AAMs in the system in form of a dictionary `[id:AAM]`
Note: execution of this method waits for the http request to complete  

`public func getAvailableAams(homeAam: Aam) -> [String:Aam]`
If you want to ask information from different homeAAM 
Note: execution of this method waits for the http request to complete  

`public func getAvailableAams(_ aamAddress: String, finished: @escaping ((_ dictOfAams: [String:Aam])->Void)) `
this method use **closures** instead of waiting for http result
