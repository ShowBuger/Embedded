# KICKPI K1 开发板 WiFi 连接说明

> 基于 RK3568 平台 · 适用于 Ubuntu / Debian 系统

---

## 1. 概述

KICKPI K1 开发板板载 WiFi 模块，支持通过无线网络连接互联网。本文档介绍在 Linux 系统（Ubuntu 20.04 / Debian 11）下通过命令行连接 WiFi 的方法。

> **注意：** 确保已正确安装 FPC 天线，且天线未与电路板直接接触，否则可能影响无线信号。

---

## 2. 前提条件

| 项目 | 说明 |
|------|------|
| 系统 | Ubuntu 20.04 或 Debian 11（已烧录并启动） |
| 天线 | FPC 天线已正确安装 |
| 终端访问 | 通过串口 (Mobaxterm)、SSH 或本地终端 |
| 账号密码 | Ubuntu: kickpi/kickpi，Debian: linaro/linaro |

---

## 3. 使用 nmcli 连接 WiFi（推荐）

nmcli 是 NetworkManager 的命令行工具，是最简单且推荐的 WiFi 连接方式。

### 3.1 检查 WiFi 设备状态

```bash
nmcli device status
```

确认输出中存在类型为 wifi 的设备，且状态不是 unavailable。示例输出：

```
DEVICE   TYPE      STATE         CONNECTION
wlan0    wifi      disconnected  --
eth0     ethernet  connected     Wired connection 1
```

### 3.2 开启 WiFi

如果 WiFi 设备状态显示为 unavailable，可能是 WiFi 尚未开启：

```bash
nmcli radio wifi on
```

### 3.3 扫描可用网络

```bash
nmcli device wifi list
```

该命令会列出周围所有可用的 WiFi 网络，包括网络名称、信号强度、加密方式等信息。

### 3.4 连接 WiFi

```bash
nmcli device wifi connect "你的WiFi名称" password "你的WiFi密码"
nmcli device wifi connect "TP-LINK_FFFB" password "88888888"
```

> **关于引号：** 当 WiFi 名称或密码中不包含空格和特殊字符时，可以不加引号。但建议始终加上引号以避免出错。

示例：

```bash
# WiFi 名称无空格，可以不加引号
nmcli device wifi connect TP-Link_5G password abc12345

# WiFi 名称有空格，必须加引号
nmcli device wifi connect "My Home WiFi" password "my password"
```

### 3.5 确认连接状态

查看当前活动连接：

```bash
nmcli connection show --active
```

查看分配到的 IP 地址：

```bash
ip addr show wlan0
```

### 3.6 断开 WiFi 连接

```bash
nmcli connection down "你的WiFi名称"
```

### 3.7 删除已保存的网络

```bash
nmcli connection delete "你的WiFi名称"
```

---

## 4. 使用 wpa_supplicant 连接 WiFi（备用）

如果系统未安装 NetworkManager，可以使用 wpa_supplicant 手动连接。

**1) 查看无线网卡名称**

```bash
ip link show
```

找到类似 wlan0 的设备名称。

**2) 启用无线网卡**

```bash
ip link set wlan0 up
```

**3) 生成配置文件**

```bash
wpa_passphrase "你的WiFi名称" "你的WiFi密码" > /etc/wpa_supplicant.conf
```

**4) 启动连接**

```bash
wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant.conf
```

参数说明：`-B` 表示后台运行，`-i` 指定网卡，`-c` 指定配置文件。

**5) 获取 IP 地址**

```bash
dhclient wlan0
```

**6) 验证连接**

```bash
ping -c 4 baidu.com
```

---

## 5. 开机自动连接

使用 nmcli 连接过的 WiFi 网络会自动保存，下次开机后自动连接，无需额外配置。

确认自动连接已开启：

```bash
nmcli connection modify "你的WiFi名称" connection.autoconnect yes
```

---

## 6. 常见问题排查

| 问题 | 解决方法 |
|------|----------|
| 找不到 WiFi 设备 | 检查 FPC 天线是否安装正确；运行 `lsmod \| grep wifi` 查看驱动是否加载 |
| 扫描不到网络 | 确认天线未与电路板接触；尝试 `nmcli device wifi rescan` |
| 连接失败 | 检查密码是否正确；确认路由器开启了 2.4GHz 频段 |
| 连接成功但无法上网 | 检查 DNS：`cat /etc/resolv.conf`；尝试 `ping 8.8.8.8` |
| nmcli 命令不存在 | 安装 NetworkManager：`sudo apt install network-manager` |

---

## 7. 快速参考

| 操作 | 命令 |
|------|------|
| 查看设备状态 | `nmcli device status` |
| 开启 WiFi | `nmcli radio wifi on` |
| 扫描网络 | `nmcli device wifi list` |
| 连接 WiFi | `nmcli device wifi connect "SSID" password "PASS"` |
| 查看活动连接 | `nmcli connection show --active` |
| 查看 IP | `ip addr show wlan0` |
| 断开连接 | `nmcli connection down "SSID"` |
| 删除网络 | `nmcli connection delete "SSID"` |
| 重新扫描 | `nmcli device wifi rescan` |
