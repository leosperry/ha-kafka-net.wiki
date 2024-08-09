> As of this moment, code in the main branch requires Home Assistant 2024.8 or above.

> Version 8 is not released yet, but will be in the coming days.

Home Assistant release 2024.8 brings with it two significant updates to the Kafka integration. 

First, when home assistant sends state changes to Kafka, it now adds the entity id as the key to the Kafka message. This means that the transformer is no longer required and has been removed from version 8. It also means that your automations will trigger faster (they were already fast). To take full advantage of this, you must upgrade to version 8 of HaKafkaNet. See below for steps to take for upgrading.

Second, the Kafka Integration no longer filters out entities with either an "unknown" or "unavailable" state. For HaKafkaNet, this means that polling home assistant for entities in a bad state is not required. In an upcoming version, the entity tracker will be updated to intercept messages and react accordingly instead of polling Home Assistant. For your automations, it means they can now be triggered when the entity enters a bad state. This means that calls to [state and state change extension methods](https://github.com/leosperry/ha-kafka-net/wiki/State-Extension-Methods) to convert to a strongly typed entity, could fail. To avoid this, use the [Bad()](https://github.com/leosperry/ha-kafka-net/wiki/State-Extension-Methods#bad) method to ensure the state is something your automation can work with.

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
* Restart your HaKafkaNet application

## Optional Cleanup
* Delete your "home_assistant" topic or whichever topic you had previously used in your Kafka integration
* Update your automations to check for bad states.








