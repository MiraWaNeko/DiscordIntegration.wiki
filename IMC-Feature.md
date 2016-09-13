Other mods can use IMC with DiscordIntegration to allow for listening to Discord messages and sending messages to Discord.

## Send message
To send a message to Discord, you send a NBTTagCompound message with the key `sendMessage` to DiscordIntegration.

```java
NBTTagCompound sendDiscordMessageTagCompound = new NBTTagCompound();
sendDiscordMessageTagCompound.setString("message", "Hello Discord");
FMLInterModComms.sendRuntimeMessage(this, "DiscordIntegration", "sendMessage", sendDiscordMessageTagCompound);
```

The message on Discord will be prefixed with `[YourModNameHere]`.

## Listen for events
To begin listening for Discord events, you simply send a string message with the key `registerListener` to DiscordIntegration.

```java
FMLInterModComms.sendRuntimeMessage(this, "DiscordIntegration", "registerListener", "");
```

To stop listening for events, you simply send a string message with the key `unregisterListener`.

```java
FMLInterModComms.sendRuntimeMessage(this, "DiscordIntegration", "unregisterListener", "");
```

## Events
I document the NBTTagCompound in JSON format until I find a better way to document them.

### Chat message
```js
{                              // NBTTagCompound
    "type": "message",         // String
    "user": {                  // NBTTagCompound
        "id": "1234567890",    // String
        "username": "Chikachi" // String
    },
    "message": "Hello World"   // String
}
```