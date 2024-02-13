Welcome to the ha-kafka-net wiki!

This is where you can find documentation for HaKafkaNet. Please browse the topics on the right side of the page.
## How it works
* Events are streamed from Home Assistant to the `home_assistant` topic. 
* The transformer reads the messages and then adds them to the `home_assistant_states` topic with the entity id set as a key.
  - This allows us to compact the topic and make some assurances about order.
* A second consumer called the state handler reads from `home_assistant_states` topic and caches all state changes exposed by home assistant to Redis.
  - This allows for faster retrieval later and minimizes our application memory footprint. It also allows us to have some knowledge about which events were not handled between restarts and which ones were. The framework will tell your automation about such timings to allow you to handle messages appropriately.
* It then looks for automations which want to be notified.
  - If the entity id of the state change matches any of the `TriggerEntityIds` exposed by your automation, and the timing of the event matches your specified timings, then the `Execute` method of your automation will be called with a new `Task`.
* It is up to the consumer to handle any errors. The framework prioritizes handling new messages speedily over tracking the state of individual automations. You can monitor exceptions by implementing the [`ISystemMonitor`](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor) interface. You can see an example of it [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/SystemMonitorExample.cs)
* For information on creating automations, see [Tutorial: Creating Automations](https://github.com/leosperry/ha-kafka-net/wiki/Tutorial:-Creating-Automations)