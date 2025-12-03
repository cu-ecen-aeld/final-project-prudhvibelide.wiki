Overview
This page provide's an overview of Prudhvi Raj Belide's contribution to the AESD Final Project

Video Outline
[Demo Video Link](https://drive.google.com/file/d/1sv3gcmdy0aOeBkGJlelqsVu4p3Aq3x7A/view?usp=sharing)

The video demonstrates:
1. Demonstrate the hardware Setup
2. Explain how the Project works (Kernal + Deamon)
3. Demonstrating the Project Output (Local, Cloud, Socket)


***

### Challenges
## My most difficult challenge when implementing this project were:

## Challenge 1: Buildroot Caching Issues
Buildroot caches compiled objects aggressively and doesn't always detect source changes, Old binary kept getting deployed.

#Challenge 2: HTTP Server Blocking
HTTP server worked fine initially, Started playback with system("mpg123 /path/to/song.mp3 &"), During playback, couldn't accept new HTTP connections.Remote control completely unresponsive while music playing due to system() call blocks even with & background operator.

## Challenge 3: Device Tree Platform Device
Initially placed device node at Device Tree root (/). Raspberry Pi BCM2711 expects platform devices under /soc node. Driver never matched because device wasn't in right place

## Challenge 4: WiFi Driver Integration 
By far, this is one of the time consuming task of the project. Issues came with .ko.xz files and dep modules. WiFi interface (wlan0) never appeared and used Eth0 instead even after having Kernel wifi driver(brcmfmac)

## Challenge 5: Kernel API Version Changes 
Problem: Compilation error with class_create() in kernel 6.6


***

###Lessons Learned
##The most important topics I learned from this project were:

## Lesson 1: Build System Verification
Always verify binary timestamps match source changes. Build systems cache aggressively for performance, but this can hide real bugs during development.

## Lesson 2: Event Loop Architecture
Never use blocking calls like system() in network server event loops. Proper async execution with fork/exec is essential for responsive embedded systems.

## Lesson 3: Hardware-Specific Integration
Device Tree placement and configuration is board-specific. Study existing overlays for your target hardware rather than assuming generic patterns will work.

## Lesson 4: Layer-by-Layer Testing
Complex subsystems like wireless require multiple components working together. Test each layer independently (driver, firmware, user-space tools) before integration.

## Lesson 5: API Stability Across Versions
Kernel APIs evolve between versions. Always check documentation for your specific kernel version and consider compatibility when upgrading.

## Lesson 6: Integration Time Planning
System integration consistently takes longer than initial development. Budget at least 50% of project time for integration, testing, and debugging interactions between components.


...
