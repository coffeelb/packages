# packages

ImmortalWrt / OpenWrt 自用软件包仓库，用于同步官方包并做针对性修复与维护。

## 包含的软件包

| 软件包 | 上游来源 | 许可证 | 说明与改动 |
| :--- | :--- | :--- | :--- |
| `miniupnpd` | [immortalwrt/packages](https://github.com/immortalwrt/packages/tree/master/net/miniupnpd) (`net/miniupnpd`, `7a34fbb`) | GPL-2.0 / BSD-3-Clause | 修复外部接口未就绪时仍以空 `ext_ifname=` 启动的问题；无 IPv6 WAN 时不写入空的 `ext_ifname6=` 并同步更新 hotplug 检测逻辑 |
| `luci-app-upnp` | [immortalwrt/luci](https://github.com/immortalwrt/luci/tree/master/applications/luci-app-upnp) (`applications/luci-app-upnp`, `6839c87`) | Apache-2.0 | 适配独立仓库编译路径（`$(TOPDIR)/feeds/luci/luci.mk`）；修复 `luci.upnp` 无法解析 `miniupnpd 2.3.11+` 带 `counter packets ... bytes ...` 的 nftables 规则导致 LuCI 页面不显示活跃映射的问题 |

## 使用方式

### 1. 作为独立 feed 引入

在 `feeds.conf.default` 中添加：

```text
src-git coffeelb https://github.com/coffeelb/packages.git;main
```

### 2. 在 CI 脚本中替换官方包

```bash
UPDATE_PACKAGE "coffeelb-packages" "coffeelb/packages" "main" "" "miniupnpd luci-app-upnp"
```

## 许可证

各软件包遵循其各自目录及 `Makefile` 中声明的开源许可证，版权归原作者及上游社区（OpenWrt / ImmortalWrt / MiniUPnP）所有。
