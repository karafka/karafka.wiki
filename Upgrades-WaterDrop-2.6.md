> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Upgrades-WaterDrop-2.6) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Upgrades-WaterDrop-2.6) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Upgrades-WaterDrop-2.6](https://karafka.io/docs/Upgrades-WaterDrop-2.6).

---


# Upgrading to WaterDrop 2.6

1. Rename `wait_on_queue_full_timeout` to `wait_backoff_on_queue_full`.
2. Set `wait_on_queue_full` to `false` if you did not use it and do not want.
