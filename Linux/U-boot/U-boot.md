## 什么是U-boot

U-Boot（Universal Boot Loader）是嵌入式系统常用的开源引导程序，作用类似PC上的BIOS加Boot Loader。

主要功能：
- 初 
- 支持eMMC、SD、NAND、SPI Flash、网络等设备
- 加载Linux内核、设备树和根文件系统
- 设置内核启动参数 `bootargs`
- 提供命令行进行烧写、调试和升级
- 最后跳转到Linux内核入口

## U-boot启动流程

典型启动流程：

```
上电 → BootROM → SPL → U-Boot → Linux内核 → 根文件系统
```

一句话：U-Boot是连接硬件上电和操作系统启动的引导程序。
