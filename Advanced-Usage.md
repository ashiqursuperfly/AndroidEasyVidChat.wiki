Simply starting the activity using the intent returned from 
```kotlin
VidChat.getCallingIntent(requireActivity(),roomID)
```
gives you a pretty basic and functional video call application.

But, there are some other interesting options that you can play around to tweak your video call.
Here's a list of options:
#### Video Resolution
```kotlin
// set any one of the following before calling video call intent
VidChatConfig.videoResolution = VideoResolution._4K
VidChatConfig.videoResolution = VideoResolution.FHD
VidChatConfig.videoResolution = VideoResolution.HD
VidChatConfig.videoResolution = VideoResolution.QVGA
VidChatConfig.videoResolution = VideoResolution.VGA
```
#### Camera FPS
```kotlin
VidChatConfig.cameraFPS = FPSValues._15
VidChatConfig.cameraFPS = FPSValues._30
```

#### Live HUD and Stats
```kotlin
VidChatConfig.displayHUD = true
VidChatConfig.rtcEventLogEnabled = true
VidChatConfig.tracingEnabled = true
VidChatConfig.isDebug = true // for console logging
```

