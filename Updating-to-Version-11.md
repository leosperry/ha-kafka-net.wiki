Version 11 brings 2 significant improvements and some breaking changes.

## .NET 9 support
Version 11 uses [.NET 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) and requires the .NET 9 SDK.
> Note: If your development environment is Linux based and you are not using the most current release of your distribution, you may need to use a different package repository. Example: For Ubuntu LTS you need to use the Ubuntu .NET backports package repository as specified [here](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?pivots=os-linux-ubuntu-2404&tabs=dotnet9), note the selected distribution. 

In addition to installing the .NET SDK, you may need to update your deployment. The [docker file](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Dockerfile) in the Example app will be updated when version 11 is release and references a .NET 9 image.

## Integration testing and removal of `HaKafkaNet.TestHarness` nuget package.
Being able to test your automations effectively has always been a primary concern of HaKafkaNet. Unit testing any implementation of `IAutomation` has always been, and will continue to be, straight forward. 

However, a lot of automations are created in `IAutomationRegistry` classes using the `IAutomationBuilder` where multiple automations are created. Unit testing these automations is inherently complex. To aid testing of these automations, the Test Harness was created. Its goal was to allow component level testing of individual registries. Unfortunately, maintaining this functionality has been difficult as new features and new types of automations have been added. 

Therefore, HaKafkaNet will be moving from a component testing model to an integration testing model where the interface to the tests, specifically JSON delivered to Kafka, will be more stable.  Details will be added to the [Automated Testing documentation](https://github.com/leosperry/ha-kafka-net/wiki/Automated-Testing). If you are not already familiar with integration testing in ASP.NET core, please see [this documentation](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests) from Microsoft. 