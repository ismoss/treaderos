# treaderos → mossopen

这个仓库已经改名成 **[ismoss/mossopen](https://github.com/ismoss/mossopen)**。应用商店、网页刷机、网页教程、宿主镜像和在线升级都在新地址。

This repository has been renamed to **[ismoss/mossopen](https://github.com/ismoss/mossopen)**. The app store, web flasher, guides, host image and online updates all live at the new address.

## 这里为什么还留着

`ota/update.json` 是一份只读的升级清单，只有版本号和下载地址，指向新仓库的固件。装过 0.0.42 / 0.0.44 的设备里写死的升级地址是这里，留着这份清单，那些设备照常能升到新版本；升上去以后固件里存的就换成新地址了。

`ota/update.json` is a read-only update manifest with a version and a download URL pointing at the new repository's firmware. Devices on 0.0.42 / 0.0.44 have this address baked in; keeping the manifest lets them update normally, and after updating they store the new address.

没有源码、没有问题追踪、不接受 PR，请都到 [ismoss/mossopen](https://github.com/ismoss/mossopen)。

No source, no issue tracker, no pull requests: everything goes to [ismoss/mossopen](https://github.com/ismoss/mossopen).

## 刷机与下载

- 网页刷机与下载：<https://ismoss.github.io/mossopen/#flash>
- 最新构建与历史版本：<https://github.com/ismoss/mossopen/releases>
