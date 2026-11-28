---
sidebar_position: 1
sidebar_label: 工程机刷零售系统
---

# 工程机刷零售系统

:::warning
**注意**：
我们正在写本片文档

:::


:::warning
**注意**：
刷机有风险！
我们不对因恁所作的事情导致的任何后果承担责任！

所有责任需您自己承担！！！

！！！请自行承担使用风险！！！

:::
## 简介

本文档会尝试教会你将Ksa的Piconeo3工程机刷入零售系统

## 资源获取

[shell启动Magisk](https://wwaop.lanzouc.com/iTWzt3zmhzxg)

[scrcpy](https://github.com/Genymobile/scrcpy/releases)

[9008引导，来自开源项目](https://github.com/chaixshot/more-picohaxx-tool/blob/main/tools/firehoses/prog_firehose_ddr.elf)

## 开始

### 检查

将头显开机，进入到主界面后点击应用

找到设置打开

此时右边应该有设备信息

类似于:

```bash
     设备信息
设备型号:Pico neo 3
当前PUI版本:4.1.12

```

点击通用

找到设备序列号，CV开头的可继续（工程机）

找到软件版本号

疯狂点击直到出现开发者

点击开发者

确认USB调试开关打开

将头显使用USB线连接到电脑

打开adb 命令行

输入



### 备份字库

备份你的字库以防未来机器变砖/无法正常启动

#### 系统内备份

将头显使用USB线连接到电脑

打开adb 命令行
输入

```bash
adb shell
```
此时应该
```bash
PICOA7H10:/ $ 
```
接下来输入 su
```bash
PICOA7H10:/ #
```

接下来下载Magisk和scrcpy


#### 9008 备份

这个就简单多了

下载9008引导和随便一个



### 刷入

### 验证

## 已知问题

## 二次升级？

## 救砖

