Request a token
`let coreToken = aamClient.getGuestToken()`


It is easier to Prepare a method to build a request header

`    public func makeXAuth1CoreRequestHeader() -> String {
        let json = JSON(
            ["token":coreToken,
             "authenticationChallenge":"",
             "clientCertificate":"",
             "clientCertificateSigningAAMCertificate":"",
             "foreignTokenIssuingAAMCertificate":""
            ]
        )
        
        log(json.rawString(options: []))
        return json.rawString(options: []) ?? "couldn't build request json"
    }`

request via http GET

`    func makeRequestForCoreObservations(_ forDeviceId: String!) -> NSMutableURLRequest? {
        if let devId = forDeviceId {
            let strUrl =  "\(GlobalSettings.coreRapSensorAdressTamplate)/rap/Sensor('\(devId)')/Observations"
           
            log(strUrl)
            let url = URL(string: strUrl)
            let request = NSMutableURLRequest(url: url!)
            request.httpMethod = "GET"
            request.setValue("\(DateTime.Now.unixEpochTime()*1000)", forHTTPHeaderField: "x-auth-timestamp")
            request.setValue("1", forHTTPHeaderField: "x-auth-size")
            request.setValue(GuestTokensManager.shared.makeXAuth1CoreRequestHeader(), forHTTPHeaderField: "x-auth-1")
            
            return request
        }
        else {
            return nil
        }
    }`