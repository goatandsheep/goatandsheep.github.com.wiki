Make sure you have XCode installed, CocoaPods, and various other things.

If having silicone issues:

Run XCode under Rosetta

1. cd ios
2. `pod install`
3. `pod update`

If having silicon issues:

1. `sudo arch -x86_64 gem install ffi`
2. `arch -x86_64 pod repo update`
3. `arch -x86_64 pod install`