## Getting Started
Before using the MagiBridge methods, you must import it on your workspace. You can do it by using jitpack, adding this to your current `build.gradle`:
```
dependencies {
    ...
    compile 'com.github.Eufranio:MagiBridge:api-7-SNAPSHOT'
}

repositories {
    ...
    maven { url 'https://jitpack.io' }
}
```

## Using the event
The [DiscordMessageEvent](https://github.com/Eufranio/MagiBridge/blob/api-7/src/main/java/com/magitechserver/magibridge/events/DiscordMessageEvent.java) is an **cancellable** Event that is fired when MagiBridge is about to proccess an message. 

If you want to change any aspect of the message, first you must check the Type of the message (`event.getMessageType()`) and cast the MessageBuilder (`event.getMessageBuilder()`) to the appropriate implementation (DISCORD_TO_SERVER to ServerMessageBuilder and SERVER_TO_DISCORD to DiscordMessageBuilder).

You can modify the MessageBuilder just fine, and then the message will be sent if the event is not cancelled.

**Example:**
```java
    @Listener
    public void onMessage(DiscordMessageEvent event) {
        if (event.getMessageType() == MessageBuilder.Type.SERVER_TO_DISCORD) {
            DiscordMessageBuilder builder = (DiscordMessageBuilder) event.getMessageBuilder();
            builder.allowEveryone(false);
            builder.useWebhook(false);
        } else if (event.getMessageType() == MessageBuilder.Type.DISCORD_TO_SERVER) {
            event.setCancelled(true);
        }
    }
```