

The library tries to be as similar as possible to the [java/android version of the SymbIoTeSecurity](https://github.com/symbiote-h2020/SymbIoTeSecurity)
The class SecurityHandler has the same methods with the same names of parameters

# Requirements 
## Swift
`swift version >= 3.2`

`ios deployment target >= 10.0`

## Tools
`CocoaPods Manager`

`XCode`


# Installation
SymbIoTeSecurity4iOS is available through CocoaPods. To install it, simply add the following line to Podfile in your workspace:

`pod 'SymbioteIosUtils' `

and run 
`pod install` command

Note: CocoaPod Manager will automatically install [SymbioteIosUtils](https://github.com/symbiote-h2020/SymbioteIosUtils/wiki) library.


# Functionalities

This library is derived from  [SymbIoTeSecurity java library](https://github.com/symbiote-h2020/SymbIoTeSecurity) and [SymbIoTeSecurity for Android](https://github.com/symbiote-h2020/SymbIoTeSecurity4Android) and tries to mimics their functionality as similar as possible.
 
The structure and syntax of Swift is completely different than java syntax, nevertheless we put a lot of effort to keep the usage coherent over all platforms. Therefore all the public functions in `SecurityHandler` have the same name (and names of the parameters are the same) and behavior is as similar as possible as in java/android version of the security library.

Therefore one can check [SymbIoTeSecurity java library documentation](https://github.com/symbiote-h2020/SymbIoTeSecurity) for deeper understanding of security protocols used in the SymbIoTe project 


# How to use

[init](/init)
[home token](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS/wiki/HomeToken)

//TODO .....