> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/WaterDrop-About) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/WaterDrop-About) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/WaterDrop-About](https://karafka.io/docs/WaterDrop-About).

---


# About WaterDrop

[![Build Status](https://github.com/karafka/waterdrop/workflows/ci/badge.svg)](https://github.com/karafka/waterdrop/actions?query=workflow%3Aci)
[![Gem Version](https://badge.fury.io/rb/waterdrop.svg)](http://badge.fury.io/rb/waterdrop)
[![Join the chat at https://slack.karafka.io](https://karafka.io/assets/misc/slack.svg)](https://slack.karafka.io)

WaterDrop is a standalone gem that sends messages to Kafka easily with an extra validation layer. It is a part of the [Karafka](https://github.com/karafka/karafka) ecosystem.

It:

- Is thread-safe
- Supports sync producing
- Supports async producing
- Supports transactions
- Supports buffering
- Supports producing messages to multiple clusters
- Supports multiple delivery policies
- Works with Kafka `1.0+` and Ruby `2.7+`
- Works with and without Karafka

Please visit the [Getting Started](WaterDrop-Getting-Started) page for instructions on installing, configuring, and using WaterDrop.

---

## See Also

- [Getting Started](WaterDrop-Getting-Started) - For installation and setup instructions
- [Producing Messages](Basics-Producing-Messages) - For message production techniques
- [Usage](WaterDrop-Usage) - For detailed usage examples and patterns
