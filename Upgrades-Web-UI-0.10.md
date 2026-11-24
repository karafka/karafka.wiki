> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Upgrades-Web-UI-0.10) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Upgrades-Web-UI-0.10) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Upgrades-Web-UI-0.10](https://karafka.io/docs/Upgrades-Web-UI-0.10).

---


# Upgrading to Web UI 0.10

This is a **major** release that brings many things to the table.

The latest `0.10.x` release of the Karafka Web UI requires Karafka `>= 2.4.10`. You can either upgrade both or upgrade Karafka first and then the Web UI. Karafka `2.4.10` is also compatible with Web UI `0.9.1`; thus, you can upgrade one at a time.

## Configuration

Visibility Filters have been reorganized into messages policies.

Read the [Policies API](Pro-Web-UI-Policies) documentation and convert your visibility filters to policies.

Your existing message-related visibility filter policies should now be assigned to a new configuration:

```ruby
Karafka::Web.setup do |config|
  config.ui.policies.messages = MyCustomRequestsPolicy.new
end
```

## Deployment

Because of the reporting schema update, it is recommended to:

1. Make sure you have upgraded to `0.9.1` before and that it was fully deployed.
1. Test the upgrade on a staging or dev environment.
1. The Web UI interface may throw 500 errors during the upgrade because of schema incompatibility (until Puma is deployed and all consumers redeployed). This will have no long-term effects and can be ignored.
1. `Karafka::Web::Errors::Processing::IncompatibleSchemaError` **is expected**. It is part of the Karafka Web UI zero-downtime deployment strategy. This error allows the Web UI materialization consumer to back off and wait for it to be replaced with a new one.
1. Perform a rolling deployment (or a regular one) and replace all consumer processes.
1. Update the Web UI Puma.
1. **No** CLI command execution is required.
1. Enjoy.
