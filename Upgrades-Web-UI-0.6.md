> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Upgrades-Web-UI-0.6) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Upgrades-Web-UI-0.6) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Upgrades-Web-UI-0.6](https://karafka.io/docs/Upgrades-Web-UI-0.6).

---


# Upgrading to Web UI 0.6

Because of the reporting schema update, it is recommended to:

- First, deploy **all** the Karafka consumer processes (`karafka server`)
- Deploy the Web update to your web server.

Note that if you decide to use the updated Web UI with not updated consumers, you may hit a 500 error or offset related data may not be displayed correctly.

## Disabling producers instrumentation

Producers error tracking **is** enabled by default. If you want to opt out of it, you need to disable the producers' instrumentation by clearing the producers' listeners:

```ruby
Karafka::Web.setup do |config|
  # Do not instrument producers with web-ui listeners
  config.tracking.producers.listeners = []
end
```

The Web UI tracks errors from every WaterDrop producer configured after `Karafka::Web.enable!` runs. For details, including producers created before enabling, see [Monitoring Non-Default Producer Instances](Web-UI-Configuration#monitoring-non-default-producer-instances).
