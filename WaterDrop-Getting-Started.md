> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/WaterDrop-Getting-Started) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/WaterDrop-Getting-Started) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/WaterDrop-Getting-Started](https://karafka.io/docs/WaterDrop-Getting-Started).

---


# Getting Started with WaterDrop

!!! info "Use Karafka to Both Produce and Consume"

    If you want to both produce and consume messages, please use [Karafka](Basics-Getting-Started). It integrates WaterDrop automatically.

To get started with WaterDrop:

1. Add it to your Gemfile:

    ```shell
    bundle add waterdrop
    ```

1. Create and configure a producer:

    ```ruby
    producer = WaterDrop::Producer.new do |config|
      config.deliver = true
      config.kafka = {
        'bootstrap.servers': 'localhost:9092',
        'request.required.acks': 1
      }
    end
    ```

1. Use it as follows:

    ```ruby
    # And use it
    producer.produce_sync(topic: 'my-topic', payload: 'my message')

    # or for async
    producer.produce_async(topic: 'my-topic', payload: 'my message')

    # or in batches
    producer.produce_many_sync(
      [
        { topic: 'my-topic', payload: 'my message'},
        { topic: 'my-topic', payload: 'my message'}
      ]
    )

    # both sync and async
    producer.produce_many_async(
      [
        { topic: 'my-topic', payload: 'my message'},
        { topic: 'my-topic', payload: 'my message'}
      ]
    )
    ```

!!! info "More Examples in the Usage Section"

    For additional WaterDrop usage examples, please refer to the [Usage](WaterDrop-Usage) section of this documentation.

## See Also

- [WaterDrop About](WaterDrop-About) - Introduction and overview of WaterDrop producer
- [WaterDrop Usage](WaterDrop-Usage) - Detailed usage patterns and examples
- [Producing Messages](Basics-Producing-Messages) - Complete guide to producing messages with Karafka
- [WaterDrop Configuration](WaterDrop-Configuration) - Comprehensive configuration options for WaterDrop
