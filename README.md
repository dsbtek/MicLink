---
# 🎤 MicLink

**MicLink** is a high-performance, system-level audio bridge that allows a mobile phone’s microphone to be used as a native input device on Linux.
It works by streaming audio from a mobile device over **USB or Wi-Fi (UDP)** and exposing it to the Linux audio stack as a **virtual microphone**, making it usable by any standard application such as Zoom, Chrome, OBS, or Audacity.

MicLink is written in **C++** with a strong focus on **low latency**, **stability**, and **seamless system integration**. It supports automatic transport selection, preferring USB when available and falling back to Wi-Fi when necessary, all while maintaining a unified audio pipeline.

---

### Key Features

* 🎧 Use your **phone microphone as a real Linux microphone**
* 🔌 Dual transport support: **USB** and **Wi-Fi (UDP)**
* ⚡ Low-latency audio streaming (PCM / Opus)
* 🔄 Automatic transport detection and failover
* 🧩 Native integration with **PipeWire**
* 🖥 Works with any Linux application that supports microphones
* 🛠 System-level daemon with `systemd` support
* 🔐 Designed with secure pairing and permission control in mind

---

### Use Cases

* High-quality microphone input for laptops and desktops
* Remote meetings, streaming, and recording
* Development and testing of audio systems
* Turning a mobile device into a professional external mic

---

### Project Scope

MicLink consists of:

* A **Linux C++ daemon** responsible for transport handling, decoding, and virtual microphone output
* A **mobile client** that captures microphone audio and streams it over USB or Wi-Fi

---
