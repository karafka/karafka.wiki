> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Upgrades-Web-UI-0.3.md) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Upgrades-Web-UI-0.3.md) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Please use [https://karafka.io/docs/Upgrades-Web-UI-0.3.md](https://karafka.io/docs/Upgrades-Web-UI-0.3.md).

---


# Upgrading to Web UI 0.3

Because of the removal of compatibility fallbacks for some metrics fetches, it is recommended to:

- First, deploy **all** the Karafka consumer processes (`karafka server`)
- Deploy the Web update to your web server.

Please note that if you decide to use the updated Web UI with not updated consumers, you may hit a 500 error.
