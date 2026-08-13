> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Upgrades-Web-UI-0.3) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Upgrades-Web-UI-0.3) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Upgrades-Web-UI-0.3](https://karafka.io/docs/Upgrades-Web-UI-0.3).

---


# Upgrading to Web UI 0.3

Because of the removal of compatibility fallbacks for job and process tags (from the old 0.1.x report format), it is recommended to:

- First, deploy **all** the Karafka consumer processes (`karafka server`)
- Deploy the Web update to your web server.

Note that if you decide to use the updated Web UI with not updated consumers, you may hit a 500 error.
