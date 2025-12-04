# Title

Virtualized Embedded Media Controller for Network-Based Playback

## Overview

This project aims to design and implement an embedded Linux based media controller capable of managing both local and network-based audio playback. The goal is to build a complete system that demonstrates deep understanding of kernel programming, system programming, socket communication, and device driver integration within an embedded environment. The system will operate on a Raspberry Pi 4 and will be built using Buildroot to generate a minimal custom Linux image.

The platform will include two main execution domains. The Local Playback Domain will handle real-time tasks such as reading user input from GPIO buttons, controlling playback through ALSA audio drivers, and updating on HDMI Display. Cloud playback is done using wget with OPenSSL support fetching links from the web page (hosted in github) and locally I created a socket on Pi with port number 8888 and communicate using curl from other device.

(Optionally) (Future Work, Currently Not Implemented )A hypervisor layer will provide isolation between these two domains to ensure that failures in the network side do not affect local playback performance.

The design uses a user-space daemon to coordinate communication between drivers, applications, and the network stack. The daemon runs at startup as a system service, monitors button events, fetches or switches tracks, and updates the display in real time. The project demonstrates full integration between kernel space and user space components,socket programming providing a strong foundation in embedded Linux development.

## System Block Diagram 

The following diagram shows the high-level system architecture, including the virtualization layer, Buildroot-based Linux subsystems, and the hardware interfaces.

![System Architecture Diagram]
┌─────────────────────────────────────────────────────────────┐
│                    Hardware Layer                            │
│  [Buttons] [Rotary Encoder] [HDMI Display] [Audio Output]   │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│              Kernel Space (Linux 6.6.78-v8)                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Device Tree Overlay (music-input.dtbo)              │   │
│  │  ├─ GPIO Pin Mappings                                │   │
│  │  └─ Platform Device Configuration                    │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │  music_input Platform Driver                         │   │
│  │  ├─ GPIO IRQ Handlers (debouncing)                   │   │
│  │  ├─ Circular Buffer (event queue)                    │   │
│  │  └─ Character Device (/dev/music_input)              │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────────┘
                         │ read() / poll()
┌────────────────────────▼────────────────────────────────────┐
│                   User Space                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  music_daemon (Main Application)                     │   │
│  │  ├─ Event Dispatcher (poll() multiplexing)           │   │
│  │  ├─ Playback Controller (mpg123)                     │   │
│  │  ├─ Volume Manager (amixer)                          │   │
│  │  ├─ HTTP Server (port 8888)                          │   │
│  │  └─ TTY1 UI Manager                                  │   │
│  └──────────────────────────────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────┴───────────────────────────────┐   │
│  │  Local MP3 Files    │    Cloud MP3 Streaming         │   │
│  │  /usr/share/music/  │    wget + HTTPS + mpg123       │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘


(This part is for future work) The Hypervisor Layer runs directly on the Raspberry Pi 4 hardware and creates two isolated domains: the Local Playback Domain and the Network/API Domain. Each domain operates its own Buildroot-based Linux environment and communicates through a controlled socket or shared memory interface. The Local Playback Domain manages hardware-level functions such as audio output and LCD display updates, while the Network/API Domain handles online data retrieval and metadata parsing. This design allows safe separation between time-critical playback control and unpredictable network traffic.

## Target Build System

The project uses Buildroot to generate the custom embedded Linux image. Buildroot provides a compact, easily configurable environment to cross-compile kernel, drivers, and user-space applications for the Raspberry Pi 4. It simplifies dependency management and packaging, producing a fully bootable system image. All custom drivers, daemons, and scripts are integrated into Buildroot as external packages for easy rebuilding and deployment.

## Hardware Platform

The hardware platform for this project is the Raspberry Pi 4 Model B. It includes GPIO pins for button input, I2C for the LCD display interface, and a 3.5 mm audio output jack or USB audio for playback. Buildroot directly supports the Raspberry Pi 4 through the bcm2711 defconfig, and all necessary kernel configurations will be enabled to support ALSA, I2C, and GPIO subsystems. The system can run using a 16 GB SD card, standard power supply, and basic peripherals for debugging. Hardware will be sourced individually.

## Open Source Projects Used

The project leverages several open source components beyond the standard Buildroot environment:

* ALSA (Advanced Linux Sound Architecture) for audio device management
* libcurl for secure HTTPS communication with remote media APIs
* Dropbear for enabling the SSH
* cJSON for parsing JSON responses from APIs
* pthreads for implementing multithreaded user-space daemon behavior
  Each library will be included as part of the Buildroot build configuration and integrated into the project’s daemon code.

## Previously Discussed Content

This project builds upon core concepts and code structures developed in previous course assignments.

* The character device driver concepts from the aesdchar assignment are extended to implement the GPIO input driver.
* The socket programming logic from the aesdsocket assignment is reused to enable inter-domain communication between local and network daemons.
* The system startup and service management process mirrors techniques learned during earlier Buildroot integration tasks.

## New Content

New development areas include writing a custom kernel driver for GPIO event handling, designing a user-space daemon that manages multithreaded communication, implementing HTTPS API interaction, and experimenting with domain isolation using a lightweight hypervisor. The project introduces secure communication, real-time input response, and virtualization management (future work), all of which go beyond prior assignments.

## Shared Material

No code is reused from external projects or previous semesters except standard Buildroot and course-provided components. All new modules, drivers, and application code are written specifically for this project.

## Source Code Organization

The repository will contain two main sections:

* A folder named buildroot-integration that holds Buildroot configuration, external package definitions, and image overlay files.
* A folder named src that contains all project-specific source code, including kernel driver files, user-space daemon source, and helper scripts.

Structure:

br-external
    ├── board
    ├── Config.in
    ├── configs
    ├── external.desc
    ├── external.mk
    ├── overlay
    └── package
├── buildroot
├── images
├── Makefile
├── music-input.dtbo
└── README.md



```

All source files and build configurations are hosted in this public repository so that the system image can be reproduced.

## Group Overview

This is an individual project completed by Prudhvi Raj Belide.

## Schedule Page

**Project Board:**  
[AESD Final Project Plan](https://github.com/users/prudhvibelide/projects/1/views/1)

**Sprint Issues:**  
- [Sprint 1 – Buildroot environment setup and kernel driver skeleton](https://github.com/prudhvibelide/final-project-schedule-prudhvibelide/issues/1)  
- [Sprint 2 – User-space daemon, socket interface, and driver integration](https://github.com/prudhvibelide/final-project-schedule-prudhvibelide/issues/2)  
- [Sprint 3 – Application logic, testing, and image finalization](https://github.com/prudhvibelide/final-project-schedule-prudhvibelide/issues/3)

---
