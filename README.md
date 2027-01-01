# Linux-in-Browser 内联网络节点

部署在 GitHub Pages：

```
https://djsjsdjdk982-cell.github.io/linux-in-browser-hub/
```

## 作用

供 [`linux-in-browser`](https://djsjsdjdk982-cell.github.io/linux-in-browser/) 项目的「浏览器内联网络」模式（`network_relay_url` 留空 / `inbrowser`）使用。

该模式下两个标签页的 v86 实例通过浏览器 **BroadcastChannel**（同域，`v86-inbrowser-0`）互相收发以太网帧，完全不需要 WISP 中继服务器，但单开一个标签页时没有任何对端。本页充当对端，为 guest 虚拟机提供：

- **ARP 响应**（192.168.77.1）
- **DHCP 服务器**：分配 **192.168.77.2**，子网掩码 255.255.255.0，网关/DNS 指向 192.168.77.1，租约 1 小时
- **ICMP echo 应答**：`ping 192.168.77.1` 可用
- **DNS 应答**：A 记录统一返回 192.168.77.1

> 局限：本页只在浏览器内搭一个虚拟局域网，**不能上外网**。要上外网请在 linux-in-browser 启动面板里填一个 `wisps://` WISP 中继（如 `wisps://wisp.freewisp.org/`），或在本机跑 `start.sh` 并填 `wisp://127.0.0.1:8080/`。

## 使用方法

1. 打开 https://djsjsdjdk982-cell.github.io/linux-in-browser-hub/（保持不关闭）。
2. 在另一个标签页打开 linux-in-browser，「网络中继」留空，点击「开始启动」。
3. guest 启动后自动 DHCP，执行 `ping 192.168.77.1`，应有回应。

GitHub Pages 同域 BroadcastChannel，跨仓库同域名即可互通。
