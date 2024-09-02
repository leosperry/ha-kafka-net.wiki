Home Assistant release 2024.8 brings with it two significant updates to the Kafka integration. 

First, when home assistant sends state changes to Kafka, it now adds the entity id as the key to the Kafka message. This means that the transformer is no longer required and has been removed from version 8. It also means that your automations will trigger faster (they were already fast). To take full advantage of this, you must upgrade to version 8 of HaKafkaNet. See below for steps to take for upgrading.

Second, the Kafka Integration no longer filters out entities with either an "unknown" or "unavailable" state. For HaKafkaNet, this means that polling home assistant for entities in a bad state is not required. In an upcoming version, the entity tracker will be updated to intercept messages and react accordingly instead of polling Home Assistant. For your automations, it means they can now be triggered when the entity enters a bad state. If you would like your automations triggered when an entity is in a bad state, you must set the `TriggerOnBadState` property of your automation metadata to true. If your automation casts a state change object to a strongly typed one via one of the extension methods and the `Old` state could not be cast because it was in a bad state, the `Old` property of the state change will be set to `null`.

# Steps to upgrade to version 8
* Stop your HaKafkaNet application
* Locate your kafka configuration in Home Assistant. It should be in one of two places
  - configuration.yaml
  - packages/hakafkanet.yaml
* Set the `topic` to "home_assistant_states" or whichever topic you have previously used as your transformed topic
* Restart Home Assistant
* In your HaKafkaNet application, locate where you configure HaKafkaNet. It should be in one of two places
  - appsettings.json or related environment specific file
  - program.cs if configuring in code
* Remove the transformer configuration or related code.
* Rename the "TransofrmedTopic" node to "KafkaTopic"
* Restart your HaKafkaNet application

## Optional Cleanup
* Delete your "home_assistant" topic or whichever topic you had previously used in your Kafka integration
* Update your automations to check for bad states.

# Steps to upgrade to version 8.1
Version 8.1 updates how the system monitor reports entities in a bad state. The tracker and its associated configuration have been removed. 
Since we no longer need to poll for objects in batch, the signature of ISystemMonitor.BadEntityStateDiscovered has changed from

`Task BadEntityStateDiscovered(IEnumerable<BadEntityState> badStates);`

to

`Task BadEntityStateDiscovered(BadEntityState badState);`






