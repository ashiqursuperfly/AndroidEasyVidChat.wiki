In order to set your custom STUN TURN server config. You need to create a CustomTURNSTUNConfig Object and set its value before initiating your video call.

**Kotlin**
```kotlin
val config = CustomTURNSTUNConfig(
    turnServerUrl = "turn:your_turn_server_url",
    username = "your_turn_server_user_name",
    credential = "your_stun_server_credential",
    stunServerUrl = "stun:your_stun_server_url"
)

VidChatConfig.customTURNSTUNConfig = config
// setting up custom room server url
VidChatConfig.customRoomServerUrl = "room_server_url"
```
**Java**
```java
CustomTURNSTUNConfig config = new CustomTURNSTUNConfig(
    "turn:your_turn_server_url",
    "your_turn_server_username",
    "your_turn_server_credential",
    "stun:your_stun_server_url"
);

VidChatConfig.INSTANCE.setCustomTURNSTUNConfig(config);
// setting up custom room server url
VidChatConfig.INSTANCE.setCustomRoomServerUrl("room_server_url");
```

**Note: If you feel like, you can improve how this feature works. Check the contributing guide and feel free to contribute. Really appreciate it :D !!**