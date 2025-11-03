# Schedule Page

## Overview

This schedule defines the three-week sprint plan for the project *Virtualized Embedded Media Controller for Network-Based Playback*.  
The implementation follows Agile Scrum methodology with one-week sprints.  
This is an individual project completed by **Prudhvi Raj Belide**.  
The project repositories, issues, and DoD items are maintained under the main GitHub repository:  
[https://github.com/cu-ecen-aeld/final-project-prudhvibelide](https://github.com/cu-ecen-aeld/final-project-prudhvibelide)

---

## Sprint 1: Setup and Core Kernel Development

**Goals:**
- Configure Buildroot for Raspberry Pi 4 and build initial Linux image.
- Implement GPIO input driver for hardware buttons.
- Test driver load/unload and interrupt handling.
- Create basic user-space program to read GPIO events.

**Assigned Issue:**  
[Implement GPIO Input Kernel Module](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/1)

**Definition of Done (DoD):**
- Buildroot builds successfully and boots on Raspberry Pi.
- `/dev/music_input` driver appears and logs initialization in dmesg.
- GPIO interrupts trigger events printed by a test user program.
- Source pushed to repository and verified via serial console.

**Blockers:**
- Cross-compilation toolchain setup.
- Device tree overlay configuration for GPIO pin mapping.

**Status:**  
Planned for Week 1.

---

## Sprint 2: Daemon and Audio Integration

**Goals:**
- Write user-space daemon to communicate with kernel driver through character device.
- Implement socket communication between daemon and application.
- Integrate ALSA-based audio control for local playback.
- Display playback info and button events on LCD (I2C).

**Assigned Issue:**  
[Implement Media Control Daemon](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/2)

**Definition of Done (DoD):**
- Daemon builds in Buildroot and runs on boot.
- GPIO button events control play/pause or next track.
- Audio playback works using ALSA interface.
- LCD shows current playback state.

**Blockers:**
- ALSA library integration into Buildroot.
- Timing issues between kernel and user-space events.

**Status:**  
Planned for Week 2.

---

## Sprint 3: Network Integration and Final Validation

**Goals:**
- Implement network communication to fetch metadata from a web API.
- Integrate JSON parsing and HTTPS communication using libcurl.
- Combine API metadata with local audio system.
- Optimize boot process and finalize image.

**Assigned Issue:**  
[Implement Network Media Integration](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/3)

**Definition of Done (DoD):**
- Application fetches song data from online API.
- Metadata displayed on LCD via daemon.
- System image built using Buildroot and boots directly into functional mode.
- All source code documented and pushed to GitHub.

**Blockers:**
- SSL certificate setup for HTTPS.
- Integration between daemon and network module.

**Status:**  
Planned for Week 3.

---

## Top-Level Schedule Table

| Sprint | Week | Major Tasks | Assigned Issues | DoD Present | Blockers Identified | Status |
|--------|------|--------------|------------------|--------------|----------------------|---------|
| 1 | Week 1 | Buildroot setup, GPIO driver | [#1](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/1) | ✅ | ✅ | Planned |
| 2 | Week 2 | Daemon, socket, ALSA, LCD | [#2](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/2) | ✅ | ✅ | Planned |
| 3 | Week 3 | API integration, testing, image finalization | [#3](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/issues/3) | ✅ | ✅ | Planned |

---

## Project Link

[Back to Project Overview](https://github.com/cu-ecen-aeld/final-project-prudhvibelide/wiki/Project-Overview)
