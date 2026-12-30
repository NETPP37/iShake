<div align="center">

# iShake

**手机地震预警 · Smartphone Earthquake Early Warning**

让每一部手机都成为地震监测站  
*Turn every smartphone into a seismic sensor.*

[简体中文](#zh) · [English](#en)

</div>

---

<a name="zh"></a>

## 简体中文

[切换到 English](#en)

### 项目简介

iShake 是一个基于智能手机的地震预警与众包监测项目。它把手机内置的加速度传感器当作微型地震仪：App 在端侧完成数据采集、去重力、滤波、P 波检测与震动判别；一旦发现疑似地震事件，便把触发时间、波形片段和设备信息上传到服务器。服务器汇总来自多部手机的触发记录，通过时空聚类判断是否为真实地震，并向受影响区域的用户下发预警。

项目希望以极低的部署成本，在传统地震台网覆盖不足的地区补充“最后一公里”的地震预警能力。在设计思路上，iShake 参考了 MyShake、Earthquake Network 等手机地震网络的工作。

> **项目状态**：早期开发阶段。当前仓库包含项目说明与工程配置，客户端与服务端代码将按下方路线图逐步提交。

### 设计目标与特性

- **四层架构**：界面层、采集层、算法层与协议层相互解耦，便于独立迭代与测试。
- **双模式预警**：支持“单台预警”（仅依赖本机传感器）与“众包预警”（多机协同确认）两种模式，可按场景配置切换。
- **算法可插拔**：检测算法以统一接口接入，方便替换和对比 STA/LTA、特征分类等不同方案，并评估其准确性。
- **低成本众包确认**：多台手机的触发经服务器时空聚类后确认，降低单一设备误报的影响。
- **开放协议**：协议层面向 SeedLink/MiniSEED 数据流设计，并预留 DataLink 适配，便于与现有地震数据基础设施对接。
- **实时可视化**：参考 Physics Toolbox Suite 的交互风格，实时显示三轴加速度波形与设备状态。
- **姿态与方位角处理**：结合手机姿态估计与方位角信息，减小设备朝向、放置方式对检测结果的影响。

### 系统架构

```mermaid
flowchart TB
    subgraph Phone["手机端 · iShake App"]
        ACQ["采集层<br/>加速度计 · 时间戳 · 设备姿态"]
        ALG["算法层<br/>去重力 · 滤波 · STA/LTA · 分类"]
        UI["界面层<br/>实时波形 · 状态 · 告警"]
        PROTO["协议层<br/>SeedLink/MiniSEED · DataLink"]
        ACQ --> ALG
        ALG --> UI
        ALG --> PROTO
    end
    PROTO -->|"触发事件与波形片段"| SRV["服务器 · shakeCenter<br/>多节点时空聚类确认"]
    SRV -->|"预警信息"| UI
    SRV --> PUB["预警发布"]
```

### 工作流程

1. **采集**：以稳定采样率读取三轴加速度，并为每条数据打上时间戳。
2. **预处理**：去除重力分量，进行带通滤波与降噪，突出地震波频段。
3. **检测与判别**：通过 STA/LTA 等方法触发候选事件，再结合波形特征与分类器区分地震和日常震动。
4. **上行传输**：将触发事件、触发前后的波形片段及设备信息通过协议层上传。
5. **网络确认**：服务器对多台设备的事件做时空聚类，达到确认条件后发布地震预警。
6. **预警下发**：向受影响区域的客户端推送预警，客户端以通知、声音、震动等方式提醒用户。

### 两种预警模式

| 模式 | 工作方式 | 适用场景 |
| --- | --- | --- |
| 单台预警 | 只依赖本机传感器在端侧完成检测，直接在本机告警 | 无网络、弱网或需要独立运行的场景 |
| 众包预警 | 多部手机上传触发，由服务器确认后统一下发预警 | 台网覆盖不足地区的大范围预警 |

### 路线图

- [x] 需求分析与系统方案设计（四层架构、双模式、协议选型）
- [x] 项目文档与工程配置（中英双语 README、`.gitignore`）
- [ ] M1：单机检测原型（Python，使用合成波形与公开地震波形验证）
- [ ] M2：Android 客户端——采集层与界面层
- [ ] M3：Android 客户端——算法层与协议层
- [ ] M4：shakeCenter 服务器——多节点时空聚类确认
- [ ] M5：外场测试、误报/漏报评估与阈值调优
- [ ] M6：公开发布与社区共建

### 参考资料

- [MyShake](https://myshake.berkeley.edu/) —— 基于智能手机的地震预警网络
- [Earthquake Network](https://earthquake.app/) —— 众包地震预警应用
- [Physics Toolbox Suite](https://www.vieyrasoftware.net/) —— 传感器可视化界面风格参考

### 免责声明

iShake 是研究与教育性质的开源项目，不是官方地震预警系统。预警信息可能存在延迟、遗漏或误报；地震发生时，请始终以当地政府和地震主管机构发布的官方信息为准，并遵循官方的避险指引。

### 许可证

本项目基于 [GNU Affero General Public License v3.0](LICENSE) 开源。

[切换到 English](#en)

---

<a name="en"></a>

## English

[Switch to 中文](#zh)

### Overview

iShake is a smartphone-based earthquake early warning (EEW) and crowdsourced monitoring project. It turns the accelerometer inside a phone into a miniature seismometer: the app handles data acquisition, gravity removal, filtering, P-wave detection and vibration classification on-device. When a suspected earthquake event is found, the trigger time, waveform segment and device information are uploaded to a server. The server aggregates triggers from many phones and uses spatiotemporal clustering to decide whether the event is a real earthquake, then pushes alerts to users in the affected area.

The project aims to provide an affordable "last mile" EEW capability for regions with limited seismic network coverage. Its design is inspired by smartphone seismic networks such as MyShake and Earthquake Network.

> **Project status:** early development. This repository currently contains the project documentation and engineering configuration; client and server code will be submitted milestone by milestone as outlined below.

### Design Goals and Features

- **Four-layer architecture**: UI, acquisition, algorithm and protocol layers are decoupled so they can be developed and tested independently.
- **Two warning modes**: "single-device warning" (uses only the local phone's sensor) and "crowdsourced warning" (confirmed by multiple phones), configurable per scenario.
- **Pluggable algorithms**: detection algorithms sit behind a common interface, making it easy to swap and compare approaches such as STA/LTA and feature-based classification, and to evaluate their accuracy.
- **Low-cost crowdsourced confirmation**: triggers from multiple phones are confirmed by spatiotemporal clustering on the server, reducing the impact of false triggers from any single device.
- **Open protocols**: the protocol layer is designed around SeedLink/MiniSEED streams, with an adaptation point reserved for DataLink, so the system can interoperate with existing seismic data infrastructure.
- **Real-time visualization**: draws on the interaction style of Physics Toolbox Suite, showing tri-axial acceleration waveforms and device status in real time.
- **Attitude and azimuth handling**: uses phone attitude estimation and azimuth information to reduce the influence of device orientation and placement on detection.

### Architecture

```mermaid
flowchart TB
    subgraph Phone["Phone · iShake App"]
        ACQ["Acquisition<br/>Accelerometer · timestamps · attitude"]
        ALG["Algorithm<br/>Gravity removal · filtering · STA/LTA · classification"]
        UI["UI<br/>Live waveform · status · alerts"]
        PROTO["Protocol<br/>SeedLink/MiniSEED · DataLink"]
        ACQ --> ALG
        ALG --> UI
        ALG --> PROTO
    end
    PROTO -->|"Trigger events and waveform segments"| SRV["Server · shakeCenter<br/>Multi-node spatiotemporal clustering"]
    SRV -->|"Alert messages"| UI
    SRV --> PUB["Alert publishing"]
```

### Workflow

1. **Acquisition**: read tri-axial acceleration at a stable sampling rate and timestamp every sample.
2. **Preprocessing**: remove the gravity component, apply band-pass filtering and denoising to emphasize seismic bands.
3. **Detection and classification**: trigger candidate events with methods such as STA/LTA, then separate earthquakes from everyday motion using waveform features and a classifier.
4. **Uplink**: upload the trigger event, the waveform segment around the trigger and the device information through the protocol layer.
5. **Network confirmation**: the server clusters events from multiple devices in space and time, and publishes an alert once the confirmation criteria are met.
6. **Alert delivery**: alerts are pushed to clients in the affected area and surfaced through notifications, sound and vibration.

### Two Warning Modes

| Mode | How it works | Typical scenario |
| --- | --- | --- |
| Single-device warning | Detection and alerting happen entirely on the local phone | No network, weak network, or standalone operation |
| Crowdsourced warning | Multiple phones upload triggers; the server confirms and broadcasts the alert | Wide-area warning where seismic network coverage is limited |

### Roadmap

- [x] Requirements analysis and system design (four-layer architecture, two modes, protocol selection)
- [x] Project documentation and engineering configuration (bilingual README, `.gitignore`)
- [ ] M1: single-device detection prototype (Python, validated with synthetic and public seismic waveforms)
- [ ] M2: Android client — acquisition and UI layers
- [ ] M3: Android client — algorithm and protocol layers
- [ ] M4: shakeCenter server — multi-node spatiotemporal clustering
- [ ] M5: field testing, false-alarm/missed-detection evaluation and threshold tuning
- [ ] M6: public release and community development

### References

- [MyShake](https://myshake.berkeley.edu/) — a smartphone seismic network for earthquake early warning
- [Earthquake Network](https://earthquake.app/) — a crowdsourced earthquake warning app
- [Physics Toolbox Suite](https://www.vieyrasoftware.net/) — reference for sensor visualization UI style

### Disclaimer

iShake is an open-source research and educational project, not an official earthquake warning system. Alerts may be delayed, missed or falsely issued. In an earthquake, always rely on official information and guidance from your local authorities and seismic agencies.

### License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).

[Switch to 中文](#zh)
