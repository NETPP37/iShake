<div align="center">

# iShake

**Smartphone Earthquake Early Warning**

Turn every smartphone into a seismic sensor.

[简体中文](README.md) | English

</div>

---

## Overview

iShake is a smartphone-based earthquake early warning (EEW) and crowdsourced monitoring project. It turns the accelerometer inside a phone into a miniature seismometer: the app handles data acquisition, gravity removal, filtering, P-wave detection and vibration classification on-device. When a suspected earthquake event is found, the trigger time, waveform segment and device information are uploaded to a server. The server aggregates triggers from many phones and uses spatiotemporal clustering to decide whether the event is a real earthquake, then pushes alerts to users in the affected area.

The project aims to provide an affordable "last mile" EEW capability for regions with limited seismic network coverage.

> **Project status:** early development. This repository currently contains the project documentation and engineering configuration; client and server code will be submitted milestone by milestone as outlined below.

## Design Goals and Features

- **Four-layer architecture**: UI, acquisition, algorithm and protocol layers are decoupled so they can be developed and tested independently.
- **Two warning modes**: "single-device warning" (uses only the local phone's sensor) and "crowdsourced warning" (confirmed by multiple phones), configurable per scenario.
- **Pluggable algorithms**: detection algorithms sit behind a common interface, making it easy to swap and compare approaches such as STA/LTA and feature-based classification, and to evaluate their accuracy.
- **Low-cost crowdsourced confirmation**: triggers from multiple phones are confirmed by spatiotemporal clustering on the server, reducing the impact of false triggers from any single device.
- **Open protocols**: the protocol layer is designed around SeedLink/MiniSEED streams, with an adaptation point reserved for DataLink, so the system can interoperate with existing seismic data infrastructure.
- **Real-time visualization**: shows tri-axial acceleration waveforms and device status in real time.
- **Attitude and azimuth handling**: uses phone attitude estimation and azimuth information to reduce the influence of device orientation and placement on detection.

## Architecture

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

## Workflow

1. **Acquisition**: read tri-axial acceleration at a stable sampling rate and timestamp every sample.
2. **Preprocessing**: remove the gravity component, apply band-pass filtering and denoising to emphasize seismic bands.
3. **Detection and classification**: trigger candidate events with methods such as STA/LTA, then separate earthquakes from everyday motion using waveform features and a classifier.
4. **Uplink**: upload the trigger event, the waveform segment around the trigger and the device information through the protocol layer.
5. **Network confirmation**: the server clusters events from multiple devices in space and time, and publishes an alert once the confirmation criteria are met.
6. **Alert delivery**: alerts are pushed to clients in the affected area and surfaced through notifications, sound and vibration.

## Two Warning Modes

| Mode | How it works | Typical scenario |
| --- | --- | --- |
| Single-device warning | Detection and alerting happen entirely on the local phone | No network, weak network, or standalone operation |
| Crowdsourced warning | Multiple phones upload triggers; the server confirms and broadcasts the alert | Wide-area warning where seismic network coverage is limited |

## Roadmap

- [x] Requirements analysis and system design (four-layer architecture, two modes, protocol selection)
- [x] Project documentation and engineering configuration (Chinese/English README, `.gitignore`)
- [ ] M1: single-device detection prototype (Python, validated with synthetic and public seismic waveforms)
- [ ] M2: Android client — acquisition and UI layers
- [ ] M3: Android client — algorithm and protocol layers
- [ ] M4: shakeCenter server — multi-node spatiotemporal clustering
- [ ] M5: field testing, false-alarm/missed-detection evaluation and threshold tuning
- [ ] M6: public release and community development

## Disclaimer

iShake is an open-source research and educational project, not an official earthquake warning system. Alerts may be delayed, missed or falsely issued. In an earthquake, always rely on official information and guidance from your local authorities and seismic agencies.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).

[简体中文](README.md)
