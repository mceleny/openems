OpenEMS 是德国 FENECON 发起的**开源能源管理系统（EMS）**，现在是 OpenEMS Association e.V. 在维护。简单说：它是一套跑在现场的软件，把光伏、储能、电表、充电桩、热泵这些设备接进来，每秒算一次该怎么充放电、怎么限功率，然后下发控制指令。

## 三层结构

上图是它的核心架构。**Edge** 跑在現場（工控机/树莓派），负责通信和实时控制；**UI** 是 Angular + Ionic 写的界面，浏览器和手机都能看；**Backend** 跑在云端，把分散的 Edge 汇总起来做监控和远程管理。

## 技术栈与规模

| 项目 | 情况 |
|---|---|
| Edge / Backend | Java，基于 **OSGi** 的模块化架构（每个 `io.openems.*` 目录是一个 bundle） |
| UI | TypeScript + Angular + Ionic + Capacitor（可打包成 Android/iOS 应用） |
| 规模 | 249 个模块，其中 **215 个 Edge 模块**、24 个 Backend 模块 |
| 热度 | 1684 star / 737 fork，最新版本 **2026.12.0**（12 月 2 日发布），每月一版 |
| 许可证 | Edge/Backend 用 **EPL-2.0**，UI 用 **AGPL-3.0**（商用注意 UI 的传染性） |

## 五个核心概念

理解这个项目关键是这五个词：

- **Component** —— 每个设备或算法是一个组件，有唯一 ID（如 `ess0`、`meter1`），运行时可热插拔，不用重启
- **Channel** —— 组件上的数据点，带单位、读写权限、数据类型，地址形如 `ess0/Soc`
- **Nature** —— 设备抽象接口，比如 `SymmetricEss`、`ElectricityMeter`、`Evcs`。**这是它最值钱的设计**：控制算法只声明"我需要一个储能"，运行时自动匹配到具体是 BYD 还是 Tesla 的电池，算法完全不用知道底层是 Modbus 还是 MQTT
- **Controller** —— 真正的业务逻辑，每个周期（**1 秒一次**）执行一次
- **Scheduler** —— 决定多个 Controller 的执行顺序

## 主要功能

**设备接入（最庞大的一块）**
- 储能：BYD、Pylontech、Soltaro、BMW、Tesla Powerwall、FENECON、Samsung、Saxpower
- 光伏逆变器：SMA、Fronius、Kostal、Sungrow、SolarEdge、GoodWe、Huawei、Kaco
- 电表：ABB、Siemens、Schneider、Janitza、Socomec、Carlo Gavazzi、Eastron 等 20 多种
- 充电桩：go-e、Heidelberg、Webasto、KEBA、Mennekes、Alfen、Alpitronic，支持 **OCPP 服务端**
- 热泵/加热：SG Ready、my-PV、Askoma
- 协议：Modbus、MQTT、M-Bus、HTTP、One-Wire；对外 API 有 REST / WebSocket / Modbus / MQTT

**控制算法（Controller）**
削峰填谷（peak shaving）、分时电价优化（time-of-use tariff）、自发自用、应急备电容量、电网优化充电、频率响应（FFR）、无功功率控制、纹波控制接收、CHP 联动、热泵 SG Ready、加热棒控制、14A 限流等几十种。

**电价与预测**
- 动态电价源：aWATTar、Tibber、ENTSO-E、SMARD、Corrently、Swisspower 等 13 个
- 预测：LSTM、相似日模型、持久性模型、负荷曲线聚类、发电线性模型
- 气象：Open-Meteo

**数据存储**：InfluxDB、RRD4J 时序库，Backend 侧还支持 Prometheus 指标。

## 两种典型场景

- **Local Energy Management** —— 单个家庭或楼宇：光伏 + 储能 + 充电桩 + 热泵联动
- **Areal Energy Management** —— 园区/工业级：多站点聚合、需量管理、虚拟电厂

## 上手方式

官方提供了 Gitpod 在线 Demo，不用装任何东西就能跑起来看效果。也可以在本地跑模拟器环境（`io.openems.edge.simulator`），用虚拟设备把整条链路跑通后再接真设备。

---

一句话评价：**这是目前开源 EMS 里生态最完整的之一**，设备驱动数量和算法丰富度远超同类。代价是 Java + OSGi 的架构比较重，学习曲线陡；而且 UI 的 AGPL 协议对商业闭源产品不太友好——如果只做后端集成，用 Edge/Backend 的 EPL-2.0 就没这个问题。

需要我深入看哪部分？比如某个具体 Controller 的实现逻辑、怎么接一台新设备、或者本地跑起来试试。


[![Build Status](https://github.com/OpenEMS/openems/actions/workflows/build.yml/badge.svg)](https://github.com/OpenEMS/openems/actions/workflows/build.yml)
[![Gitpod live-demo](https://img.shields.io/badge/Gitpod-live--demo-blue?logo=gitpod)](https://gitpod.io/#https://github.com/OpenEMS/openems/tree/main)
[![Cite via Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.4440884.svg)](https://doi.org/10.5281/zenodo.4440883)
[![codecov](https://codecov.io/gh/openems/openems/graph/badge.svg?token=xliIughqt1)](https://codecov.io/gh/openems/openems)

<h1 align="center">
  <img src="./doc/modules/ROOT/assets/images/OpenEMS-Logo.png" alt="the Feneco - OpenEMS Logo" width="200"></a>
  <br/>Open Source Energy Management System
</h1>

OpenEMS - the Open Source Energy Management System - is a modular platform for energy management applications. It was developed around the requirements of monitoring, controlling, and integrating energy storage together with renewable energy sources and complementary devices and services like electric vehicle charging stations, heat-pumps, electrolysers, time-of-use electricity tariffs and more.

If you plan to use OpenEMS for your own projects, please consider joining the [OpenEMS Association e.V.](https://openems.io/association), a network of universities, hardware manufacturers, software companies as well as commercial and private owners, and get in touch in the [OpenEMS Community forum](https://community.openems.io). 

### OpenEMS in »Local Energy Management«

![Local Energy Management](./doc/modules/ROOT/assets/images/local-energy-management.png "Local Energy Management")

### OpenEMS in »Areal Energy Management«

![Areal Energy Management](./doc/modules/ROOT/assets/images/areal-energy-management.png "Areal Energy Management")

## OpenEMS IoT stack

The OpenEMS 'Internet of Things' stack contains three main components:

 * **OpenEMS Edge** runs on site, communicates with devices and services, collects data and executes control algorithms
 * **OpenEMS UI** is the real-time user interface for web browsers and smartphones
 * **OpenEMS Backend** runs on a (cloud) server, connects the decentralized Edge systems and provides aggregation, monitoring and control via internet

## Features

The OpenEMS software architecture was designed to leverage some features that are required by a modern and flexible Energy Management System:

 * Fast, PLC-like control of devices
 * Easily extendable due to the use of modern programming languages and modular architecture
 * Reusable, device independent control algorithms due to clear device abstraction
 * Wide range of supported devices and protocols

## OpenEMS UI Screenshots

![OpenEMS UI Live View](./doc/modules/ROOT/assets/images/ui-live.png "OpenEMS UI Live View")
![OpenEMS UI History View](./doc/modules/ROOT/assets/images/ui-history.png "OpenEMS UI History View")

## System architecture

OpenEMS is generally used in combination with external hardware and software components
(the exception is a simulated development environment - see [Getting Started](https://openems.github.io/openems.io/openems/latest/gettingstarted.html)). As a brief overview, this is how OpenEMS is used in production setups:
![OpenEMS System Architecture](./doc/modules/ROOT/assets/images/system-architecture.png "OpenEMS System Architecture")

## Getting Started

* Open up a [Live-Demo on Gitpod](https://gitpod.io/#https://github.com/OpenEMS/openems)
* Follow the [Getting Started](https://openems.github.io/openems.io/openems/latest/gettingstarted.html) guide to setup OpenEMS on your own computer
* Please checkout our [contribution guidelines](/.github/CONTRIBUTING.md) before submitting code

## Documentation

* [Latest version of documentation](https://openems.github.io/openems.io/openems/latest/introduction.html)
* [Javadoc](https://openems.github.io/openems.io/javadoc/)

## Open Source philosophy

The OpenEMS project is driven by the [OpenEMS Association e.V.](https://openems.io/association), a network of users, vendors and scientific institutions from all kinds of areas like hardware manufacturers, software companies, grid operators and more. They share the common target of developing a free and open-source platform for energy management, that supports the 100 % energy transition.

We are inviting third parties to use OpenEMS for their own projects and are glad to support them with their first steps. In any case if you are interested in OpenEMS we would be glad to hear from you in the [OpenEMS Community forum](https://community.openems.io).

OpenEMS development was started by [FENECON GmbH](https://www.fenecon.de), a German company specialized in manufacturing and project development of energy storage systems. It is the software stack behind [FEMS - FENECON Energy Management System](https://fenecon.de/page/fems) and widely used in private, commercial and industrial applications.

OpenEMS is funded by several federal and EU funding projects. If you are a developer and you would like to get hired by one of the partner companies or universities for working on OpenEMS, please send your motivation letter to info@openems.io.

## Scientific Research

If you use OpenEMS in your scientific research, please use our Zenodo Digital Object Identifier (DOI) as reference:

[![Cite via Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.4440884.svg)](https://doi.org/10.5281/zenodo.4440883)

## License

* OpenEMS Edge 
* OpenEMS Backend

Copyright (C) 2016-2026 OpenEMS Association e.V.

This product includes software developed at FENECON GmbH: you can
redistribute it and/or modify it under the terms of the [Eclipse Public License version 2.0](LICENSE-EPL-2.0). 

 * OpenEMS UI

Copyright (C) 2016-2026 OpenEMS Association e.V.

This product includes software developed at FENECON GmbH: you can
redistribute it and/or modify it under the terms of the [GNU Affero General Public License version 3](LICENSE-AGPL-3.0).
