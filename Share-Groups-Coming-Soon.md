> [!IMPORTANT]
> GitHub Wiki is just a mirror of our [online](https://karafka.io/docs/Share-Groups-Coming-Soon) documentation.
>
> We highly recommend using our website [docs](https://karafka.io/docs/Share-Groups-Coming-Soon) due to Github Wiki limitations. Only some illustrations, links, screencasts, and code examples will work here, and the formatting may be broken.
>
> Additionally, this wiki is only periodically synced and may be slightly outdated compared to the website documentation.
>
> Please use [https://karafka.io/docs/Share-Groups-Coming-Soon](https://karafka.io/docs/Share-Groups-Coming-Soon).

---


Share Groups support is coming in a future version of Karafka. This page will be updated with documentation once the feature is available.

The share-group **routing layer** is already in place: you can declare `share_group` blocks in your routing (validated, introspectable via `Karafka::App.share_groups`, filterable via `--include_share_groups`/`--exclude_share_groups` and visible in `karafka info`), but running them raises `Karafka::Errors::ShareGroupsNotImplementedError` because consuming from share groups is not available yet. The [routing `defaults` block](Consumer-Groups-Routing#shared-defaults) does not apply to `share_group` topics.
