# Awesome Hardware Hacking and IoT Security

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

> A curated list of awesome hardware hacking and IoT security resources: techniques, tools, firmware analysis, wireless and protocol research, books, papers, trainings, CTFs, talks, communities and people to follow. Maintained by [Joas Antonio dos Santos (@C0d3Cr4zy)](https://www.linkedin.com/in/joas-antonio-dos-santos).

Hardware hacking is the practice of understanding, interacting with and legitimately breaking embedded devices at the hardware, firmware, radio and protocol level. This list is a study path and a reference for beginners and experienced researchers alike: start with the [Fundamentals](#fundamentals), pick a technique in [Hardware Hacking Techniques](#hardware-hacking-techniques), gear up with [Hardware Tools](#hardware-tools), then go deep into [Firmware Security](#firmware-security) and [Wireless and Protocol Security](#wireless-and-protocol-security).

> **Legal and ethical note:** Every technique, tool and exploit listed here is meant for education, research, CTFs and authorized security testing only. Always get written permission before testing devices, networks or radio spectrum you do not own, and respect local radio and computer-misuse laws.

> **Repository contents:** In addition to this README, this repository keeps the author's original study material as PDF, PNG, XLSX and XMind files (`Hardware Hacking and IoT Awesome by Joas.*`).

## Contents

- [Fundamentals](#fundamentals)
  - [Electronics and Embedded Systems Foundations](#electronics-and-embedded-systems-foundations)
  - [Microcontrollers and Architectures](#microcontrollers-and-architectures)
  - [Arduino and Rapid Prototyping](#arduino-and-rapid-prototyping)
  - [IoT Security Standards and Methodologies](#iot-security-standards-and-methodologies)
  - [Learn the Hardware Hacking Mindset](#learn-the-hardware-hacking-mindset)
- [Hardware Hacking Techniques](#hardware-hacking-techniques)
  - [Reconnaissance and Teardown](#reconnaissance-and-teardown)
  - [UART](#uart)
  - [JTAG](#jtag)
  - [SWD (Serial Wire Debug)](#swd-serial-wire-debug)
  - [SPI and Flash Memory Extraction](#spi-and-flash-memory-extraction)
  - [I2C and I3C](#i2c-and-i3c)
  - [eMMC, NAND and Chip-off](#emmc-nand-and-chip-off)
  - [Side-Channel Analysis](#side-channel-analysis)
  - [Fault Injection and Glitching](#fault-injection-and-glitching)
  - [PCB Reverse Engineering](#pcb-reverse-engineering)
  - [Secure Boot and Boot ROM Exploitation](#secure-boot-and-boot-rom-exploitation)
  - [USB and BadUSB](#usb-and-badusb)
  - [PCIe, DMA and Chip-Level Attacks](#pcie-dma-and-chip-level-attacks)
  - [Silicon and Microarchitectural Attacks](#silicon-and-microarchitectural-attacks)
- [Hardware Tools](#hardware-tools)
  - [General-Purpose Hardware Hacking Tools](#general-purpose-hardware-hacking-tools)
  - [Logic Analyzers and Measurement](#logic-analyzers-and-measurement)
  - [Debug Probes and Programmers](#debug-probes-and-programmers)
  - [SDR and Radio Hardware](#sdr-and-radio-hardware)
  - [RFID and NFC Tools](#rfid-and-nfc-tools)
  - [Bluetooth and BLE Hardware](#bluetooth-and-ble-hardware)
  - [Zigbee, Z-Wave, Thread and Matter Hardware](#zigbee-z-wave-thread-and-matter-hardware)
  - [Cellular and SIM Hardware](#cellular-and-sim-hardware)
  - [Side-Channel and Glitching Hardware](#side-channel-and-glitching-hardware)
  - [Red Team Hardware and Implants](#red-team-hardware-and-implants)
  - [Red Team and Physical Security Toolkit](#red-team-and-physical-security-toolkit)
  - [Soldering, Rework and Bench Gear](#soldering-rework-and-bench-gear)
- [Firmware Security](#firmware-security)
  - [Firmware Extraction and Unpacking](#firmware-extraction-and-unpacking)
  - [Static Analysis and Firmware Frameworks](#static-analysis-and-firmware-frameworks)
  - [Emulation and Dynamic Analysis](#emulation-and-dynamic-analysis)
  - [Fuzzing](#fuzzing)
  - [Reverse Engineering Tools](#reverse-engineering-tools)
  - [ARM Exploitation and Assembly](#arm-exploitation-and-assembly)
  - [OTA and Update Security](#ota-and-update-security)
- [Embedded OS and RTOS Security](#embedded-os-and-rtos-security)
  - [RTOS and Embedded OS Projects](#rtos-and-embedded-os-projects)
  - [RTOS Security Research](#rtos-security-research)
- [Wireless and Protocol Security](#wireless-and-protocol-security)
  - [Radio and SDR Fundamentals](#radio-and-sdr-fundamentals)
  - [IoT Protocols Overview](#iot-protocols-overview)
  - [MQTT](#mqtt)
  - [CoAP](#coap)
  - [mTLS and Traffic Interception](#mtls-and-traffic-interception)
  - [Bluetooth and BLE](#bluetooth-and-ble)
  - [Zigbee, Z-Wave, Thread and Matter](#zigbee-z-wave-thread-and-matter)
  - [Wi-Fi Security](#wi-fi-security)
  - [LoRa and LoRaWAN](#lora-and-lorawan)
  - [Cellular: GSM, SS7, LTE and 5G](#cellular-gsm-ss7-lte-and-5g)
  - [NFC and RFID](#nfc-and-rfid)
  - [Satellite, GNSS, DECT and TETRA](#satellite-gnss-dect-and-tetra)
  - [UPnP, Service Discovery and Embedded Stacks](#upnp-service-discovery-and-embedded-stacks)
- [IoT Cloud, Mobile and Network Security](#iot-cloud-mobile-and-network-security)
  - [Cloud and Backend Security](#cloud-and-backend-security)
  - [Mobile Application Security](#mobile-application-security)
  - [Network Reconnaissance and IoT Search Engines](#network-reconnaissance-and-iot-search-engines)
- [Automotive, Drone and Industrial Security](#automotive-drone-and-industrial-security)
  - [Automotive Security: Learning and Talks](#automotive-security-learning-and-talks)
  - [Automotive Security: Talks and Presentations](#automotive-security-talks-and-presentations)
  - [Automotive Security: Research Papers](#automotive-security-research-papers)
  - [Automotive Security: Hardware](#automotive-security-hardware)
  - [Automotive Security: Software and Libraries](#automotive-security-software-and-libraries)
  - [EV Charging Security](#ev-charging-security)
  - [Drone Security](#drone-security)
  - [Industrial Control Systems and OT](#industrial-control-systems-and-ot)
- [Books](#books)
  - [Hardware Hacking and Reverse Engineering](#hardware-hacking-and-reverse-engineering)
  - [IoT and Embedded Security](#iot-and-embedded-security)
  - [Embedded Systems Development](#embedded-systems-development)
  - [Radio and Wireless Security](#radio-and-wireless-security)
  - [Automotive Security](#automotive-security)
  - [Software Security and Cryptography](#software-security-and-cryptography)
- [Research Papers](#research-papers)
  - [Surveys and SoK Papers](#surveys-and-sok-papers)
  - [Embedded and IoT System Security](#embedded-and-iot-system-security)
  - [Side-Channel, Fault Injection and Hardware Attacks](#side-channel-fault-injection-and-hardware-attacks)
  - [Wireless, Cellular and Automotive Security Papers](#wireless-cellular-and-automotive-security-papers)
- [Real-World Hacks and Case Studies](#real-world-hacks-and-case-studies)
  - [Ecosystem Studies and Conference Talks](#ecosystem-studies-and-conference-talks)
  - [Routers and Edge Devices](#routers-and-edge-devices)
  - [Printers, Cameras and NAS](#printers-cameras-and-nas)
  - [Smart Home and Consumer Devices](#smart-home-and-consumer-devices)
  - [Game Consoles and Media Devices](#game-consoles-and-media-devices)
  - [Mobile Devices and Baseband](#mobile-devices-and-baseband)
  - [Trusted Execution Environments](#trusted-execution-environments)
  - [Medical Devices](#medical-devices)
  - [Energy, Industrial and Critical Infrastructure](#energy-industrial-and-critical-infrastructure)
  - [Automotive Incidents and Research](#automotive-incidents-and-research)
  - [Drones and Robotics](#drones-and-robotics)
  - [Payment Systems and ATMs](#payment-systems-and-atms)
- [Training and Courses](#training-and-courses)
  - [Courses and Workshops](#courses-and-workshops)
  - [Tutorial Series and Technical Background](#tutorial-series-and-technical-background)
- [CTFs and Labs](#ctfs-and-labs)
  - [Vulnerable Firmware and Devices](#vulnerable-firmware-and-devices)
  - [Continuous Learning Platforms](#continuous-learning-platforms)
- [Conferences and Communities](#conferences-and-communities)
  - [Conferences and Villages](#conferences-and-villages)
  - [Online Communities](#online-communities)
- [YouTube Channels, Blogs and Podcasts](#youtube-channels-blogs-and-podcasts)
  - [YouTube Channels](#youtube-channels)
  - [Blogs](#blogs)
  - [Websites and Wikis](#websites-and-wikis)
  - [Podcasts](#podcasts)
- [People to Follow](#people-to-follow)
- [Awesome Lists and Related Resources](#awesome-lists-and-related-resources)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Fundamentals

### Electronics and Embedded Systems Foundations

- [The Big Happy Family of Architectures](https://www.incose.org/docs/default-source/wasatch-chapter-documents/the-big-happy-family-of-architectures-r0.pdf?sfvrsn=613696c6_2) - INCOSE overview of system architecture families and how they relate.
- [System Architecture Process](https://gaudisite.nl/SystemArchitectureProcessPaper.pdf) - Paper on how system architecture is produced and documented.
- [MIT OpenCourseWare 16.842 Fundamentals of Systems Engineering](https://ocw.mit.edu/courses/16-842-fundamentals-of-systems-engineering-fall-2015/) - MIT course notes, lectures and materials on systems engineering.
- [All About Circuits Textbook](https://www.allaboutcircuits.com/textbook/) - Free online textbooks covering DC and AC circuits, semiconductors, digital logic and embedded systems.
- [Electronics Tutorials](https://www.electronics-tutorials.ws/) - Beginner-to-intermediate electronics tutorials: components, power, filters, logic and more.
- [SparkFun Learn](https://learn.sparkfun.com/) - Hands-on tutorials for electronics, microcontrollers, sensors and hardware prototyping.
- [Adafruit Learning System](https://learn.adafruit.com/) - Guides and tutorials for electronics, microcontrollers, wireless and IoT projects.

### Microcontrollers and Architectures

- [Microcontroller](https://en.wikipedia.org/wiki/Microcontroller) - Wikipedia overview of microcontrollers, architectures, memory types and peripherals.
- [Microcontroller Architecture](https://ccrma.stanford.edu/wiki/Microcontroller_Architecture) - Stanford CCRMA wiki on microcontroller internals and instruction sets.
- [8051 Microcontroller Architecture](https://www.tutorialspoint.com/microprocessor/microcontrollers_8051_architecture.htm) - Classic 8051 architecture and programming tutorial.
- [Microcontroller Programming: Step-by-Step Guide](https://www.build-electronic-circuits.com/microcontroller-programming/) - Practical introduction to programming microcontrollers in C.
- [A Beginner's Guide to Microcontrollers](https://www.instructables.com/A-Beginners-Guide-to-Microcontrollers/) - Friendly introduction to what microcontrollers are and how to start.
- [Step-by-Step Guide to Microcontroller Programming](https://hardwarebee.com/step-by-step-guide-to-microcontroller-programming/) - Getting started with microcontroller development workflows.
- [Azeria Labs](https://azeria-labs.com/) - ARM assembly, exploitation and emulation tutorials written for embedded security researchers.
- [ARM Architecture Reference Manuals](https://developer.arm.com/documentation/) - Official ARM documentation for Cortex-A/R/M, AArch64 and debug interfaces.

### Arduino and Rapid Prototyping

- [Programming with Arduino (PDF)](https://www.halvorsen.blog/documents/technology/resources/resources/Arduino/Programming%20with%20Arduino.pdf) - Free book introducing Arduino hardware and C/C++ programming.
- [Arduino For Beginners (PDF)](https://www.makerspaces.com/wp-content/uploads/2017/02/Arduino-For-Beginners.pdf) - Makerspaces guide to Arduino basics: pins, inputs, outputs and sketches.
- [Arduino Documentation](https://docs.arduino.cc/) - Official Arduino tutorials, language reference and hardware documentation.
- [Programming Arduino (PDF mirror)](http://index-of.es/Varios-2/Programming%20Arduino.pdf) - Alternative copy of a practical Arduino programming book.

### IoT Security Standards and Methodologies

- [OWASP Internet of Things Project](https://owasp.org/www-project-internet-of-things/) - Common IoT vulnerabilities, attack surfaces and guidance.
- [OWASP Embedded Application Security Project](https://owasp.org/www-project-embedded-application-security/) - Best practices and hardware/software tool lists for embedded applications.
- [OWASP IoT Security Verification Standard (ISVS)](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) - Requirements and verification levels for IoT security testing.
- [OWASP Firmware Security Testing Methodology](https://scriptingxss.gitbook.io/firmware-security-testing-methodology/) - Step-by-step methodology for firmware security assessments.
- [OWASP IoT Top 10 2018 Mapping Project](https://scriptingxss.gitbook.io/owasp-iot-top-10-mapping-project/) - Maps the OWASP IoT Top 10 to practical tests and tools.
- [Reflecting upon OWASP Top 10 IoT Vulnerabilities](https://web.archive.org/web/2020/https://embedi.org/blog/reflecting-upon-owasp-top-10-iot-vulnerabilities/) - Critical review of the OWASP IoT Top 10 in practice.
- [IoT Security Wiki](https://iotsecuritywiki.com/) - Knowledge base on IoT standards, protocols and security testing.
- [EU Cyber Resilience Act Scope Checker](https://cyberresilienceactdirectory.com/tools/scope-checker) - Free checker for whether a connected hardware or software product falls under the EU Cyber Resilience Act and which product class may apply. (commercial)

### Learn the Hardware Hacking Mindset

- [An Introduction to Hardware Hacking](https://securityboulevard.com/2020/09/an-introduction-to-hardware-hacking/) - Accessible tour of the hardware hacking process, from teardown to firmware.
- [Hardware Hacking for IoT Devices - Offensive IoT Exploitation](https://www.infosecinstitute.com/resources/hacking/hardware-hacking-iot-devices-offensive-iot-exploitation/) - Introduction to hardware attack surfaces in IoT devices.
- [Intro to Hardware Hacking - Dumping Your First Firmware](https://web.archive.org/web/2021/https://blog.nvisium.com/intro-to-hardware-hacking-dumping-your-first-firmware) - Beginner walkthrough of extracting firmware from a real device.
- [Hardware Toolkits for IoT Security Analysis (PDF)](https://web.archive.org/web/2020/https://defcon-nn.ru/0x0B/Hardware%20toolkits%20for%20IoT%20security%20analysis.pdf) - Presentation on the hardware toolkits used in IoT security analysis.
- [Ultimate Hardware Hacking Gear Guide](https://github.com/jcldf/ultimate-hardware-hacking-gear-guide-) - Community guide to the gear used by hardware hackers, with photos and notes.
- [The Hacker's Hardware Toolkit (PDF)](https://github.com/yadox666/The-Hackers-Hardware-Toolkit/blob/master/TheHackersHardwareToolkit.pdf) - Yago Hansen's illustrated collection of hardware gadgets for red teams and pentesters.
- [Reversing 101](https://0xinfection.github.io/reversing/) - Free course covering reverse engineering fundamentals needed for firmware work.

## Hardware Hacking Techniques

> Methodologies and walkthroughs for the main embedded attack surfaces. For the gear needed to perform them, see [Hardware Tools](#hardware-tools).

### Reconnaissance and Teardown

- [FCC ID Database](https://fccid.io/) - Searchable database of FCC equipment authorizations, internal photos, user manuals and schematics.
- [FCC Equipment Authorization Search](https://www.fcc.gov/oet/ea/fccid) - Official FCC database for finding device filings by FCC ID or grantee.
- [iFixit Teardown Guides](https://www.ifixit.com/Guide) - Community teardown guides that show how devices open up and what is inside.
- [Hardware Hacking: Have Fun while Voiding your Warranty (2004)](https://www.elsevier.com/books/hardware-hacking/grand/978-1-932266-83-2) - Joe Grand and colleagues' classic guide to opening and modifying hardware.
- [Ultimate Hardware Hacking Gear Guide](https://github.com/jcldf/ultimate-hardware-hacking-gear-guide-) - Practical gear checklist for teardowns, probing and soldering.
- [The Ultimate Hardware Hacking Gear Guide (Joas) companion XMind](https://github.com/JoasASantos/Awesome-Hardware-and-IoT-Hacking) - This repository's original XMind, XLSX, PDF and PNG study maps.

### UART

- [Reverse Engineering Serial Ports](https://www.devttys0.com/2012/11/reverse-engineering-serial-ports/) - /dev/ttyS0's classic guide to finding and identifying UART pads on a PCB.
- [UART Explained](https://www.mikroe.com/blog/uart-serial-communication) - In-depth explanation of the UART protocol and framing.
- [Serial Terminal Basics](https://learn.sparkfun.com/tutorials/terminal-basics/all) - How to use serial terminals to interact with embedded devices.
- [Intro to Embedded RE - UART Discovery and Firmware Extraction via U-Boot](https://voidstarsec.com/blog/uart-uboot-and-usb) - Finding UART, interrupting U-Boot and extracting firmware over USB.
- [Using UART to Connect to a Chinese IP Camera](https://www.davidsopas.com/using-uart-to-connect-to-a-chinese-ip-cam/) - Practical UART access on an IP camera.
- [UART Connections and Dynamic Analysis on Linksys E1000](https://www.youtube.com/watch?v=ix6rSV2Dj44) - Video walkthrough of UART access and firmware analysis on a Linksys router.
- [Accessing and Dumping Firmware Through UART](https://www.cyberark.com/resources/threat-research-blog/fantastic-rootkits-and-where-to-find-them-part-1) - CyberArk research showing firmware extraction over UART.
- [Bus Pirate](https://www.sparkfun.com/products/12942) - Low-cost universal bus interface for UART, SPI, I2C, JTAG and more.

### JTAG

- [Hardware Hacking 101: Introduction to JTAG](https://www.riverloopsecurity.com/blog/2021/05/hw-101-jtag/) - River Loop Security's practical introduction to JTAG.
- [How to Find the JTAG Interface](https://www.youtube.com/watch?v=_FSM_10JXsM) - Video guide to locating JTAG pins on a target board.
- [Analyzing JTAG](https://nse.digital/pages/guides/hardware/jtag.html) - Guide to JTAG analysis with open-source tools.
- [Bus Pirate JTAG Connections with OpenOCD](https://web.archive.org/web/2020/https://research.kudelskisecurity.com/2014/05/01/jtag-debugging-made-easy-with-bus-pirate-and-openocd/) - Using a Bus Pirate and OpenOCD for JTAG debugging.
- [Extracting Firmware from External Memory via JTAG](https://www.youtube.com/watch?v=IadnBUJAvks) - Video demonstration of firmware extraction through JTAG.
- [The Hitchhacker's Guide to iPhone Lightning and JTAG Hacking (PDF)](https://media.defcon.org/DEF%20CON%2030/DEF%20CON%2030%20presentations/stacksmashing%20-%20The%20hitchhackers%20guide%20to%20iPhone%20Lightning%20%20%20JTAG%20hacking.pdf) - DEF CON 30 talk on reverse engineering the iPhone Lightning connector and JTAG.
- [Debugging AVR Microcontrollers Through JTAG](https://hev0x.github.io/posts/debugging-avr-with-atmelice-and-gdb/) - JTAG debugging of AVR chips with Atmel-ICE and GDB.
- [JTAGenum](https://github.com/cyphunk/JTAGenum) - Adds JTAG pin discovery capabilities to an Arduino.
- [JTAGulator](https://www.adafruit.com/product/1550) - Open-source tool that finds JTAG, UART and SWD pinouts automatically.

### SWD (Serial Wire Debug)

- [SWD Protocol Overview](https://www.hardbreak.wiki/hardware-hacking/interface-interaction/jtag-swd/swd) - HardBreak wiki overview of the ARM Serial Wire Debug interface.
- [Unveiling Vulnerabilities: Exploring SWD Attack Surface in Hardware](https://web.archive.org/web/2024/https://redfoxsec.com/blog/unveiling-vulnerabilities-exploring-swd-attack-surface-in-hardware/) - Attack surface and exploitation notes for SWD.
- [Introduction to the ARM Serial Wire Debug Protocol](https://developer.arm.com/documentation/ihi0031/a/The-Serial-Wire-Debug-Port--SW-DP-/Introduction-to-the-ARM-Serial-Wire-Debug--SWD--protocol) - Official ARM SWD specification introduction.
- [Serial Wire Debug and CoreSight Architecture (PDF)](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imxrt/4786/2/Serial_Wire_Debug.pdf) - NXP technical paper on SWD and CoreSight.
- [LibSWD](https://github.com/cederom/LibSWD) - Open library for Serial Wire Debug.
- [OpenOCD](https://openocd.org/) - Free on-chip debugging, in-system programming and boundary-scan testing.
- [pyOCD](https://github.com/pyocd/pyOCD) - Python-based tool and library for programming and debugging ARM Cortex-M microcontrollers.
- [Black Magic Probe](https://black-magic.org/) - Open-source JTAG/SWD debug probe with a built-in GDB server.
- [DAPLink](https://github.com/ARMmbed/DAPLink) - ARM's open-source firmware for SWD debug and drag-and-drop programming interfaces.
- [ST-Link](https://www.st.com/en/development-tools/st-link-v2.html) - STMicroelectronics debug probe and programmer for STM32 and STM8 (commercial).

### SPI and Flash Memory Extraction

- [Dumping Firmware from a Device Using a Bus Pirate - SPI](https://www.iotpentest.com/2019/06/dumping-firmware-from-device-using.html) - Classic guide to dumping SPI flash with a Bus Pirate.
- [Extracting Flash Memory over SPI](https://web.archive.org/web/2023/https://akimbocore.com/article/extracting-flash-memory-over-spi/) - How to read SPI flash contents in-circuit and off-board.
- [Extracting Firmware from Embedded Devices (SPI NOR Flash)](https://www.youtube.com/watch?v=nruUuDalNR0) - Video walkthrough of SPI NOR flash extraction.
- [How to Flash a Chip of a Router with a Programmer](https://www.youtube.com/watch?v=fbt4OJXJdOc) - Using a programmer to read, write and repair router flash chips.
- [BasicFUN Series: Hardware Analysis and SPI Flash Extraction](https://wrongbaud.github.io/posts/BasicFUN-flashing/) - Wrongbaud's step-by-step SPI flash extraction.
- [BasicFUN Series: Reverse Engineering Firmware and Reflashing SPI Flash](https://wrongbaud.github.io/posts/BasicFUN-rom-analysis/) - Analyzing an extracted firmware image and writing it back.
- [TPM 2.0: Extracting BitLocker Keys Through SPI](https://lucasteske.dev/2024/01/tpm2-bitlocker-keys) - Sniffing SPI traffic between a CPU and TPM to recover BitLocker keys.
- [flashrom](https://github.com/flashrom/flashrom) - Tool for detecting, reading, writing, verifying and erasing flash chips.
- [Firmware Mod Kit](https://github.com/rampageX/firmware-mod-kit) - Extraction and repacking tools for many embedded firmware container formats.
- [The SRecord Package](http://srecord.sourceforge.net/) - Collection of tools for manipulating EPROM files and converting many binary formats.
- [EEPROM Reader and SOIC Cable](https://www.sparkfun.com/products/13153) - Clips and cables for reading SOIC flash and EEPROM chips in-circuit.

### I2C and I3C

- [IoT Security Part 16: Hardware Attack Surface I2C](https://payatu.com/masterclass/iot-security-part-16-101-hardware-attack-surface-i2c/) - Payatu masterclass on attacking I2C buses.
- [HackTricks: I2C](https://book.hacktricks.xyz/todo/hardware-hacking/i2c) - HackTricks notes on I2C exploitation.
- [Non-invasive I2C Hardware Trojan Attack Vector (PDF)](https://hal.science/hal-03703165/document) - Academic paper on I2C hardware Trojan attacks.
- [Safeguarding SPI, I2C and I3C Protocols](https://ez.analog.com/ez-blogs/b/engineering-mind/posts/do-your-embedded-systems-safeguard-against-threats-to-spi-i2c-and-i3c) - Analog Devices on threats and protections for SPI, I2C and I3C.
- [i2c-tools](https://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git) - Userspace tools for probing and interacting with I2C buses on Linux.
- [I2C Hardware Hacking Cheatsheet](https://github.com/arunmagesh/hw_hacking_cheatsheet) - Community cheatsheet covering I2C, SPI, UART and JTAG identification.

### eMMC, NAND and Chip-off

- [Hardware Hacking 101: Identifying and Dumping eMMC Flash](https://www.riverloopsecurity.com/blog/2020/03/hw-101-emmc/) - River Loop Security's guide to finding and dumping eMMC.
- [eMMC Protocol](https://prodigytechno.com/emmc-protocol/) - Overview of the eMMC protocol, commands and bus operation.
- [RPMB: A Secret Place Inside the eMMC](https://sergioprado.blog/rpmb-a-secret-place-inside-the-emmc/) - Explanation of the Replay Protected Memory Block in eMMC.
- [eMMC Data Recovery from a Damaged Smartphone](https://dangerouspayload.com/2018/10/24/emmc-data-recovery-from-damaged-smartphone/) - Chip-off style eMMC reading from damaged hardware.
- [Unleash Your Smart-Home Devices: Vacuum Cleaning Robot Hacking](https://media.ccc.de/v/34c3-9147-unleash_your_smart-home_devices_vacuum_cleaning_robot_hacking) - 34C3 talk covering flash extraction and analysis of a smart vacuum.
- [dumpflash](https://github.com/ohjeongwook/dumpflash) - Low-level NAND flash dump and parsing utility.
- [NAND Flash Data Recovery Notes](https://github.com/ohjeongwook/dumpflash) - Companion notes for raw NAND reading and reconstruction.

### Side-Channel Analysis

- [Attacks on Implementations of Secure Systems (Course Book)](https://github.com/Yossioren/AttacksonImplementationsCourseBook) - Yossi Oren's full course on side-channel and implementation attacks.
- [Breaking AES with ChipWhisperer](https://www.youtube.com/watch?v=FktI4qSjzaE) - Classic power analysis attack demo against AES.
- [ChipWhisperer Documentation](https://chipwhisperer.readthedocs.io/) - Tutorials, theory and API docs for side-channel and glitching work.
- [EUCLEAK: Side Channel on Infineon Secure Elements](https://ninjalab.io/eucleak/) - NinjaLab's ECDSA side-channel attack on Infineon chips.
- [TPM-FAIL](https://tpm.fail/) - Timing side-channel attacks on TPM implementations.
- [ROCA: Weak RSA Keys from Infineon Chips](https://crocs.fi.muni.cz/public/papers/rsa_ccs17) - Infineon RSA key generation flaw.
- [Hertzbleed](https://www.hertzbleed.com/) - Power side-channel attacks lecturing from remote timing.
- [PLATYPUS: Power Side Channels from Software](https://platypusattack.com/) - Software-based power side channels on Intel SGX.
- [One Glitch to Rule Them All: AMD SEV](https://arxiv.org/abs/2108.04575) - Voltage fault injection against AMD SEV.
- [Power Analysis Attacks on Xilinx Virtex-II Pro Bitstream Encryption](https://eprint.iacr.org/2011/390) - Side-channel attack on FPGA bitstream encryption.
- [ChipWhisperer](https://www.newae.com/chipwhisperer) - Open-source hardware/software platform for side-channel and fault injection (commercial hardware).

### Fault Injection and Glitching

- [Implementing Practical Electrical Glitching Attacks (PDF)](https://blackhat.com/docs/eu-15/materials/eu-15-Giller-Implementing-Electrical-Glitching-Attacks.pdf) - Black Hat EU 2015 primer on electrical glitching.
- [How to Voltage Fault Injection](https://www.synacktiv.com/publications/how-to-voltage-fault-injection) - Synacktiv's practical guide to voltage fault injection.
- [SECGLITCHER Part 1: Reproducible Voltage Glitching on STM32](https://sec-consult.com/blog/detail/secglitcher-part-1-reproducible-voltage-glitching-on-stm32-microcontrollers/) - Building reliable voltage glitching setups.
- [Voltage Glitching the STM32L05 Microcontroller](https://blog.syss.com/posts/voltage-glitching-the-stm32l05-microcontroller/) - SySS case study on STM32L05 glitching.
- [NAND Glitching Attack on Wink Hub for Root](https://www.brettlischalk.com/posts/nand-glitching-wink-hub-for-root) - Fault injection against NAND flash to obtain root on a smart hub.
- [NAND Glitching Attack](https://www.youtube.com/watch?v=FVUhVewFmxw) - Video of a voltage glitcher built on an iCEstick FPGA.
- [FPGA Glitching and Side Channel Attacks - Samy Kamkar](https://www.youtube.com/watch?v=oGndiX5tvEk) - Talk on FPGA-based glitching and side channels.
- [Hardware Power Glitch Attack - rhme2 Fiesta](https://www.youtube.com/watch?v=6Pf3pY3GxBM) - Walkthrough of the rhme2 fault injection challenge.
- [Keys in Flash - Glitching AES Keys from Arduino](https://srfilipek.medium.com/keys-in-a-flash-3e984d0de54b) - Glitching an Arduino to extract AES keys.
- [Pwn the ESP32 Secure Boot](https://web.archive.org/web/2024/https://limitedresults.com/2019/09/pwn-the-esp32-secure-boot/) - Voltage fault injection to bypass ESP32 Secure Boot.
- [Pwn ESP32 Forever: Flash Encryption and Secure Boot Keys Extraction](https://web.archive.org/web/2024/https://limitedresults.com/2019/11/pwn-the-esp32-forever-flash-encryption-and-sec-boot-keys-extraction/) - Fault injection to extract ESP32 flash encryption and secure boot keys.
- [ESP32 Secure Boot Bypass (CVE-2020-13629)](https://raelize.com/blog/espressif-esp32-bypassing-encrypted-secure-boot-cve-2020-13629/) - Raelize's ESP32 secure boot bypass with fault injection.
- [Breaking Code Read Protection on NXP LPC Microcontrollers (PDF)](https://recon.cx/2017/brussels/resources/slides/RECON-BRX-2017-Breaking_CRP_on_NXP_LPC_Microcontrollers_slides.pdf) - Recovering protected firmware on NXP LPC devices.
- [STM32 F0/F1 Read-out Protection Bypasses (PDF)](https://www.usenix.org/system/files/conference/woot17/woot17-paper-obermaier.pdf) - WOOT 2017 paper on bypassing STM32 read-out protection.
- [Xbox 360 Reset Glitch Hack](https://free60.org/Hacks/Reset_Glitch_Hack/) - The legendary reset glitch hack that started modern console glitching.
- [nRF52 APPROTECT Bypass](https://www.cnx-software.com/2020/06/15/nordic-semi-nrf52-wisocs-are-susceptible-to-debug-resurrection-using-approtect-bypass/) - Debug resurrection bypass on Nordic nRF52.
- [RP2350 Secure Boot Hacking Challenge](https://www.usenix.org/conference/woot25/presentation/muench) - Fault injection research on the RP2350 boot ROM.
- [Glitched on Earth: Starlink User Terminal Modchip](https://github.com/KULeuven-COSIC/Starlink-FI) - KU Leuven's fault injection research on Starlink terminals.
- [VoltPillager: Hardware Fault Injection on Intel SGX](https://www.usenix.org/conference/usenixsecurity21/presentation/chen-zitai) - Low-cost voltage fault injection against SGX.
- [wallet.fail: Hacking Hardware Wallets](https://wallet.fail/) - Fault injection and side-channel attacks on hardware wallets.
- [PicoEMP](https://github.com/newaetech/chipshouter-picoemp) - Open-source low-cost electromagnetic fault injection tool.
- [PicoGlitcher](https://github.com/MKesenheimer/PicoGlitcher) - Open-source voltage glitcher based on the Raspberry Pi Pico.
- [ChipWhisperer Glitching Documentation](https://chipwhisperer.readthedocs.io/en/latest/) - Official tutorials for voltage glitching with ChipWhisperer.

### PCB Reverse Engineering

- [The Art of PCB Reverse Engineering](https://www.amazon.com/Art-Pcb-Reverse-Engineering-Keng-Tiong/dp/1499323441) - Keng Tiong's book on reconstructing schematics from physical boards.
- [Manual PCB-RE: The Essentials](https://www.amazon.com/Manual-PCB-RE-Essentials-Keng-Tiong/dp/B0974Z3NDS) - Second book on practical PCB reverse engineering.
- [PCB Reverse Engineering: The Tools and Techniques](https://www.eevblog.com/forum/) - EEVblog forum threads with hands-on PCB reverse engineering techniques.
- [KiCad](https://www.kicad.org/) - Open-source EDA suite commonly used to redraw recovered schematics and PCBs.
- [PCBite Probing Kit](https://www.pcbite.com/) - Magnetic PCB holder and fine-pitch probes for safe probing and measurement.
- [Open Boardview](https://github.com/OpenBoardView/OpenBoardView) - Open-source viewer for boardview files used in PCB repair and reverse engineering.

### Secure Boot and Boot ROM Exploitation

- [Amlogic S905 SoC: Bypassing Secure Boot](https://fredericb.info/2016/10/amlogic-s905-soc-bypassing-not-so.html) - Bypassing the Amlogic S905 secure boot implementation.
- [Breaking Secure Boot on the Silicon Labs Gecko Platform](https://blog.quarkslab.com/breaking-secure-boot-on-the-silicon-labs-gecko-platform.html) - Quarkslab research on Gecko secure boot.
- [Defeating Secure Boot with Symlink Attacks](https://www.anvilsecure.com/blog/defeating-secure-boot-with-symlink-attacks.html) - Exploiting symlinks in the boot chain of embedded devices.
- [U-Boot USB DFU Vulnerability (CVE-2022-2347)](https://research.nccgroup.com/2023/01/20/technical-advisory-u-boot-unchecked-download-size-and-direction-in-usb-dfu-cve-2022-2347/) - U-Boot DFU flaw enabling boot chain attacks.
- [Breaking Secure Boot on Google Nest Hub (2nd Gen)](https://fredericb.info/2022/06/breaking-secure-boot-on-google-nest-hub-2nd-gen-to-run-ubuntu.html) - Running Ubuntu on a Nest Hub by breaking secure boot.
- [Hacking the PS4 - Introduction to PS4's Security](https://cturt.github.io/ps4.html) - Comprehensive write-up of PS4 hardware and software security.
- [Bypassing Secure Boot using Fault Injection (PDF)](https://raelize.com/upload/research/2016/2016_BlackHat-EU_Bypassing-Secure-Boot-Using-Fault-Injection_NT-AS.pdf) - Black Hat EU 2016 tutorial on fault injection against secure boot.
- [Android Verified Boot 2.0](https://source.android.com/docs/security/features/verifiedboot/avb) - Official documentation for Android Verified Boot, useful as a reference design.
- [UEFI Security Resources](https://github.com/binarly-io/fwhunt-scan) - Binarly's fwhunt-scan for analyzing UEFI firmware and bootkit exposure.

### USB and BadUSB

- [All About USB-C: Introduction for Hackers](https://hackaday.com/2022/12/06/usb-c-introduction-for-hackers/) - Hackaday's deep dive into USB-C for hardware hackers.
- [BadUSB: Reprogrammed USB Controllers](https://srlabs.de/blog/usb-peripherals-turn) - SR Labs research that introduced BadUSB.
- [How to Weaponize the Yubikey](https://www.blackhillsinfosec.com/how-to-weaponize-the-yubikey/) - Black Hills Information Security on turning a YubiKey into an HID attack tool.
- [Hi, My Name is Keyboard (CVE-2024-0230)](https://github.com/skysafe/reblog/blob/main/cve-2024-0230/README.md) - Bluetooth and USB HID injection research by SkySafe.
- [FaceDancer](https://github.com/greatscottgadgets/facedancer) - Python framework for USB device emulation and fuzzing.
- [LUNA](https://github.com/greatscottgadgets/luna) - USB research device based on the GreatFET platform.
- [USB Rubber Ducky](https://shop.hak5.org/products/usb-rubber-ducky) - Programmable HID attack platform (commercial).
- [Digispark ATtiny85 USB](https://github.com/digistump/DigistumpArduino) - Low-cost ATtiny85 board commonly reprogrammed as a BadUSB device.

### PCIe, DMA and Chip-Level Attacks

- [A Practical Tutorial on PCIe for Total Beginners on Windows - Part 1](https://ctf.re/windows/kernel/pcie/tutorial/2023/02/14/pcie-part-1/) - Understanding PCIe from a hacker's perspective.
- [A Practical Tutorial on PCIe for Total Beginners on Windows - Part 2](https://ctf.re/kernel/pcie/tutorial/dma/mmio/tlp/2024/03/26/pcie-part-2/) - DMA, MMIO and TLP details for PCIe reverse engineering.
- [PCIe DMA Attack against a Secured Jetson Nano (CVE-2022-21819)](https://www.thegoodpenguin.co.uk/blog/pcie-dma-attack-against-a-secured-jetson-nano-cve-2022-21819/) - DMA attack against a secured Jetson Nano.
- [Thunderclap](https://thunderclap.io/) - Research on DMA vulnerabilities in Thunderbolt and USB-C.
- [PCILeech](https://github.com/ufrisk/pcileech) - Direct memory access attack toolkit over PCIe and Thunderbolt.

### Silicon and Microarchitectural Attacks

- [Rowhammer: Flipping Bits in Memory Without Accessing Them (PDF)](https://people.inf.ethz.ch/omutlu/pub/dram-row-hammer_isca14.pdf) - Original Rowhammer paper by Kim et al.
- [Exploiting the DRAM Rowhammer Bug to Gain Kernel Privileges](https://projectzero.google/2015/03/exploiting-dram-rowhammer-bug-to-gain.html) - Project Zero's Rowhammer exploit.
- [Meltdown](https://meltdownattack.com/) - Meltdown and Spectre paper hub.
- [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/) - Original Spectre attack page and papers.
- [Plundervolt](https://plundervolt.com/) - Software-based fault injection on Intel SGX through voltage scaling.
- [Zenbleed](https://lock.cmpxchg8b.com/zenbleed.html) - AMD Zenbleed register leak.
- [Downfall](https://downfall.page/) - Intel Gather Data Sampling vulnerability.
- [PACMAN](https://pacmanattack.com/) - Bypassing pointer authentication on Apple M1.
- [checkm8](https://github.com/axi0mX/ipwndfu) - The bootrom exploit for many Apple devices.

## Hardware Tools

### General-Purpose Hardware Hacking Tools

- [Bus Pirate](https://www.sparkfun.com/products/12942) - Open-source universal bus interface for UART, SPI, I2C, JTAG, 1-Wire and more.
- [Bus Pirate 5: The Swiss ARRRmy Knife of Hardware Hacking](https://eclypsium.com/blog/bus-pirate-5-the-swiss-arrrmy-knife-of-hardware-hacking/) - Eclypsium review of the Bus Pirate 5 capabilities.
- [Flipper Zero](https://flipperzero.one/) - Portable multi-tool for sub-GHz RF, RFID/NFC, infrared, GPIO and BadUSB experiments.
- [Attify Badge](https://www.attify-store.com/products/attify-badge-assess-security-of-iot-devices) - Multi-interface adapter for UART, JTAG, SPI and I2C with pin headers.
- [HydraBus](https://hydrabus.com/hydrabus-1-0-specifications/) - Open-source multi-tool for hardware debug and bus protocols.
- [Glasgow](https://github.com/GlasgowEmbedded/Glasgow) - Open-source tool for exploring and debugging digital interfaces.
- [GreatFET One](https://greatscottgadgets.com/greatfet/) - Open-source USB hardware exploration platform with a Python API.
- [FaceDancer21](https://github.com/greatscottgadgets/facedancer) - USB emulation and fuzzing hardware.
- [Facedancer](https://github.com/greatscottgadgets/facedancer) - Python USB device emulation framework.
- [RfCat](https://github.com/atlas0fd00m/rfcat) - Programmable sub-GHz radio development platform.
- [Hak5 Field Kits](https://hakshop.com/) - Hak5's collection of pentest hardware: rubber duckies, LAN turtles, pineapples and more.

### Logic Analyzers and Measurement

- [Saleae Logic Analyzers](https://www.saleae.com/) - Popular logic analyzers with protocol decoders and an easy-to-use UI (commercial).
- [Ikalogic Logic Analyzers](https://www.ikalogic.com/) - Alternative logic analyzer family with protocol analysis (commercial).
- [DreamSourceLab DSLogic](https://www.dreamsourcelab.com/) - Open-source-friendly logic analyzers with sigrok support (commercial).
- [sigrok and PulseView](https://sigrok.org/) - Open-source signal analysis suite supporting many logic analyzers and decoders.
- [Analog Discovery 3](https://digilent.com/shop/analog-discovery-3/) - USB oscilloscope, logic analyzer, waveform generator and power supply in one (commercial).
- [Red Pitaya](https://redpitaya.com/) - Reconfigurable instrument replacing oscilloscopes, signal generators and spectrum analyzers (commercial).
- [Bus Blaster](http://dangerousprototypes.com/docs/Bus_Blaster) - High-speed JTAG and bus debugger based on FT2232H.

### Debug Probes and Programmers

- [SEGGER J-Link](https://www.segger.com/products/debug-probes/j-link/) - Widely supported JTAG/SWD debug probes for many CPU cores (commercial).
- [FTDI Adapters](https://ftdichip.com/) - USB-to-UART, JTAG and SPI adapters used by many hardware hacking tools.
- [Picoprobe](https://github.com/raspberrypi/picoprobe) - Raspberry Pi Pico-based USB debugger and programmer for SWD.
- [GoodFET](https://goodfet.sourceforge.net/) - Travis Goodspeed's open-source JTAG and SPI debugger.
- [OpenOCD](https://openocd.org/) - Open-source on-chip debugger and programmer for many targets.

### SDR and Radio Hardware

- [RTL-SDR](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/) - Cheapest way to start with SDR: receive-only coverage from roughly 500 kHz to 1.75 GHz.
- [HackRF One](https://greatscottgadgets.com/hackrf/) - Open-source SDR capable of transmitting and receiving from 1 MHz to 6 GHz (half-duplex).
- [PortaPack and Mayhem Firmware](https://github.com/portapack-mayhem/mayhem-firmware) - Portable screen, controls and firmware for the HackRF One.
- [YardStick One](https://greatscottgadgets.com/yardstickone/) - Half-duplex sub-1 GHz wireless transceiver for RF research.
- [LimeSDR](https://www.crowdsupply.com/lime-micro/limesdr) - Full-duplex SDR covering 100 kHz to 3.8 GHz.
- [BladeRF 2.0 Micro](https://www.nuand.com/bladerf-2-0-micro/) - Full-duplex SDR covering 47 MHz to 6 GHz.
- [USRP B Series](https://www.ettus.com/product-categories/usrp-bus-series/) - Ettus Research full-duplex SDR family from 70 MHz to 6 GHz (commercial).
- [ADALM-PLUTO](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html) - Low-cost Analog Devices SDR learning platform (commercial).
- [PandwaRF](https://pandwarf.com/) - Pocket-sized sub-1 GHz RF capture, analysis and replay tool working with Android or Linux (commercial).
- [Proxmark3 RDV4](https://www.proxmark.com/) - General-purpose RFID research tool covering low frequency (125 kHz) and high frequency (13.56 MHz) tags.

### RFID and NFC Tools

- [Proxmark3 (Iceman Fork)](https://github.com/RfidResearchGroup/proxmark3) - Community-maintained Proxmark3 firmware and client with the richest RFID feature set.
- [Proxmark3 RDV4](https://www.proxmark.com/) - The reference hardware for reading, emulating, sniffing and cracking RFID/NFC tags.
- [ChameleonMini](https://github.com/emsec/ChameleonMini) - Programmable, portable tool for NFC security analysis and card emulation.
- [Chameleon Ultra](https://github.com/RfidResearchGroup/ChameleonUltra) - Next-generation open-source NFC/RFID emulation platform.
- [HydraNFC](https://hydrabus.com/hydranfc-1-0-specifications/) - 13.56 MHz RFID/NFC platform for reading, writing, cracking, sniffing and emulation.
- [libnfc](https://github.com/nfc-tools/libnfc) - Open-source NFC library and command-line tools.
- [MIFARE Classic Tool](https://github.com/ikarus23/MifareClassicTool) - Android app for reading, decoding and cloning MIFARE Classic tags.
- [PN532 NFC/RFID Breakout](https://www.adafruit.com/product/364) - Low-cost NFC controller module for Arduino, Raspberry Pi and custom readers.
- [Flipper Zero](https://flipperzero.one/) - Handheld with 13.56 MHz and 125 kHz RFID/NFC support, iButton and sub-GHz.

### Bluetooth and BLE Hardware

- [Ubertooth One](https://github.com/greatscottgadgets/ubertooth) - Open-source 2.4 GHz wireless platform for Bluetooth experimentation and sniffing.
- [Bluefruit LE Sniffer](https://www.adafruit.com/product/2269) - Easy-to-use Bluetooth Low Energy sniffer with Wireshark integration.
- [nRF52840 Dongle](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-Dongle) - Programmable BLE and 802.15.4 dongle supporting sniffer, BTLEjack and Zigbee experiments.
- [nRF52840 DK](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-DK) - Full-featured development kit for Bluetooth LE, Thread, Zigbee and Matter (commercial).
- [ESP32](https://www.espressif.com/en/products/socs/esp32) - Wi-Fi and Bluetooth SoC widely used for BLE fuzzing, sniffing and research.
- [Sena UD100](https://web.archive.org/web/2020/http://www.senanetworks.com/ud100-g03.html) - Bluetooth USB adapter that supports many BLE research workflows.

### Zigbee, Z-Wave, Thread and Matter Hardware

- [ApiMote](https://www.riverloopsecurity.com/projects/apimote/) - ZigBee/802.15.4 security research hardware compatible with KillerBee.
- [Freakduino](https://freaklabsstore.com/index.php?main_page=product_info&cPath=22&products_id=219) - Low-cost wireless Arduino board that can act as an 802.15.4 sniffer.
- [RaspBee](https://phoscon.de/en/raspbee/) - Zigbee gateway module for Raspberry Pi (commercial).
- [ATUSB](http://shop.sysmocom.de/products/atusb) - Open IEEE 802.15.4 USB adapter from sysmocom.
- [nRF52840 Dongle](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-Dongle) - Supports Zigbee and Thread packet sniffing through Nordic's tools.
- [OpenThread](https://github.com/openthread/openthread) - Google's open-source Thread implementation for building and researching Thread nodes.
- [Connected Home over IP (Matter)](https://github.com/project-chip/connectedhomeip) - Reference implementation and tools for the Matter smart home standard.

### Cellular and SIM Hardware

- [SIMtrace2](https://osmocom.org/projects/simtrace2/wiki) - Osmocom open hardware for SIM card tracing and man-in-the-middle research.
- [OsmocomBB Supported Phones](https://osmocom.org/projects/baseband/wiki/Phones) - List of baseband chips/phones supported by the OsmocomBB firmware project.
- [Fake BTS Detector SCL-8521](https://www.shoghicom.com/fake-bts-detector.php) - Commercial detector for rogue GSM base stations (commercial).

### Side-Channel and Glitching Hardware

- [ChipWhisperer](https://www.newae.com/chipwhisperer) - Open-source hardware/software platform for side-channel power analysis and glitching (commercial hardware).
- [ChipWhisperer-Nano](https://www.newae.com/product-page/chipwhisperer-nano) - Low-cost entry-level ChipWhisperer for learning power analysis (commercial).
- [PicoEMP](https://github.com/newaetech/chipshouter-picoemp) - Open-source electromagnetic fault injection tool based on the Raspberry Pi Pico.
- [PicoGlitcher](https://github.com/MKesenheimer/PicoGlitcher) - Open-source voltage glitching tool and shield for the Raspberry Pi Pico.
- [ChipWhisperer Crowbar](https://chipwhisperer.readthedocs.io/en/latest/) - Tutorials for building and using crowbar voltage glitching setups.

### Red Team Hardware and Implants

- [Hak5 WiFi Pineapple](https://shop.hak5.org/products/wifi-pineapple) - Wireless auditing platform for rogue access point, evil twin and Wi-Fi attack simulations (commercial).
- [Hak5 WiFi Nugget](https://shop.hak5.org/products/wifi-nugget) - Tiny wireless attack and pentest platform for Wi-Fi, Bluetooth and 2.4 GHz (commercial).
- [Hak5 LAN Turtle](https://shop.hak5.org/products/lan-turtle) - Covert ethernet drop device for network access and remote shell scenarios (commercial).
- [Hak5 Bash Bunny](https://shop.hak5.org/products/bash-bunny) - USB attack platform combining HID, ethernet and storage emulation (commercial).
- [O.MG Cable](https://o.mg.lol/) - Lightning/USB-C cable with a covert implant for authorized red team operations (commercial).
- [Throwing Star LAN Tap](https://greatscottgadgets.com/throwingstar/) - Passive Ethernet tap for capturing traffic without interrupting the link.
- [Pwnagotchi](https://pwnagotchi.ai/) - Pwnagotchi turns a Raspberry Pi into an autonomous Wi-Fi handshake collector.
- [ESP8266 Deauther](https://github.com/SpacehuhnTech/esp8266_deauther) - Deauther and beacon spam firmware for ESP8266 boards with a web interface.
- [NullSec Ducky Payloads](https://github.com/bad-antics/nullsec-ducky-payloads) - Collection of USB Rubber Ducky payloads for Windows, macOS and Linux.
- [NullSec Flipper Suite](https://github.com/bad-antics/nullsec-flipper-suite) - Flipper Zero payload collection for RF, RFID/NFC, BadUSB and infrared.
- [NullSec Pineapple Suite](https://github.com/bad-antics/nullsec-pineapple-suite) - WiFi Pineapple payload collection for wireless reconnaissance and attacks.

### Red Team and Physical Security Toolkit

> Typical contents of a physical red team kit, from the author's original notes. Use only inside a signed scope of work and with a real letter of authorization.

- **Entry and lock bypass:** pocket lock picks, expanded backpack pick set, under-the-door tool, shove knife, crash bar tool, snap gun with interchangeable needles, dimple lock gun, tubular lock picks, wafer and warded pick set, fire/emergency elevator key set.
- **Covert entry aids:** canned air and hand warmers (request-to-exit bypass tests), leather gloves, low-lumen flashlight, multi-tool, snake camera for ceilings and floors, props for social engineering guises.
- **Electronics and network:** USB keylogger, Hak5 Rubber Ducky, Hak5 LAN Turtle, LAN Tap, WiFi Pineapple, rogue access point (PwnPlug, Raspberry Pi, etc.), 15 dBi directional Wi-Fi antenna, malicious drops (USB, etc.), Nexus 7 running NetHunter with a TP-Link adapter.
- **Documents and capture:** laptop, external hard drive, camera or smartphone, body camera (with client approval), real and decoy letters of authorization, RTFM: Red Team Field Manual.
- **Power and cables:** USB cables in all flavors (A, B, mini, micro, OTG), SD and microSD cards, extra power packs and batteries.
- **Where to buy gear:** [Sparrows Lock Picks](https://www.sparrowslockpicks.com/), [Hacker Warehouse](https://hackerwarehouse.com/), [Hak5 Shop](https://shop.hak5.org/).

### Soldering, Rework and Bench Gear

- [Pinecil](https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron/) - Open-source USB-C smart soldering iron with portable firmware.
- [Hakko FX-888D](https://www.hakko.com/english/products/hakko_fx888d.html) - Popular temperature-controlled soldering station (commercial).
- [PCBite Probing Kit](https://www.pcbite.com/) - Magnetic PCB holder and fine-pitch probes for hands-free probing.
- [Chip Quick SMD Removal Alloy](https://www.chipquik.com/) - Low-temperature alloy for removing surface-mount components (commercial).

## Firmware Security

### Firmware Extraction and Unpacking

- [binwalk](https://github.com/ReFirmLabs/binwalk) - Scans binaries for signatures and extracts embedded file systems and containers.
- [unblob](https://github.com/onekey-sec/unblob) - Fast, frictionless extraction of unknown firmware images with many format handlers.
- [FACT Extractor](https://github.com/fkie-cad/fact_extractor) - Detects container formats automatically and runs the right extraction tool.
- [Firmware Mod Kit](https://github.com/rampageX/firmware-mod-kit) - Extraction and repacking toolkit for common router firmware formats.
- [firmware.center](https://firmware.center/) - Large archive of vendor firmware images for research.
- [Firmware Analysis and Reversing](https://www.youtube.com/watch?v=G0NNBloGIvs) - Video introduction to unpacking and inspecting firmware images.
- [Hands-on Firmware Extraction, Exploration and Emulation](https://github.com/onekey-sec/BHEU23-firmware-workshop) - Black Hat EU 2023 workshop materials from the unblob team.
- [Intro to Embedded RE Series](https://voidstarsec.com/blog/intro-to-embedded-part-1) - Voidstar Security's step-by-step embedded reverse engineering series.
- [Router Analysis Part 1: UART Discovery and SPI Flash Extraction](https://wrongbaud.github.io/posts/router-teardown/) - Wrongbaud's teardown workflow from opening a router to extracting firmware.
- [Hardware Hacking Tutorial: Dumping and Reversing Firmware](https://ivanorsolic.github.io/post/hardwarehacking1/) - End-to-end example of dumping and reversing firmware.
- [Retrofitting Encrypted Firmware is a Bad Idea](https://haxx.in/posts/wtm-wtf/) - Exploiting weak encryption in firmware update packages.

### Static Analysis and Firmware Frameworks

- [EMBA](https://github.com/e-m-b-a/emba) - Embedded Linux firmware analyzer with automated extraction, static checks and security reports.
- [FACT](https://github.com/fkie-cad/FACT_core) - Firmware Analysis and Comparison Tool: extraction, plug-in based analysis and version diffing.
- [FwAnalyzer](https://github.com/cruise-automation/fwanalyzer) - Rule-based firmware security checks designed for DevSecOps pipelines.
- [Firmwalker](https://craigsmith.net/firmwalker/) - Simple script that searches extracted firmware for interesting files and strings.
- [Trommel](https://github.com/CERTCC/trommel) - Searches extracted firmware images for interesting files and information.
- [Firmware Slap](https://github.com/ChrisTheCoolHut/Firmware_Slap) - Finds firmware vulnerabilities through concolic analysis and function clustering.
- [cwe_checker](https://github.com/fkie-cad/cwe_checker) - Finds vulnerable patterns in ELF binaries for x86, ARM, MIPS and bare metal.
- [ByteSweep](https://gitlab.com/bytesweep/bytesweep) - Firmware security analysis platform.
- [BINSEC](https://github.com/binsec/binsec) - Binary analysis framework with symbolic execution and fuzzing for firmware.
- [Checksec.sh](https://github.com/slimm609/checksec.sh) - Checks which hardening features (NX, PIE, RELRO, canaries) a binary was built with.
- [Symbolic Execution to Detect UEFI Vulnerabilities](https://binarly.io/posts/Using_Symbolic_Execution_to_Detect_UEFI_Firmware_Vulnerabilities/index.html) - Binarly's approach to UEFI static analysis.
- [EXPLIoT](https://gitlab.com/expliot_framework/expliot) - Pentest framework, like Metasploit but specialized for IoT.
- [RouterSploit](https://github.com/threat9/routersploit) - Exploitation framework dedicated to embedded devices.
- [HomePWN](https://github.com/ElevenPaths/HomePWN) - Swiss Army Knife for pentesting IoT devices.
- [IoTSecFuzz](https://gitlab.com/invuls/iot-projects/iotsecfuzz) - Automates IoT security analysis across hardware, software and communication layers.
- [PRET](https://github.com/RUB-NDS/PRET) - Printer Exploitation Toolkit for network and USB printers.
- [KillerBee](https://github.com/riverloopsec/killerbee) - Framework for testing and auditing ZigBee and IEEE 802.15.4 networks.
- [HAL - The Hardware Analyzer](https://github.com/emsec/hal) - Reverse engineering and manipulation framework for gate-level netlists.
- [Shambles](https://boschko.ca/shambles/) - Next-generation IoT reverse engineering tool for HTTP endpoints in firmware.

### Emulation and Dynamic Analysis

- [Firmadyne](https://github.com/firmadyne/firmadyne) - Automated emulation and dynamic analysis of Linux-based firmware.
- [FirmAE](https://github.com/pr0v3rbs/FirmAE) - Improved firmware emulation with higher success rates than Firmadyne.
- [Firmware Analysis Toolkit](https://github.com/attify/firmware-analysis-toolkit) - Attify's wrapper that automates extraction, emulation and scanning.
- [QEMU](https://www.qemu.org/) - The machine emulator at the core of most firmware emulation workflows.
- [Qiling Framework](https://github.com/qilingframework/qiling) - Binary emulation framework with OS-level API emulation for embedded firmware.
- [Unicorn Engine](https://github.com/unicorn-engine/unicorn) - Lightweight CPU emulator used inside many firmware analysis tools.
- [Avatar2](https://github.com/avatartwo/avatar2) - Dynamic analysis framework orchestrating emulators, debuggers and real hardware.
- [Renode](https://github.com/renode/renode) - Open-source simulator for embedded systems, networks and multi-node setups.
- [HALucinator](https://github.com/embedded-sec/halucinator) - Firmware emulation through abstraction-layer reuse.
- [FirmWire](https://github.com/FirmWire/FirmWire) - Baseband firmware emulation platform for security analysis.
- [PANDA](https://github.com/panda-re/panda) - Platform for architecture-neutral dynamic analysis.
- [SymQEMU](https://github.com/eurecom-s3/symqemu) - QEMU fork enabling concolic/symbolic execution of binaries.
- [EMUX](https://github.com/therealsaumil/emux) - Firmware emulation toolkit for router exploitation with GDB support.
- [Emulating ARM Router Firmware - Azeria Labs](https://azeria-labs.com/emulating-arm-firmware/) - Step-by-step ARM router firmware emulation guide.
- [Emulating IoT Firmware Made Easy](https://boschko.ca/qemu-emulating-firmware/) - Practical QEMU emulation of IoT firmware images.
- [Debugging D-Link: Emulating Firmware and Hacking Hardware](https://www.greynoise.io/blog/debugging-d-link-emulating-firmware-and-hacking-hardware) - Emulating D-Link firmware to reach a hardware debug shell.
- [Qiling and Binary Emulation for Automatic Unpacking](https://kernemporium.github.io/articles/en/auto_unpacking/m.html) - Using Qiling for automated unpacking of binaries.
- [Emulating RH850 Architecture with Unicorn Engine](https://blog.quarkslab.com/emulating-rh850-architecture-with-unicorn-engine.html) - Quarkslab's Unicorn-based emulator for an automotive MCU architecture.

### Fuzzing

- [AFL++](https://github.com/AFLplusplus/AFLplusplus) - The de facto community fork of AFL with many instrumentation and scheduling improvements.
- [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - In-process, coverage-guided fuzzing engine built into LLVM.
- [boofuzz](https://github.com/jtpereyda/boofuzz) - Python network protocol fuzzing framework, successor of Sulley.
- [Fuzzowski](https://github.com/nccgroup/fuzzowski) - NCC Group's network protocol fuzzer for hardware and embedded targets.
- [syzkaller](https://github.com/google/syzkaller) - Coverage-guided kernel fuzzer used for Linux and other kernels.
- [Fuzzware](https://github.com/fuzzware-fuzzer/fuzzware) - Automated rehosting and fuzzing of embedded firmware.
- [FIRM-AFL](https://www.usenix.org/conference/usenixsecurity19/presentation/zheng) - High-throughput greybox fuzzing of IoT firmware.
- [Snipuzz](https://arxiv.org/pdf/2105.05445.pdf) - Black-box fuzzing of IoT firmware by mutating message snippets.
- [Frankenstein](https://github.com/seemoo-lab/frankenstein) - Broadcom/Cypress firmware emulation for fuzzing Bluetooth and Wi-Fi stacks.
- [AFL Training Exercises](https://github.com/mykter/afl-training) - Hands-on exercises for learning AFL and afl-fuzz workflows.
- [Fuzzing IoT Devices - Part 1](https://blog.attify.com/fuzzing-iot-devices-part-1/) - Attify's introduction to fuzzing IoT devices.
- [Fuzzing IoT Binaries with AFL - Part 2](https://blog.attify.com/fuzzing-iot-binaries-with-afl-part-ii/) - Applying AFL to IoT binaries.
- [Awesome Embedded Fuzzing](https://github.com/andreia-oca/awesome-embedded-fuzzing) - Curated list of embedded and firmware fuzzing resources.

### Reverse Engineering Tools

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - NSA's open-source software reverse engineering suite with decompilers for many architectures.
- [IDA Pro and IDA Free](https://hex-rays.com/ida-pro/) - Industry-standard disassembler and decompiler (commercial, free version available).
- [Radare2](https://www.rada.re/n/) - Advanced command-line reverse engineering framework.
- [Rizin](https://github.com/rizinorg/rizin) - Community fork of radare2 with a cleaner architecture.
- [Cutter](https://github.com/rizinorg/cutter) - Free and open-source GUI built on Rizin.
- [Binary Ninja](https://binary.ninja/) - Modern reverse engineering platform with a powerful API (commercial).
- [GDB](https://www.sourceware.org/gdb/) - The GNU debugger, indispensable for embedded Linux work.
- [pwndbg](https://github.com/pwndbg/pwndbg) - GDB plugin that makes exploitation and debugging much nicer.
- [GEF](https://github.com/hugsy/gef) - GDB Enhanced Features for exploit developers and reverse engineers.
- [Frida](https://frida.re/) - Dynamic instrumentation toolkit for native apps and embedded targets.
- [angr](https://github.com/angr/angr) - Python binary analysis platform with symbolic execution.
- [RetDec](https://github.com/avast/retdec) - Retargetable machine-code decompiler.
- [Diaphora](https://github.com/joxeankoret/diaphora) - Program diffing plugin for IDA and Ghidra.
- [Ghidriff](https://github.com/clearbluejar/ghidriff) - Ghidra binary diffing engine for patch analysis.
- [x64dbg](https://x64dbg.com/) - Open-source Windows debugger for binary analysis.
- [Capstone](https://www.capstone-engine.org/) - Lightweight multi-architecture disassembly framework.
- [ROPgadget](https://github.com/JonathanSalwan/ROPgadget) - Finds ROP gadgets in binaries for exploitation.
- [pwntools](https://github.com/Gallopsled/pwntools) - CTF framework and exploit development library for Python.
- [Reversing Firmware with Radare](https://www.bored-nerds.com/reversing/radare/automotive/2019/07/07/reversing-firmware-with-radare.html) - Practical firmware reversing with radare2.
- [Reverse Engineering with Ghidra: Breaking Firmware Encryption](https://www.youtube.com/watch?v=4urMITJKQQs) - Video walkthrough of reversing an encryption scheme in Ghidra.
- [Reversing ESP8266 Firmware - Part 1](https://boredpentester.com/reversing-esp8266-firmware-part-1/) - Reversing an ESP8266 firmware image.
- [Ghidra Class - Debugger](https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs/GhidraClass/Debugger) - Official Ghidra training materials, including the debugger.
- [Extending Ghidra Part 1: Setting up a Development Environment](https://voidstarsec.com/blog/ghidra-dev-environment) - Writing Ghidra extensions and processor modules.

### ARM Exploitation and Assembly

- [ARM Exploitation for IoT (PDF)](https://www.exploit-db.com/docs/english/43906-arm-exploitation-for-iot.pdf) - Exploit Database paper on ARM exploitation for IoT devices.
- [Damn Vulnerable ARM Router (DVAR)](https://blog.exploitlab.net/2018/01/dvar-damn-vulnerable-arm-router.html) - Deliberately vulnerable ARM router for learning firmware exploitation.
- [Exploit Education](https://exploit.education/) - Free exploitation challenges and training VM images.
- [A Guide to ARM64 / AArch64 Assembly on Linux](https://web.archive.org/web/2024/https://modexp.wordpress.com/2018/10/30/arm64-assembly/) - Detailed AArch64 assembly reference.
- [ARM64 Reversing and Exploitation Series](https://8ksec.io/arm64-reversing-and-exploitation-part-1-arm-instruction-set-simple-heap-overflow/) - 8ksec series on ARM64 reversing and exploitation.
- [A Noob's Guide to ARM Exploitation](https://ad2001.gitbook.io/a-noobs-guide-to-arm-exploitation/) - Entry-level guide to ARM exploitation.
- [AZM Online ARM Assembler](https://azeria-labs.com/azm/) - Online ARM assembler by Azeria Labs.
- [Compiler Explorer](https://godbolt.org/) - Interactive online compiler that shows assembly output for C, C++, Rust, Go and more.

### OTA and Update Security

- [Security Considerations for OTA Software Updates for IoT Gateway Devices](https://stackoverflow.blog/2020/12/14/security-considerations-for-ota-software-updates-for-iot-gateway-devices/) - Practical security checklist for over-the-air update systems.
- [IoT Firmware Security and Update Mechanisms](https://www.encryptionconsulting.com/iot-firmware-security-and-update-mechanisms-a-deep-dive/) - Overview of update architectures and their risks.
- [The Update Framework (TUF)](https://theupdateframework.io/) - Framework for secure software update systems.
- [Uptane](https://uptane.org/) - Secure over-the-air update framework designed for automotive systems.
- [SWUpdate](https://github.com/sbabic/swupdate) - Open-source update agent for embedded Linux devices.
- [RAUC](https://rauc.io/) - Robust Auto-Update Controller for embedded Linux systems.

## Embedded OS and RTOS Security

### RTOS and Embedded OS Projects

- [Zephyr Project](https://www.zephyrproject.org/) - Scalable open-source RTOS for resource-constrained devices with a security-focused development process.
- [Zephyr Security Vulnerabilities](https://docs.zephyrproject.org/latest/security/vulnerabilities.html) - Official Zephyr vulnerability tracker and advisories.
- [MCUboot](https://github.com/mcu-tools/mcuboot) - Secure bootloader for microcontroller-based systems, used by Zephyr and others.
- [FreeRTOS](https://www.freertos.org/) - Widely deployed real-time operating system for microcontrollers.
- [Eclipse ThreadX](https://github.com/eclipse-threadx/threadx) - Production-grade RTOS with safety certifications, now open source under the Eclipse Foundation.
- [RIOT OS](https://www.riot-os.org/) - Open-source IoT operating system with a focus on low-power wireless and security.
- [Contiki-NG](https://github.com/contiki-ng/contiki-ng) - OS for low-power IoT devices with 6LoWPAN, RPL and CoAP support.
- [Apache NuttX](https://github.com/apache/nuttx) - POSIX-compliant RTOS used in many embedded and IoT products.
- [OpenWrt](https://openwrt.org/) - Linux distribution for embedded devices and a very common firmware analysis target.

### RTOS Security Research

- [NCC Group Zephyr and MCUboot Security Assessment](https://www.nccgroup.com/us/research-blog/research-report-zephyr-and-mcuboot-security-assessment/) - Security review of Zephyr and MCUboot.
- [Zephyr and MCUboot Vulnerabilities](https://web.archive.org/web/2024/https://embeddedcomputing.com/technology/open-source/linux-freertos-related/another-iot-security-uh-oh-26-flaws-in-open-source-zephyr-and-mcuboot-stacks) - Coverage of the 26 flaws found in Zephyr and MCUboot.
- [FreeRTOS TCP/IP Stack Vulnerabilities](https://hub.packtpub.com/freertos-affected-by-13-vulnerabilities-in-its-tcp-ip-stack/) - Overview of 13 vulnerabilities in the FreeRTOS+TCP stack.
- [Exploiting Memory Corruption in FreeRTOS](https://shmoo.gitbook.io/2016-shmoocon-proceedings/bring_it_on/01_exploiting_memory_corruption) - ShmooCon paper on memory corruption exploitation in FreeRTOS.
- [RTOS Security Analysis (USENIX Security 2025)](https://www.usenix.org/system/files/usenixsecurity25-shao.pdf) - Academic analysis of security flaws across real-time operating systems.
- [Embedded Linux Security Handbook](https://www.packtpub.com/en-us/product/the-embedded-linux-security-handbook-9781835885659) - Book on hardening and assessing embedded Linux devices.
- [OpenWrt Security Advisories](https://openwrt.org/docs/guide-user/security/advisories) - Official security advisories for OpenWrt packages and core.

## Wireless and Protocol Security

### Radio and SDR Fundamentals

- [Complete Course in Software Defined Radio](https://greatscottgadgets.com/sdr/) - Michael Ossmann's free video course on SDR and GNU Radio.
- [Understanding Radio](https://www.taitradioacademy.com/lessons/introduction-to-radio-communications-principals/) - Tait Radio Academy introduction to radio communications.
- [Introduction to Software Defined Radio](https://www.allaboutcircuits.com/technical-articles/introduction-to-software-defined-radio/) - All About Circuits primer on SDR concepts and hardware.
- [GNU Radio](https://www.gnuradio.org/) - The open-source toolkit for building software radios and signal processing flowgraphs.
- [GNU Radio Companion Guided Tutorial](https://wiki.gnuradio.org/index.php/Guided_Tutorial_GRC) - Official tutorial for building flowgraphs in GNU Radio Companion.
- [Creating a Simple Flow Graph with GNU Radio Companion](https://blog.didierstevens.com/2017/09/19/quickpost-creating-a-simple-flow-graph-with-gnu-radio-companion/) - Quickstart guide to a first GNU Radio flowgraph.
- [Analyzing 433 MHz Transmitters with an RTL-SDR](https://www.rtl-sdr.com/analyzing-433-mhz-transmitters-rtl-sdr/) - Capturing and decoding 433 MHz remote controls.
- [FreqWatch: RTL-SDR Frequency Scanner and Recorder](https://www.rtl-sdr.com/freqwatch-rtl-sdr-frequency-scanner-recorder/) - Tool for finding and recording signals of interest.
- [Replay Attacks with an RTL-SDR, Raspberry Pi and rpitx](https://www.rtl-sdr.com/tutorial-replay-attacks-with-an-rtl-sdr-raspberry-pi-and-rpitx/) - Capturing and replaying RF signals with cheap hardware.
- [Reverse Engineering a Car Key Fob Signal](https://0x44.cc/radio/2024/03/13/reversing-a-car-key-fob-signal.html) - Walkthrough of capturing, demodulating and decoding a key fob.
- [GRCon 2021 - Capture the Signal](https://blog.tclaverie.eu/posts/grcon-2021---capture-the-signal/) - Capture-the-signal challenges for SDR practitioners.
- [Universal Radio Hacker](https://github.com/jopohl/urh) - Powerful tool for investigating wireless protocols and reverse engineering unknown RF signals.
- [inspectrum](https://github.com/miek/inspectrum) - Tool for analysing captured radio signals and modulation schemes.
- [rtl_433](https://github.com/merbanan/rtl_433) - Decodes hundreds of 433 MHz and similar devices' wireless signals.
- [rpitx](https://github.com/F5OEO/rpitx) - Radio transmitter for Raspberry Pi supporting many modulation modes.
- [Gqrx SDR](https://www.gqrx.dk/) - Open-source SDR receiver powered by GNU Radio and Qt.
- [Awesome SDR](https://github.com/MrOplus/Awesome-SDR) - Curated list of SDR tools and libraries.

### IoT Protocols Overview

- [Attacking IoT Devices from a Web Perspective (PDF)](https://lug.uniroma2.it/eventi/linux-day-23/files/Linux%20Day%20-%20Attacking%20IoT%20Devices.pdf) - Web attack surfaces exposed by connected devices.
- [Awesome Industrial Protocols](https://github.com/Orange-Cyberdefense/awesome-industrial-protocols) - Curated list of industrial protocol documentation, tools and research.
- [The Fragility of Industrial IoT's Data Backbone (PDF)](https://documents.trendmicro.com/assets/white_papers/wp-the-fragility-of-industrial-IoTs-data-backbone.pdf) - Trend Micro white paper on MQTT and industrial IoT data infrastructure.

### MQTT

- [MQTT Essentials Part 1: Introducing MQTT](https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt) - HiveMQ's beginner-friendly MQTT series.
- [MQTT Essentials](https://www.hivemq.com/mqtt-essentials/) - Ten-part series explaining MQTT concepts, packets and features.
- [IoXY - An Open-Source MQTT Intercepting Proxy](https://blog.nviso.eu/2020/07/06/introducing-ioxy-an-open-source-mqtt-intercepting-proxy/) - Intercepting and modifying MQTT traffic in motion.
- [MQTT-PWN](https://mqtt-pwn.readthedocs.io/en/latest/) - Pentest tool for MQTT brokers: discovery, brute force, ACL abuse and telemetry collection.
- [Burglars' IoT Paradise: MQTT on IoT Clouds](https://sites.google.com/view/attackdemos/) - Research on MQTT weaknesses in IoT cloud platforms, with demos.
- [Are Smart Homes Vulnerable to Hacking?](https://blog.avast.com/mqtt-vulnerabilities-hacking-smart-homes) - Analysis of MQTT vulnerabilities affecting smart homes.
- [Nmap MQTT Library](https://nmap.org/nsedoc/lib/mqtt.html) - MQTT protocol library for Nmap NSE scripts.
- [Mosquitto](https://mosquitto.org/) - Open-source MQTT broker widely deployed in IoT devices.
- [MQTT Explorer](https://mqtt-explorer.com/) - Visual MQTT client for exploring topics, payloads and retained messages.
- [Seven Best MQTT Client Tools](https://www.hivemq.com/blog/seven-best-mqtt-client-tools) - Comparison of popular MQTT client tools for testing.
- [WailingCrab Malware Uses MQTT for C2](https://thehackernews.com/2023/11/alert-new-wailingcrab-malware-loader.html) - Malware loader abusing MQTT for command and control.

### CoAP

- [RFC 7252: The Constrained Application Protocol](https://datatracker.ietf.org/doc/html/rfc7252) - The CoAP specification itself.
- [RFC 8613: OSCORE](https://datatracker.ietf.org/doc/html/rfc8613) - Object Security for Constrained RESTful Environments.
- [RFC 8323: CoAP over TCP, TLS and WebSockets](https://datatracker.ietf.org/doc/html/rfc8323) - CoAP transport bindings beyond UDP.
- [IETF IoT Security Protocol Comparison](https://datatracker.ietf.org/doc/draft-ietf-iotops-security-protocol-comparison/03/) - Comparison of security properties across IoT protocols.
- [libcoap](https://github.com/obgm/libcoap) - CoAP implementation with command-line tools.
- [Copper4Cr](https://github.com/mkovatsc/Copper4Cr) - CoAP user agent for Chrome and Firefox.
- [Eclipse Californium](https://www.eclipse.org/californium/) - Java CoAP framework for building clients and servers.
- [Nmap CoAP Library](https://nmap.org/nsedoc/lib/coap.html) - CoAP library for Nmap NSE scripts.
- [CoAP Attacks in the Wild](https://www.netscout.com/blog/asert/coap-attacks-wild) - Real-world CoAP amplification and reflection attacks.
- [EMQX: MQTT, CoAP and LwM2M in IoT](https://www.emqx.com/en/blog/iot-protocols-mqtt-coap-lwm2m) - Practical comparison of MQTT, CoAP and LwM2M.

### mTLS and Traffic Interception

- [mitmproxy](https://mitmproxy.org/) - Interactive TLS-capable intercepting proxy with client certificate support.
- [SSLsplit](https://github.com/droe/sslsplit) - Transparent SSL/TLS interception proxy.
- [eCapture](https://ecapture.cc/) - eBPF-based TLS/mTLS capture tool that needs no certificates.
- [mitmrouter](https://github.com/nmatt0/mitmrouter) - Linux-based IoT traffic interception router.
- [apk-mitm](https://github.com/shroudedcode/apk-mitm) - Statically patches Android APKs to disable certificate pinning.
- [frida-android-unpinning](https://github.com/httptoolkit/frida-android-unpinning) - Universal Frida scripts for bypassing Android TLS pinning.
- [Objection](https://github.com/sensepost/objection) - Runtime mobile exploration toolkit with SSL pinning bypass.
- [MagiskTrustUserCerts](https://github.com/NVISOsecurity/MagiskTrustUserCerts) - Moves user certificates to the system store on rooted Android devices.
- [mTLS: When Certificate Authentication is Done Wrong](https://github.blog/security/vulnerability-research/mtls-when-certificate-authentication-is-done-wrong/) - GitHub Security Lab on mTLS implementation mistakes.
- [Hands-on IoT MitM Part 1: AWS IoT MQTT + mTLS Interception](https://samrambles.com/projects/hunter-hacking/hands-on-iot-mitm-part-1/) - Extracting device certificates and intercepting AWS IoT mTLS traffic.
- [IoTLS](https://github.com/NEU-SNS/IoTLS) - Research repository with SSLKEYLOGFILE datasets for decrypting IoT TLS.
- [Wireshark: TLS Decryption](https://wiki.wireshark.org/TLS) - Official Wireshark documentation for decrypting TLS and mTLS sessions.
- [OWASP MASTG: Bypassing Certificate Pinning in Android Apps](https://mas.owasp.org/MASTG/techniques/android/MASTG-TECH-0012/) - OWASP methodology for pinning bypass on Android IoT companion apps.
- [Configuring mTLS on Mosquitto](https://mosquitto.org/man/mosquitto-tls-7.html) - How to set up mutual TLS on an MQTT broker for lab testing.

### Bluetooth and BLE

> For hardware, see [Bluetooth and BLE Hardware](#bluetooth-and-ble-hardware) and, for deep coverage, the [Awesome Bluetooth Security](https://github.com/engn33r/awesome-bluetooth-security) list.

#### Learning and Research

- [Awesome Bluetooth Security](https://github.com/engn33r/awesome-bluetooth-security) - Large curated list of Bluetooth BR/EDR and BLE security resources.
- [Reverse Engineering BLE Devices](https://reverse-engineering-ble-devices.readthedocs.io/en/latest/) - Book-length guide to reverse engineering BLE peripherals.
- [BLE Characteristics: A Beginner's Tutorial](https://devzone.nordicsemi.com/nordic/short-range-guides/b/bluetooth-low-energy/posts/ble-characteristics-a-beginners-tutorial) - Nordic's introduction to BLE characteristics and GATT.
- [Intro to Bluetooth Low Energy (PDF)](https://daskalakispiros.com/files/Ebooks/Intro+to+Bluetooth+Low+Energy+v1.1.pdf) - Free ebook explaining the BLE protocol stack.
- [Bluetooth LE Security Study Guide](https://www.bluetooth.com/bluetooth-resources/le-security-study-guide/) - Official Bluetooth SIG guide to BLE security features.
- [Traffic Engineering in a Bluetooth Piconet](https://www.diva-portal.org/smash/record.jsf?pid=diva2%3A833159) - Academic thesis on analyzing Bluetooth piconet traffic.
- [Examining the August Smart Lock](https://blog.quarkslab.com/examining-the-august-smart-lock.html) - Quarkslab's BLE reverse engineering of a smart lock.
- [Practical Introduction to BLE GATT Reverse Engineering](https://jcjc-dev.com/2023/03/19/reversing-domyos-el500-elliptical/) - Reverse engineering a fitness machine's BLE GATT services.
- [MojoBox - Yet Another Not So Smartlock](https://mandomat.github.io/2023-03-15-testing-mojobox-security/) - Security assessment of a BLE smart lock.
- [I Hacked MiBand 3](https://medium.com/@yogeshojha/i-hacked-xiaomi-miband-3-and-here-is-how-i-did-it-43d68c272391) - Reverse engineering and exploiting a Xiaomi fitness band.
- [How I Reverse Engineered and Exploited a Smart Massager](https://medium.com/@arunmag/how-i-reverse-engineered-and-exploited-a-smart-massager-ee7c9f21bf33) - BLE reverse engineering of a connected massager.
- [Intel Edison as a Bluetooth LE Exploit Box](https://medium.com/@arunmag/intel-edison-as-bluetooth-le-exploit-box-a63e4cad6580) - Building a BLE exploitation box.
- [GATTacking Bluetooth Smart Devices](https://securing.pl/en/gattacking-bluetooth-smart-devices-introducing-a-new-ble-proxy-tool/index.html) - Introduction to the GATTacker BLE proxy.
- [Bluetooth Smartlocks](https://www.getkisi.com/blog/smart-locks-hacked-bluetooth-ble) - Analysis of BLE smart lock weaknesses.
- [How I Hacked Smart Lights: CVE-2022-47758](https://pwning.tech/cve-2022-47758/) - BLE attack against smart lights.
- [Hacking Bluetooth to Brew Coffee from GitHub Actions (Part 1)](https://grack.com/blog/2022/12/01/hacking-bluetooth-to-brew-coffee-on-github-actions-part-1/) - Three-part BLE reversing and protocol abuse series.

#### Vulnerabilities and Research

- [SweynTooth](https://asset-group.github.io/disclosures/sweyntooth/) - Set of BLE vulnerabilities affecting SoCs from many vendors.
- [BrakTooth](https://asset-group.github.io/disclosures/braktooth/) - Classic Bluetooth link manager vulnerabilities and PoCs.
- [BLUFFS: Bluetooth Forward and Future Secrecy Attacks (CVE-2023-24023)](https://github.com/francozappa/bluffs) - Attacks breaking Bluetooth session secrecy.
- [BIAS: Bluetooth Impersonation Attacks](https://francozappa.github.io/about-bias/) - Impersonation attacks against Bluetooth authentication.
- [KNOB Attack: Key Negotiation of Bluetooth](https://knobattack.com/) - Forcing weak encryption keys in Bluetooth BR/EDR.
- [BlueBorne (PDF)](https://info.armis.com/rs/645-PDC-047/images/BlueBorne%20Technical%20White%20Paper_20171130.pdf) - Airborne Bluetooth attack chain.
- [BleedingTooth: Linux Bluetooth Zero-Click RCE](https://google.github.io/security-research/pocs/linux/bleedingtooth/writeup.html) - Google's Linux BlueZ vulnerabilities.
- [BLESA: Spoofing Attacks against BLE Reconnections](https://www.usenix.org/conference/woot20/presentation/wu) - Reconnection spoofing in BLE.
- [Method Confusion Attack on Bluetooth Pairing](https://www.sec.in.tum.de/i20/publications/method-confusion-attack-on-bluetooth-pairing) - Pairing method confusion in Bluetooth.
- [AirDrop Leak (apple_bleee)](https://github.com/hexway/apple_bleee) - Sniffing BLE traffic and status broadcasts from Apple devices.
- [Norec Attack: Stripping BLE Encryption](https://infosecwriteups.com/norec-attack-stripping-ble-encryption-from-nordics-library-cve-2020-15509-9798ab893b95) - BLE encryption bypass in Nordic's library.
- [BlueDucky: HID Injection on Unpatched Android (CVE-2023-45866)](https://github.com/pentestfunctions/BlueDucky) - Exploiting an Android Bluetooth HID flaw.

#### Tools

- [btproxy](https://github.com/conorpp/btproxy) - Man-in-the-middle proxy for Bluetooth LE connections.
- [BlueZ](http://www.bluez.org/) - Official Linux Bluetooth protocol stack with tools such as bluetoothctl and btmon.
- [crackle](https://github.com/mikeryan/crackle) - Cracks BLE legacy pairing encryption.
- [bettercap](https://www.bettercap.org/) - Swiss army knife for Wi-Fi, BLE, HID and network attacks.
- [GATTacker](https://github.com/securing/gattacker) - BLE man-in-the-middle proxy for GATT traffic.
- [BTLEjack](https://github.com/virtualabs/btlejack) - BLE Swiss army knife: sniffing, hijacking and taking over connections.
- [InternalBlue](https://github.com/seemoo-lab/internalblue) - Bluetooth controller firmware experimentation framework.
- [BlueToolkit](https://github.com/sgxgsx/BlueToolkit) - Extensible Bluetooth Classic vulnerability testing framework.
- [bluing](https://github.com/fO-000/bluing) - Bluetooth intelligence gathering and reconnaissance tool.
- [ice9-bluetooth-sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer) - Bluetooth Classic sniffer using a CSR USB dongle.
- [SweynTooth PoCs](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks) - Proof-of-concepts for the SweynTooth BLE vulnerabilities.
- [BrakTooth ESP32 PoC](https://github.com/Matheus-Garbelini/braktooth_esp32_bluetooth_classic_attacks) - BrakTooth proof-of-concepts using ESP32 boards.
- [ESP32 Bluetooth Classic Sniffer](https://github.com/Matheus-Garbelini/esp32_bluetooth_classic_sniffer) - Low-cost Bluetooth Classic sniffer firmware for ESP32.

### Zigbee, Z-Wave, Thread and Matter

#### Learning and Research

- [ZigBee and Z-Wave Security Brief](https://www.riverloopsecurity.com/blog/2018/05/zigbee-zwave-part1/) - River Loop Security overview of Zigbee and Z-Wave security.
- [Hacking ZigBee Networks](https://www.infosecinstitute.com/resources/hacking/hacking-zigbee-networks/) - Introduction to Zigbee attacks.
- [Hacking IoT Devices with the Attify Zigbee Framework](https://blog.attify.com/hack-iot-devices-zigbee-sniffing-exploitation/) - Zigbee sniffing and exploitation walkthrough.
- [Zigator: Analyzing the Security of Zigbee-Enabled Smart Homes (PDF)](https://mews.sv.cmu.edu/papers/wisec-20.pdf) - Wisec 2020 paper on Zigbee security analysis.
- [Security Analysis of Zigbee with Zigator and GNU Radio (Slides)](https://mews.sv.cmu.edu/research/zigator/testbed-grcon2020-slides.pdf) - GRCon 2020 slides on Zigbee testbeds.
- [Low-Cost ZigBee Selective Jamming](https://www.bastibl.net/reactive-zigbee-jamming/) - Selective Zigbee jamming research.
- [IoT Goes Nuclear: Creating a ZigBee Chain Reaction](https://eyalro.net/project/iotworm.html) - The IoT worm that spreads through Zigbee smart lights.
- [ZigBee Exploited: The Good, the Bad and the Ugly (PDF)](https://www.blackhat.com/docs/us-15/materials/us-15-Zillner-ZigBee-Exploited-The-Good-The-Bad-And-The-Ugly-wp.pdf) - Black Hat USA 2015 Zigbee security paper.
- [Z-Shave: Z-Wave S2 Downgrade Attack](https://pentestpartners.com/security-blog/z-shave-exploiting-z-wave-downgrade-attacks) - Downgrade attack against Z-Wave S2.
- [Honey, I'm Home - Hacking Z-Wave Home Automation Systems (PDF)](https://web.archive.org/web/20240912064131/https://sensepost.com/cms/resources/conferences/2013/bh_zwave/Security%20Evaluation%20of%20Z-Wave_WP.pdf) - SensePost's security evaluation of Z-Wave.
- [Trust Matters: Uncovering Vulnerabilities in the Matter Protocol](https://www.nozominetworks.com/blog/trust-matters-uncovering-vulnerabilities-in-the-matter-protocol) - Nozomi Networks research on Matter.
- [Threadbare: Practical Attacks on Thread Networks](https://www.blackhat.com/us-24/briefings/schedule/#threadbare-practical-attacks-on-thread-networks-39616) - Black Hat USA 2024 talk on Thread network attacks.
- [Matter Specification](https://csa-iot.org/developer-resource/specifications-download-request/) - Official Matter specification from the Connectivity Standards Alliance.
- [Thread Group: What is Thread](https://www.threadgroup.org/What-is-Thread/Thread-Benefits) - Overview of Thread, its commissioning model and security features.

#### Tools

- [ZigDiggity](https://github.com/BishopFox/zigdiggity) - Zigbee attack framework focused on smart home devices.
- [Zigator](https://github.com/akestoridis/zigator) - Zigbee security analyzer and attack tool.
- [Z3sec](https://github.com/IoTsec/Z3sec) - Zigbee security testing framework.
- [zigbear](https://github.com/philippnormann/zigbear) - Zigbee packet sniffing and injection with the nRF52840 dongle.
- [KillerBee](https://github.com/riverloopsec/killerbee) - Framework and tools for testing ZigBee and 802.15.4 networks.

### Wi-Fi Security

- [FragAttacks](https://www.fragattacks.com/) - Fragmentation and aggregation attacks against Wi-Fi.
- [Dragonblood: Attacks on WPA3's Dragonfly Handshake](https://wpa3.mathyvanhoef.com/) - WPA3 weaknesses and side-channel attacks.
- [Kr00k](https://www.eset.com/int/kr00k/) - WPA2 key reuse in Broadcom and Cypress Wi-Fi chips.
- [Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues](https://www.usenix.org/conference/usenixsecurity23/presentation/schepers) - USENIX Security 2023 paper on queue manipulation attacks.
- [SSID Confusion Attack](https://www.top10vpn.com/research/wifi-vulnerability-ssid/) - Wi-Fi SSID confusion attacks against VPNs and captive portals.
- [PMKID Attack Against WPA2](https://hashcat.net/forum/thread-7717.html) - Client-less WPA2 PMKID capture technique.
- [Broadpwn: BCM43xx Remote Code Execution](https://blog.exodusintel.com/2017/07/26/broadpwn/) - Wi-Fi chipset RCE on Android and iOS devices.
- [Over the Air: Exploiting Broadcom's Wi-Fi Stack (Part 1)](https://googleprojectzero.blogspot.com/2017/04/over-air-exploiting-broadcoms-wi-fi_4.html) - Project Zero's deep dive into Broadcom Wi-Fi firmware.
- [Over the Air: Exploiting Broadcom's Wi-Fi Stack (Part 2)](https://googleprojectzero.blogspot.com/2017/04/over-air-exploiting-broadcoms-wi-fi_11.html) - Part 2 of the Broadcom Wi-Fi stack analysis.
- [Reverse-Engineering Broadcom Wireless Chipsets](https://blog.quarkslab.com/reverse-engineering-broadcom-wireless-chipsets.html) - Quarkslab's firmware reverse engineering of Broadcom Wi-Fi chips.
- [Breaking 104-bit WEP in Less Than 60 Seconds](https://eprint.iacr.org/2007/120) - The classic WEP statistical attack paper.
- [Brute Forcing Wi-Fi Protected Setup (PDF)](https://sviehb.files.wordpress.com/2011/12/viehboeck_wps.pdf) - WPS PIN brute force attack.
- [aircrack-ng](https://www.aircrack-ng.org/) - Complete Wi-Fi security auditing suite.
- [hcxtools and hcxdumptool](https://github.com/ZerBea/hcxdumptool) - Tools for capturing and converting WPA/WPA2/WPA3 handshakes for cracking.
- [Hashcat](https://hashcat.net/hashcat/) - World's fastest password recovery tool with strong Wi-Fi support.
- [Kismet](https://www.kismetwireless.net/) - Wireless network detector, sniffer and intrusion detection system.
- [Wifiphisher](https://github.com/wifiphisher/wifiphisher) - Rogue access point and evil twin attack framework.
- [EAPHammer](https://github.com/s0lst1c3/eaphammer) - Targeted evil twin attacks against WPA2-Enterprise networks.
- [Pwnagotchi](https://pwnagotchi.ai/) - Autonomous Wi-Fi handshake collector built on a Raspberry Pi.

### LoRa and LoRaWAN

- [LoRaWAN Security Overview](https://tektelic.com/expertise/lorawan-security/) - Tektelic's overview of LoRaWAN security mechanisms.
- [Security Vulnerabilities in LoRaWAN (PDF)](https://www.cyber-threat-intelligence.com/publications/IoTDI2018-LoraWAN.pdf) - Academic analysis of LoRaWAN weaknesses.
- [Low Powered and High Risk: Attacks on LoRaWAN Devices](https://www.trendmicro.com/en_us/research/21/a/Low-Powered-but-High-Risk-Evaluating-Possible-Attacks-on-LoRaWAN-Devices.html) - Trend Micro research on practical LoRaWAN attacks.
- [LoRaWAN Networks Susceptible to Hacking (PDF)](https://ioactive.com/wp-content/uploads/2025/05/LoRaWAN-Networks-Susceptible-to-Hacking-v1.pdf) - IOActive whitepaper on LoRaWAN auditing.
- [Do You Blindly Trust LoRaWAN Networks?](https://www.ioactive.com/do-you-blindly-trust-lorawan-networks-for-iot/) - IOActive blog on trust assumptions in LoRaWAN.
- [LoRaWAN Security Survey](https://www.sciencedirect.com/science/article/abs/pii/S2542660520301359) - Survey of LoRaWAN security research.
- [LAF - LoRaWAN Auditing Framework](https://github.com/IOActive/laf) - LoRaWAN auditing and attack framework.
- [ChirpOTLE](https://github.com/seemoo-lab/chirpotle) - LoRaWAN security framework from SEEMOO.
- [LoRa_Craft](https://github.com/PentHertz/LoRa_Craft) - LoRa packet interception and crafting toolkit.
- [gr-lora](https://github.com/rpp0/gr-lora) - GNU Radio blocks for decoding LoRa.
- [gr-lora_sdr](https://github.com/tapparelj/gr-lora_sdr) - Open-source GNU Radio LoRa transceiver implementation.

### Cellular: GSM, SS7, LTE and 5G

- [Awesome Cellular Hacking](https://github.com/W00t3k/Awesome-Cellular-Hacking/) - Curated list of cellular security research, tools and talks.
- [Breaking LTE on Layer Two](https://alter-attack.net/) - ALTER-ATTACK: LTE layer two attacks and mitigations.
- [5Ghoul: 5G NR Attacks and Fuzzing](https://asset-group.github.io/disclosures/5ghoul/) - 5G NR downgrade and denial-of-service attacks against modems.
- [IMP4GT: Impersonation Attacks in 4G Networks](https://imp4gt-attacks.net/) - IMP4GT attacks on LTE.
- [ReVoLTE: Eavesdropping Encrypted VoLTE Calls](https://revolte-attack.net/) - Base station side-channel attack decrypting VoLTE calls.
- [LTrack: Stealthy Tracking of Mobile Phones in LTE](https://www.usenix.org/conference/usenixsecurity22/presentation/kotuliak) - USENIX Security 2022 paper on LTE tracking.
- [Exploiting CSN.1 Bugs in MediaTek Basebands](https://labs.taszk.io/articles/post/mtk_baseband_csn1_exploitation/) - Baseband exploitation research on MediaTek chips.
- [SIM Hijacking](https://sensepost.com/blog/2022/sim-hijacking/) - SensePost's overview of SIM swap and SIMjacker-style attacks.
- [Wideband GSM Sniffing](https://events.ccc.de/congress/2010/Fahrplan/events/4208.en.html) - 27C3 talk on passive GSM sniffing.
- [Introduction to SS7 Signaling (PDF)](https://www.patton.com/whitepapers/Intro_to_SS7_Tutorial.pdf) - Patton tutorial on SS7 signaling.
- [SS7 Network Architecture](https://youtu.be/pg47dDUL1T0) - Video explanation of SS7 network architecture.
- [Introduction to SIGTRAN](https://www.youtube.com/watch?v=XUY6pyoRKsg) - Video introduction to SIGTRAN transport over IP.
- [Case Study of an SS7/SIGTRAN Assessment (PDF)](https://nullcon.net/website/archives/pdf/goa-2017/case-study-of-SS7-sigtran.pdf) - Nullcon 2017 case study of an SS7 assessment.
- [SS7MAPer](https://n0where.net/ss7-pentesting-toolkit-ss7maper) - SS7 pen-testing toolkit overview.
- [SigPloit](https://github.com/SigPloiter/SigPloit) - Telecom signaling exploitation framework for SS7, GTP, Diameter and SIP.
- [srsRAN](https://github.com/srsran/srsRAN_4G) - Open-source 4G/5G software radio suite.
- [Open5GS](https://github.com/open5gs/open5gs) - Open-source 5G and 4G core network implementation.
- [OsmocomBB](https://osmocom.org/projects/baseband/wiki) - Free software GSM baseband firmware and research tools.
- [LTESniffer](https://github.com/SysSec-KAIST/LTESniffer) - Open-source LTE downlink and uplink sniffer.
- [UERANSIM](https://github.com/aligungr/UERANSIM) - Open-source 5G UE and RAN simulator.
- [SCAT](https://github.com/fgsect/scat) - Signaling Collection and Analysis Tool for cellular networks.

### NFC and RFID

- [Awesome RFID Talks](https://github.com/doegox/awesome-rfid-talks) - Curated list of RFID/NFC conference talks and papers.
- [MIFARE Classic: Static Encrypted Nonce Variant and Hardware Backdoors](https://blog.quarkslab.com/mifare-classic-static-encrypted-nonce-and-backdoors.html) - Quarkslab research on MIFARE Classic variants.
- [Unsaflok: Forging Master Keys for Saflok Hotel Locks](https://www.unsaflok.com/) - Forging keys for millions of hotel RFID locks.
- [Dismantling iClass and iClass Elite (PDF)](https://www.cs.ru.nl/~rverdult/Dismantling_iClass_and_iClass_Elite-ESORICS_2012.pdf) - Reverse engineering HID iClass access cards.
- [Dismantling MIFARE Classic (PDF)](https://sos.cs.ru.nl/applications/rfid/2008-esorics.pdf) - The original MIFARE Classic crypto analysis.
- [SoK: Security of EMV Contactless Payment Systems](https://arxiv.org/pdf/2504.12812) - Systematic review of contactless payment security.
- [NFC Relay Attack on Tesla Model Y (PDF)](https://act-on.ioactive.com/acton/attachment/34793/f-6460b49e-1afe-41c3-8f73-17dc14916847/1/-/-/-/-/NFC-relay-TESlA_JRoriguez.pdf) - IOActive NFC relay attack against a car's phone key.
- [MIFARE Classic Tool](https://github.com/ikarus23/MifareClassicTool) - Android tool for MIFARE Classic tag analysis and cloning.
- [Proxmark3 (Iceman Fork)](https://github.com/RfidResearchGroup/proxmark3) - Community Proxmark3 firmware and client for RFID/NFC research.

### Satellite, GNSS, DECT and TETRA

- [gps-sdr-sim](https://github.com/osqzss/gps-sdr-sim) - Software-defined GPS signal simulator for spoofing research.
- [GNSS-SDR](https://gnss-sdr.org/) - Open-source GNSS software-defined receiver.
- [SatDump](https://github.com/SatDump/SatDump) - Modular satellite signal decoder and processor.
- [All Cops Are Broadcasting: TETRA Under Scrutiny (PDF)](https://uploads-ssl.webflow.com/64a2900ed5e9bb672af9b2ed/64d42fcc2e3fdcf3d323f3d9_All_cops_are_broadcasting_TETRA_under_scrutiny.pdf) - Midnight Blue's analysis of TETRA security.
- [TETRA:BURST](https://tetraburst.com/) - Five vulnerabilities in the TETRA standard.
- [telive](https://github.com/sq5bpf/telive) - Open-source TETRA receiver and decoder.
- [osmo-tetra-sq5bpf](https://github.com/sq5bpf/osmo-tetra-sq5bpf) - Practical TETRA decoding with SDR.
- [Real Time Interception of DECT Cordless Telephones](https://www.youtube.com/watch?v=MDF1eUvOte0) - Video on DECT interception with SDR.
- [Eavesdropping on Unencrypted DECT Voice Traffic](https://www.youtube.com/watch?v=WBvYsXrs3DI) - Practical DECT voice decoding.
- [Decoding DECT Voice Traffic: In-Depth Explanation](https://www.youtube.com/watch?v=oiMkirm_xfY) - Technical deep dive into DECT decoding.

### UPnP, Service Discovery and Embedded Stacks

- [CallStranger: UPnP SUBSCRIBE Abuse (CVE-2020-12695)](https://www.kb.cert.org/vuls/id/339275) - UPnP vulnerability allowing data exfiltration and DDoS.
- [Security Flaws in Universal Plug and Play](https://www.rapid7.com/blog/post/2013/01/29/security-flaws-in-universal-plug-and-play-unplug-dont-play/) - Rapid7's landmark UPnP study.
- [mDNS Responding to Queries from Outside the Local Link](https://kb.cert.org/vuls/id/550620) - mDNS cache poisoning and information leak advisory.
- [Apple Wireless Direct Link Attacks](https://www.usenix.org/conference/usenixsecurity19/presentation/stute) - USENIX Security 2019 analysis of AWDL.
- [URGENT/11: VxWorks TCP/IP Stack Flaws](https://www.windriver.com/security/announcements/tcp-ip-network-stack-ipnet-urgent11) - Wind River advisory for URGENT/11.
- [Ripple20](https://www.kb.cert.org/vuls/id/257161) - Treck TCP/IP stack vulnerabilities affecting millions of IoT devices.
- [AMNESIA:33 (PDF)](https://i.blackhat.com/eu-20/Wednesday/eu-20-dosSantos-How-Embedded-TCPIP-Stacks-Breed-Critical-Vulnerabilities-wp.pdf) - Forescout research on open-source embedded TCP/IP stacks.
- [NAME:WRECK](https://www.forescout.com/research-labs/namewreck/) - DNS flaws in popular embedded TCP/IP stacks.
- [INFRA:HALT (PDF)](https://jfrog.com/wp-content/uploads/2021/08/INFRA-HALT_Nichestack-Report_FINAL.pdf) - NicheStack vulnerabilities in industrial and embedded devices.
- [DNSpooq](https://www.kb.cert.org/vuls/id/434904) - dnsmasq cache poisoning and memory corruption flaws.
- [SAD DNS](https://www.saddns.net/) - Side-channel DNS cache poisoning.
- [House of Keys: Shared Keys in Embedded Firmware](https://sec-consult.com/blog/detail/house-of-keys-industry-wide-https/) - Hard-coded TLS keys shared across many IoT devices.
- [Mining Your Ps and Qs: Weak Keys in Network Devices](https://factorable.net/) - Research on weak RSA and DSA keys in embedded devices.

## IoT Cloud, Mobile and Network Security

### Cloud and Backend Security

- [AWS Penetration Testing Policy](https://aws.amazon.com/security/penetration-testing/) - What AWS allows and requires for penetration testing of IoT and cloud workloads.
- [AWS Pentesting Guide - HackerOne](https://www.hackerone.com/knowledge-center/penetration-testing-aws-practical-guide) - Practical guide to testing AWS environments.
- [AWS Pentest Methodology](https://medium.com/@MorattiSec/my-aws-pentest-methodology-14c333b7fb58) - MorattiSec's AWS testing methodology.
- [AWS IoT X.509 Client Certificates and Fleet Provisioning](https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html) - How AWS IoT authenticates devices, useful when assessing device-cloud trust.
- [Azure IoT Hub X.509 CA Authentication](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-x509ca-concept) - Microsoft's documentation on X.509 and mTLS device authentication.
- [CloudFox](https://github.com/BishopFox/cloudfox) - Tool for finding cloud attack paths, including AWS and Azure.
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - AWS exploitation framework.
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) - Multi-cloud security auditing tool.
- [Prowler](https://github.com/prowler-cloud/prowler) - Open-source cloud security assessment and auditing.
- [S3Scanner](https://github.com/sa7mon/S3Scanner) - Finds open S3 buckets and enumerates their permissions.
- [PayloadsAllTheThings: Cloud - AWS Pentest](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Methodology%20and%20Resources/Cloud%20-%20AWS%20Pentest.md) - Cheatsheet of AWS attack techniques.
- [Firebase Security Rules Unit Testing](https://firebase.google.com/docs/rules/unit-tests) - Official Firebase guide to testing security rules for misconfigurations.
- [Firebase Security Rules](https://firebase.google.com/docs/rules) - Official guide to writing and testing rules that protect Firebase-backed IoT apps.
- [A Few Notes on AWS Nitro Enclaves](https://blog.trailofbits.com/2024/02/16/a-few-notes-on-aws-nitro-enclaves-images-and-attestation/) - Trail of Bits notes on enclave images and attestation.

### Mobile Application Security

- [OWASP Mobile Security Testing Guide](https://owasp.org/www-project-mobile-security-testing-guide/) - Comprehensive mobile app security testing guide.
- [OWASP Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/) - Security requirements for mobile applications.
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - Automated mobile application security testing framework for Android and iOS.
- [Android App Reverse Engineering 101](https://maddiestone.github.io/AndroidAppRE/) - Maddie Stone's guide to reverse engineering Android apps.
- [Learning Pentesting for Android Devices](https://www.packtpub.com/hardware-and-creative/learning-pentesting-android-devices) - Book on Android pentesting fundamentals.
- [Android Tamer](https://github.com/AndroidTamer/Tools_Repository) - List of curated Android security tools.
- [Android Hacker's Handbook](https://www.amazon.in/Android-Hackers-Handbook-MISL-WILEY-Joshua/dp/812654922X) - Reference book on Android internals and exploitation.
- [Android Kernel Exploitation](https://cloudfuzz.github.io/android-kernel-exploitation/) - Free book on Android kernel exploitation.
- [Attacking Android Binder (CVE-2023-20938)](https://androidoffsec.withgoogle.com/posts/attacking-android-binder-analysis-and-exploitation-of-cve-2023-20938/) - Google's analysis and exploitation of a Binder bug.
- [Binder Fuzzing](https://androidoffsec.withgoogle.com/posts/binder-fuzzing/) - Fuzzing Android's Binder IPC.
- [Attacking the Android Kernel Using the Qualcomm TrustZone](https://tamirzb.com/attacking-android-kernel-using-qualcomm-trustzone) - TrustZone-based Android kernel research.
- [Deobfuscating Android ARM64 Strings with Ghidra](https://blog.nviso.be/2024/01/15/deobfuscating-android-arm64-strings-with-ghidra-emulating-patching-and-automating/) - Emulation, patching and automation for Android native code.
- [Introduction to Fuzzing Android Native Components](https://blog.convisoappsec.com/en/introduction-to-fuzzing-android-native-components/) - Conviso's guide to native Android fuzzing.
- [Intercepting HTTPS Communication in Flutter](https://sensepost.com/blog/2025/intercepting-https-communication-in-flutter-going-full-hardcore-mode-with-frida/) - Frida-based interception of Flutter TLS traffic.
- [An iOS Hacker Tries Android](https://googleprojectzero.blogspot.com/2020/12/an-ios-hacker-tries-android.html) - Project Zero's comparative look at Android security.
- [Emulating an iPhone in QEMU](https://eshard.com/posts/emulating-ios-14-with-qemu) - Emulating iOS userland for research.
- [Analyzing iOS Kernel Panic Logs](https://8ksec.io/analyzing-kernel-panic-ios/) - 8ksec tutorial on iOS crash analysis.
- [First Analysis of Apple's USB Restricted Mode Bypass (CVE-2025-24200)](https://blog.quarkslab.com/first-analysis-of-apples-usb-restricted-mode-bypass-cve-2025-24200.html) - Quarkslab analysis of an iOS USB restriction bypass.

### Network Reconnaissance and IoT Search Engines

- [Shodan](https://www.shodan.io/) - Search engine for internet-connected devices and exposed services.
- [Censys](https://search.censys.io/) - Internet-wide scan data and certificate search.
- [ZoomEye](https://www.zoomeye.org/) - Cyberspace search engine for hosts, services and devices.
- [FOFA](https://fofa.info/) - Search engine for internet-facing assets and IoT devices.
- [BinaryEdge](https://www.binaryedge.io/) - Internet scanning and threat intelligence data.
- [ONYPHE](https://www.onyphe.io/) - Cyber defense search engine combining scan and threat data.
- [Thingful](https://www.thingful.net/) - Search engine for public IoT data.
- [Wigle](https://wigle.net/) - Worldwide Wi-Fi network mapping database.
- [FCC ID Database](https://fccid.io/) - Find device internals, photos and manuals from FCC filings.
- [BuiltWith](https://builtwith.com/) - Technology profiling of websites, including connected device web interfaces.
- [PublicWWW](https://publicwww.com/) - Search engine for source code and embedded web interfaces.
- [Recon-ng](https://github.com/lanmaster53/recon-ng) - Open-source reconnaissance framework.
- [Nmap](https://nmap.org/) - The standard network discovery and port scanning tool.
- [Shodan Pentesting Guide](https://web.archive.org/web/2022/https://community.turgensec.com/shodan-pentesting-guide/) - Using Shodan during authorized penetration tests.
- [CVE PoC Search](https://labs.jamessawyer.co.uk/cves/) - Search public GitHub PoC repositories by CVE ID.

## Automotive, Drone and Industrial Security

### Automotive Security: Learning and Talks

- [Awesome Vehicle Security](https://github.com/jaredthecoder/awesome-vehicle-security) - The reference curated list for vehicle security.
- [How to Hack a Car - A Quick Crash Course](https://medium.freecodecamp.org/hacking-cars-a-guide-tutorial-on-how-to-hack-a-car-5eafcfbbb7ec) - Kenny Kuchera's beginner guide to car hacking.
- [Stopping a Jeep Cherokee on the Highway Remotely](https://www.wired.com/2015/07/hackers-remotely-kill-jeep-highway/) - The Jeep hack that brought car security to the mainstream.
- [Anatomy of the RollJam Wireless Car Hack](https://makezine.com/2015/08/11/anatomy-of-the-rolljam-wireless-car-hack/) - How RollJam defeats rolling codes.
- [Car Hacking: The Definitive Source](https://illmatics.com/carhacking.html) - Charlie Miller and Chris Valasek's collected car hacking research.
- [Car Hacking on the Cheap (PDF)](https://www.ioactive.com/pdfs/IOActive_Car_Hacking_Poories.pdf) - Low-budget car hacking techniques.
- [Car Hacking in 30 Minutes or Less](https://brysonpayne.com/2018/10/20/start-car-hacking-in-30-minutes-or-less/) - Getting started with can-utils, ICSim, Wireshark and hardware.
- [Reverse Engineering of the Nitro OBD2](https://blog.quarkslab.com/reverse-engineering-of-the-nitro-obd2.html) - Reversing a cheap OBD2 adapter.
- [Analysis of an Old Subaru Impreza - Subaru Select Monitor v1](https://p1kachu.pluggi.fr/project/automotive/2018/12/28/subaru-ssm1/) - Disabling a speed limiter through an old ECU protocol.
- [Car Hacking 101: Practical Guide to Exploiting CAN Bus with Instrument Cluster Simulator](https://medium.com/@yogeshojha/car-hacking-101-practical-guide-to-exploiting-can-bus-using-instrument-cluster-simulator-part-i-cd88d3eb4a53) - Hands-on CAN bus tutorial with ICSim.
- [CAN Injection: Keyless Car Theft](https://kentindell.github.io/2023/04/03/can-injection/) - CAN injection attacks via headlights and external wiring.
- [How I Hacked My Car Series](https://programmingwithstyle.com/posts/howihackedmycar/) - Multi-part series on hacking a modern car's infotainment and CAN buses.
- [Extracting SecOC Keys from a 2021 Toyota RAV4 Prime](https://icanhack.nl/blog/secoc-key-extraction/) - Extracting Secure Onboard Communication keys.
- [Recovering an ECU Firmware Using Disassembler and Branches](https://blog.quarkslab.com/recovering-an-ecu-firmware-using-disassembler-and-branches.html) - Quarkslab firmware recovery on an ECU.
- [Web Hackers vs. the Auto Industry](https://samcurry.net/web-hackers-vs-the-auto-industry/) - Sam Curry's research on connected-car web vulnerabilities.
- [Hacking Kia: Remotely Controlling Cars with Just a License Plate](https://samcurry.net/hacking-kia) - Sam Curry's Kia remote control research.
- [Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel](https://samcurry.net/hacking-subaru) - Sam Curry's Subaru STARLINK research.
- [Car Hacking Videos](http://tekeye.uk/automotive/cyber-security/car-hacking-videos) - Long list of automotive security talks and videos.
- [Pwn2Own Automotive](https://www.zerodayinitiative.com/blog) - ZDI blog, including Pwn2Own Automotive target analysis and exploit writeups.
- [Synacktiv Publications](https://www.synacktiv.com/publications) - Pwn2Own Automotive writeups and automotive research.

### Automotive Security: Talks and Presentations

- [Drive It Like You Hacked It (DEF CON 23)](https://samy.pl/defcon2015/) - Samy Kamkar on hacking garages, car apps and rolling codes.
- [Remote Exploitation of an Unaltered Passenger Vehicle (DEF CON 23)](https://www.youtube.com/watch?v=OobLb1McxnI) - The famous remote Jeep Cherokee hack talk.
- [Adventures in Automotive Networks and Control Units (DEF CON 21)](https://www.youtube.com/watch?v=n70hIu9lcYo) - Valasek and Miller on automotive networks.
- [How to Hack a Tesla Model S (DEF CON 23)](https://www.youtube.com/watch?v=KX_0c9R4Fng) - Marc Rogers and Kevin Mahaffey's Tesla Model S talk.
- [FREE-FALL: Hacking Tesla from Wireless to CAN Bus (PDF)](https://www.blackhat.com/docs/us-17/thursday/us-17-Nie-Free-Fall-Hacking-Tesla-From-Wireless-To-CAN-Bus-wp.pdf) - Keen Lab's Tesla remote compromise paper.
- [Hopping on the CAN Bus (Black Hat Asia 2015)](https://www.blackhat.com/asia-15/briefings.html#hopping-on-the-can-bus) - Introduction to automotive systems and attack tools.
- [Can You Trust Autonomous Vehicles? (DEF CON 24)](https://www.youtube.com/watch?v=orWqKWvIW_0) - Sensor spoofing and autonomous vehicle security.
- [Car Hacking 101 (Bugcrowd LevelUp 2017)](https://www.youtube.com/watch?v=P-mzo2X47sg) - Alan Mond's introduction to car hacking.
- [Ken Munro and Dave Lodge - Hacking the Mitsubishi Outlander and IoT](https://www.youtube.com/watch?v=YLBQdO6a5IQ) - BSides Manchester 2016 talk on connected car security.
- [Self-Driving and Connected Cars: Fooling Sensors and Tracking Drivers](https://www.youtube.com/watch?v=C29UGFsIWVI) - Jonathan Petit's Black Hat talk.
- [A Survey of Remote Automotive Attack Surfaces](https://www.youtube.com/watch?v=MAGacjNw0Sw) - Miller and Valasek on remote attack surfaces.
- [Pentesting Vehicles with YACHT (PDF)](https://www.blackhat.com/docs/eu-16/materials/eu-16-Sintsov-Pen-Testing-Vehicles-With-Cantoolz.pdf) - Black Hat EU 2016 talk on vehicle pentesting.
- [Car Infotainment Hacking Methodology and Attack Surface Scenario](https://www.youtube.com/watch?v=F0mYkI2FJ_4) - Jay Turla on attacking in-vehicle infotainment.
- [Analysis of an In-vehicular Network: From CAN Bus to Infotainment](https://www.youtube.com/watch?v=4d-uhs2VLCQ) - ROOTCON Car Hacking Village talk.
- [TR22: UDS Fuzzing and the Path to Game Over](https://www.youtube.com/watch?v=c_DqxHmH7kc) - UDS diagnostics fuzzing and exploitation.
- [Back in the Driver's Seat: Recovering Data from Tesla Autopilot Using Voltage Glitching](https://media.ccc.de/v/37c3-12144-back_in_the_driver_s_seat_recovering_critical_data_from_tesla_autopilot_using_voltage_glitching) - 37C3 hardware attack on Tesla Autopilot.

### Automotive Security: Research Papers

- [Experimental Security Analysis of a Modern Automobile (2010)](https://www.autosec.org/pubs/cars-oakland2010.pdf) - Koscher et al., the paper that started modern car security research.
- [Comprehensive Experimental Analyses of Automotive Attack Surfaces (2011)](https://www.autosec.org/pubs/cars-usenixsec2011.pdf) - Checkoway et al. on remote automotive attack surfaces.
- [Adventures in Automotive Networks and Control Units (2013)](https://illmatics.com/car_hacking.pdf) - Miller and Valasek's automotive hacking paper.
- [A Survey of Remote Automotive Attack Surfaces (2014)](https://illmatics.com/remote%20attack%20surfaces.pdf) - Survey of remote attack surfaces.
- [Remote Compromise of an Unaltered Passenger Vehicle (2015)](https://illmatics.com/Remote%20Car%20Hacking.pdf) - The Jeep Cherokee remote compromise paper.
- [Advanced CAN Message Injection (2016)](https://illmatics.com/can%20message%20injection.pdf) - CAN message injection research.
- [CAN Error Handling: Scan-Then-Strike Attack (2021)](https://www.usenix.org/conference/usenixsecurity21/presentation/serag) - USENIX Security paper on CAN error handling attacks.
- [CAN Bus-Off Attack (2016)](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf) - Bus-off attack against CAN.
- [RollBack: Time-Agnostic Replay Attack on RKE Systems (2022)](https://arxiv.org/abs/2210.11923) - Replay attacks on remote keyless entry.
- [Rolling-PWN: Honda Rolling Code Desync Attack](https://rollingpwn.github.io/rolling-pwn/) - Rolling code desynchronization attacks on Honda vehicles.
- [Dismantling Megamos Crypto (2015)](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/verdult) - Breaking the Megamos Crypto transponder.
- [Relay Attacks on Passive Keyless Entry and Start Systems (2011)](https://eprint.iacr.org/2010/332) - Relay attacks against PKES systems.
- [Physical Cryptanalysis of KeeLoq Code Hopping Applications (2008)](https://eprint.iacr.org/2008/058) - Side-channel and cryptanalysis of KeeLoq.
- [MouseJack (2016)](https://www.bastille.net/research/vulnerabilities/mousejack/technical-details) - Keystroke injection through wireless keyboards and dongles.
- [The Connected Car - Ways to Get Unauthorized Access and Potential Implications (2018)](https://www.computest.nl/documents/9/The_Connected_Car._Research_Rapport_Computest_april_2018.pdf) - Computest's connected car assessment.
- [CAN-D: A Modular Four-Step Pipeline for Decoding CAN Data](https://arxiv.org/pdf/2006.05993.pdf) - Automated CAN signal decoding.
- [Time-Based CAN Intrusion Detection Benchmark](https://arxiv.org/pdf/2101.05781.pdf) - Benchmark for CAN intrusion detection.
- [ROAD Dataset: CAN Intrusion Detection Data](https://arxiv.org/pdf/2012.14600.pdf) - Comprehensive guide to CAN IDS datasets and the ROAD dataset.
- [On the Insecurity of Vehicles Against Protocol-Level Bluetooth Threats](https://hexhive.epfl.ch/publications/files/22WOOT.pdf) - Bluetooth protocol threats in vehicles.

### Automotive Security: Hardware

- [CANtact](https://cantact.io/cantact/users-guide.html) - Open-source USB-to-CAN interface for vehicle research.
- [CANBadger](https://gutenshit.github.io/CANBadger/) - Hardware platform for reverse engineering and testing automotive systems.
- [Macchina M2](https://www.macchina.cc/m2-introduction) - Fully open automotive interface for OBD-II, CAN and more.
- [OpenXC](https://github.com/openxc) - Open-source hardware and software for vehicle data access.
- [Carloop](https://www.carloop.io/) - Low-cost OBD-II development kit compatible with SocketCAN.
- [ELM327](https://www.elmelectronics.com/products/ics/obd/) - Cheap OBD-II to serial/USB/Bluetooth chipset found in most adapters.
- [Freematics OBD-II Telematics Kit](https://freematics.com/products/arduino-telematics-kit-3/) - Arduino-based OBD-II telematics kit with GPS and sensors.
- [USB2CAN](https://www.8devices.com/products/usb2can/) - Low-cost USB to CAN adapter supported by SocketCAN.
- [USBtin](https://www.fischl.de/usbtin/) - Simple USB to CAN interface that presents a virtual serial port.
- [GoodThopter12](https://goodfet.sourceforge.net/hardware/goodthopter12/) - General-purpose board for automotive network exploration.
- [PiCCANTE](https://github.com/Alia5/PiCCANTE) - Raspberry Pi Pico-based CAN hacking tool with ELM327 emulation.
- [CAN MITM Bridge](https://www.tindie.com/products/muxsan/can-mitm-bridge-3-port-rev-25/) - Man-in-the-middle tool for CAN bus messages.
- [SparkFun CAN-BUS Shield](https://www.sparkfun.com/products/13262) - CAN bus shield for Arduino.
- [CANdiy-Shield](https://github.com/watterott/CANdiy-Shield) - Open-source Arduino CAN shield.
- [arduino-canbus-monitor](https://github.com/latonita/arduino-canbus-monitor) - Lawicel/SLCAN compatible CAN monitor firmware for Arduino.
- [PandwaRF](https://pandwarf.com/) - Sub-1 GHz RF analysis tool that also covers car key fobs (commercial).
- [Red Pitaya](https://redpitaya.com/) - Reconfigurable instrumentation for signals and automotive measurements (commercial).

### Automotive Security: Software and Libraries

- [Caring Caribou](https://github.com/CaringCaribou/caringcaribou/) - The self-described nmap of vehicle security.
- [CANalyzat0r](https://github.com/schutzwerk/CANalyzat0r) - Security analysis toolkit for proprietary car protocols.
- [CANToolz](https://github.com/eik00d/CANToolz) - Framework for analyzing CAN networks and devices.
- [can-utils](https://github.com/linux-can/can-utils) - Linux userspace utilities for SocketCAN.
- [python-can](https://github.com/hardbyte/python-can) - Python library for CAN bus communication.
- [cantools](https://github.com/eerimoq/cantools) - Python library for decoding and encoding CAN messages with DBC files.
- [python-OBD](https://github.com/brendan-w/python-OBD) - Python library for real-time OBD-II data from ELM327 adapters.
- [Scapy Automotive](https://scapy.readthedocs.io/en/latest/layers/automotive.html) - Scapy's automotive protocol layers including CAN, UDS and more.
- [UDSim](https://github.com/zombieCraig/UDSim/) - GUI tool that learns devices attached to a CAN bus.
- [c0f](https://github.com/zombieCraig/c0f/) - CAN signal fingerprinting tool.
- [CanCat](https://github.com/atlas0fd00m/CanCat) - Swiss-army knife for interacting with live CAN data.
- [Wireshark](https://www.wireshark.org/) - Packet analyzer with CAN and automotive protocol dissectors.
- [SavvyCAN](https://www.savvycan.com/) - Cross-platform CAN bus reverse engineering and analysis tool.
- [ICSim](https://github.com/zombieCraig/ICSim) - Instrument Cluster Simulator for learning CAN bus messaging.
- [openpilot](https://github.com/commaai/openpilot) - Open-source driving agent for a long list of supported cars.
- [OpenXC](https://github.com/openxc/openxc-python) - Python and Android libraries for the OpenXC vehicle platform.
- [Mazda AIO Tweaks](https://mazdatweaks.com/) - Installer for Mazda infotainment system tweaks.
- [mazda_getInfo](https://github.com/shipcod3/mazda_getInfo) - Proof of concept for a Mazda infotainment USB attack surface.
- [CANdevStudio](https://github.com/GENIVI/CANdevStudio) - CAN bus simulation tool for developers.
- [Caring Caribou Next](https://github.com/Cr0wTom/caringcaribounext) - Upgraded fork of Caring Caribou.
- [vircar](https://github.com/dn5/vircar) - Virtual car that sends CAN messages over SocketCAN.
- [dbcc](https://github.com/howerj/dbcc) - Converts DBC files into C code for CAN serialization.
- [CANiBUS](https://github.com/Hive13/CANiBUS/) - Go server for collaborative CAN bus reversing sessions.
- [Node.js SocketCAN](https://github.com/sebi2k1/node-can) - Communicate over CAN using simple JavaScript functions.
- [Uptane](https://uptane.org/) - Secure software update framework for automotive systems.
- [OpenGarages](https://github.com/opengarages) - Public access to tools and documentation for vehicle research.
- [ASRG Knowledge Base](https://asrg.io/) - Automotive Security Research Group, with research and community resources.
- [Car Hacking Village](https://www.carhackingvillage.com/) - Community and DEF CON village focused on vehicle security.
- [I Am The Cavalry](https://iamthecavalry.org/) - Grassroots initiative on cyber safety for cars and medical devices, publishers of the 5-Star Automotive Cyber Safety Framework.

### EV Charging Security

- [Brokenwire: Wireless Disruption of CCS Charging](https://www.brokenwire.fail/) - Disruption of EV charging via radio interference.
- [Losing the Car Keys: PHY-Layer Insecurity in EV Charging](https://www.usenix.org/conference/usenixsecurity19/presentation/baker) - USENIX Security 2019 paper on EV charging physical layer security.
- [Pwn2Own Automotive 2024: Hacking the ChargePoint Home Flex](https://sector7.computest.nl/post/2024-08-pwn2own-automotive-chargepoint-home-flex/) - ChargePoint charger exploit writeup.
- [Pwn2Own Automotive 2024: Autel MaxiCharger Analysis](https://sector7.computest.nl/post/2024-04-pwn2own-automotive-autel-maxicharger/) - Autel EV charger security analysis.
- [Reverse Engineering an EV Charger](https://www.mnemonic.io/no/resources/blog/reverse-engineering-an-ev-charger/) - Mnemonic's EV charger reverse engineering.
- [A Detailed Look at Pwn2Own Automotive EV Charger Hardware](https://www.zerodayinitiative.com/blog/2023/11/28/a-detailed-look-at-pwn2own-automotive-ev-charger-hardware) - ZDI overview of EV charger targets.
- [OCPP/EV Charging Protocol Vulnerabilities](https://www.saiflow.com/blog/) - Research blog on OCPP and EV charging protocol weaknesses.
- [V2G Injector](https://github.com/FlUxIuS/V2GInjector) - Attacking vehicle-to-grid charging over power lines.

### Drone Security

- [Dronesploit](https://github.com/dhondta/dronesploit) - CLI framework for drone pentesting.
- [skyjack](https://github.com/samyk/skyjack) - Samy Kamkar's drone hijacking tool using a Raspberry Pi and SDR.
- [HackDrone](https://github.com/adava/HackDrone) - Toolkit for hacking commercial drones.
- [drone-hacking](https://github.com/markszabo/drone-hacking) - Tools and notes for drone security research.
- [hack-a-drone](https://github.com/Ordina-JTech/hack-a-drone) - Workshop materials for hacking a toy drone.
- [Drone Hacking Tool Analysis: Dronesploit](https://web.archive.org/web/2022/https://dronesec.com/blogs/articles/drone-hacking-tool-analysis-dronesploit) - Archived overview of Dronesploit by DroneSec.

### Industrial Control Systems and OT

- [Awesome Industrial Control System Security](https://github.com/hslatman/awesome-industrial-control-system-security) - Curated ICS security resources.
- [ICS Village](https://www.icsvillage.com/) - Community and village for industrial control system security.
- [Controlthings.io Platform](https://www.controlthings.io/platform) - Platform for OT/IoT security assessment.
- [ISF - Industrial Security Framework](https://github.com/w3h/isf) - Exploitation framework for industrial protocols.
- [Fuzzing ICS Protocols](https://1modm.github.io/Fuzzing_ICS_protocols.html) - Practical guide to fuzzing industrial protocols.
- [Deep Lateral Movement in OT Networks](https://www.forescout.com/resources/l1-lateral-movement-reportg) - Forescout research on lateral movement across OT.
- [Hacking ICS Historians: The Pivot Point from IT to OT](https://claroty.com/team82/research/hacking-ics-historians-the-pivot-point-from-it-to-ot) - Claroty Team82 on historian systems.
- [OPC UA Deep Dive Series](https://claroty.com/team82/research/opc-ua-deep-dive-history-of-the-opc-ua-protocol) - History and security of OPC UA.
- [OPC UA Cryptographic Authentication Bypass](https://www.youtube.com/watch?v=dFYR2oOK8wg) - Talk on bypassing OPC UA authentication.
- [Inside a New OT/IoT Cyberweapon: IOCONTROL](https://claroty.com/team82/research/inside-a-new-ot-iot-cyber-weapon-iocontrol) - Claroty analysis of the IOCONTROL malware.
- [FrostyGoop: Modbus-Based ICS Malware](https://www.dragos.com/blog/protect-against-frostygoop-ics-malware-targeting-operational-technology) - Dragos analysis of FrostyGoop.
- [PIPEDREAM / INCONTROLLER ICS Toolkit](https://www.youtube.com/watch?v=_dz6VNYSSJ0) - Talk on the PIPEDREAM/INCONTROLLER toolkit.
- [Rogue7: Rogue Engineering Station Attacks on S7 (PDF)](https://i.blackhat.com/USA-19/Thursday/us-19-Bitan-Rogue7-Rogue-Engineering-Station-Attacks-On-S7-Simatic-PLCs-wp.pdf) - Black Hat USA 2019 paper on Siemens S7 attacks.
- [Industroyer: Grid Protocol Malware](https://www.welivesecurity.com/2017/06/12/industroyer-biggest-threat-industrial-control-systems-since-stuxnet/) - ESET analysis of Industroyer.
- [TRITON: Safety Instrumented System Attack](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton) - Mandiant analysis of the TRITON attack framework.
- [Project Basecamp: Insecure by Design PLCs](https://github.com/digitalbond/Basecamp) - Collection of PLC research and exploits.
- [Exploiting Siemens Simatic S7 PLCs (PDF)](https://media.blackhat.com/bh-us-11/Beresford/BH_US11_Beresford_S7_PLCs_WP.pdf) - Black Hat USA 2011 paper on S7 exploitation.
- [Applied Cyber Security and the Smart Grid](https://www.amazon.com/Applied-Cyber-Security-Smart-Grid/dp/1597499986/) - Book on securing smart grid and ICS environments.

## Books

### Hardware Hacking and Reverse Engineering

- [The Hardware Hacking Handbook: Breaking Embedded Security with Hardware Attacks](https://nostarch.com/hardwarehacking) - Jasper van Woudenberg and Colin O'Flynn, 2020. The modern reference for embedded hardware attacks.
- [Practical Hardware Pentesting](https://www.packtpub.com/en-us/product/practical-hardware-pentesting-9781789618821) - Jean-Georges Valle, 2021. A practical guide to attacking embedded devices and their interfaces.
- [The Hardware Hacker: Adventures in Making and Breaking Hardware](https://nostarch.com/hardwarehackerpaperback) - Andrew "bunnie" Huang, 2017. Manufacturing, hacking and reverse engineering hardware.
- [Hacking the Xbox: An Introduction to Reverse Engineering](https://nostarch.com/xboxfree) - Andrew "bunnie" Huang, 2003. A classic introduction to hardware reverse engineering.
- [Hardware Hacking: Have Fun While Voiding Your Warranty](https://www.elsevier.com/books/hardware-hacking/grand/978-1-932266-83-2) - Joe Grand et al., 2004. Early, fun projects in hardware hacking.
- [Hardware Security: A Hands-on Learning Approach](https://www.elsevier.com/books/hardware-security/bhunia/978-0-12-812477-2) - Swarup Bhunia and Mark Tehranipoor, 2018. Academic treatment of hardware security.
- [Hardware Security: Design, Threats, and Safeguards](https://www.taylorfrancis.com/books/9780429066900) - Debdeep Mukhopadhyay and Rajat Subhra Chakraborty, 2014. Hardware security design and threats.
- [The Art of PCB Reverse Engineering](https://visio-for-engineers.blogspot.com/p/order.html) - Keng Tiong Ng, 2015. Reconstructing schematics from a physical PCB.
- [Practical Reverse Engineering: x86, x64, ARM, Windows Kernel, Reversing Tools, and Obfuscation](https://www.wiley.com/en-us/Practical+Reverse+Engineering%3A+x86%2C+x64%2C+ARM%2C+Kernel%2C+Reversing+Tools%2C+and+Obfuscation-p-9781118787311) - Bruce Dang, Alexandre Gazet and Elias Bachaalany, 2014.
- [Reversing: Secrets of Reverse Engineering](https://www.wiley.com/en-us/Reversing%3A+Secrets+of+Reverse+Engineering-p-9780764574818) - Eldad Eilam, 2005. A classic on reverse engineering fundamentals.
- [The IDA Pro Book](https://nostarch.com/idapro2.htm) - Chris Eagle, 2nd edition, 2011. Disassembly and reverse engineering with IDA Pro.
- [Practical Binary Analysis](https://nostarch.com/binaryanalysis) - Dennis Andriesse, 2018. Build your own binary analysis tools and techniques.
- [Practical Malware Analysis](https://nostarch.com/malware) - Michael Sikorski and Andrew Honig, 2012. Hands-on malware analysis, useful for firmware and embedded samples.
- [Hacking: The Art of Exploitation](https://nostarch.com/hacking2.htm) - Jon Erickson, 2nd edition, 2008. Exploitation fundamentals from the ground up.
- [The Hacker's Hardware Toolkit](https://github.com/yadox666/The-Hackers-Hardware-Toolkit/blob/master/TheHackersHardwareToolkit.pdf) - Yago Hansen, 2019. Red team hardware gadgets and how to use them.
- [Pentesting Hardware - A Practical Handbook (DRAFT)](https://github.com/unprovable/PentestHardware) - Mark Carney, 2018. Open draft on hardware penetration testing.

### IoT and Embedded Security

- [Practical IoT Hacking: The Definitive Guide to Attacking the Internet of Things](https://nostarch.com/practical-iot-hacking) - Fotios Chantzis, Ioannis Stais, Paulino Calderon, Evangelos Deirmentzoglou and Beau Woods, 2021.
- [The IoT Hacker's Handbook: A Practical Guide to Hacking the Internet of Things](https://www.apress.com/us/book/9781484242995) - Aditya Gupta, 2019.
- [IoT Penetration Testing Cookbook](https://www.packtpub.com/networking-and-servers/iot-penetration-testing-cookbook) - Aaron Guzman and Aditya Gupta, 2017.
- [Abusing the Internet of Things: Blackouts, Freakouts, and Stakeouts](https://shop.oreilly.com/product/0636920033547.do) - Nitesh Dhanjani, 2015. Early real-world IoT attack research.
- [Inside Radio: An Attack and Defense Guide](https://link.springer.com/book/10.1007/978-981-10-8447-8) - Qing Yang and Lin Huang, 2018. Radio security attack and defense.

### Embedded Systems Development

- [Making Embedded Systems](https://www.oreilly.com/library/view/making-embedded-systems/9781449308888/) - Elecia White, 2011. Design patterns and practices for embedded development.
- [The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors](https://shop.elsevier.com/books/the-definitive-guide-to-arm-cortex-m3-and-cortex-m4-processors/yiu/978-0-12-408082-9) - Joseph Yiu, 3rd edition, 2013. Deep dive into Cortex-M architecture.
- [ARM System Developer's Guide: Designing and Optimizing System Software](https://shop.elsevier.com/books/arm-system-developers-guide/sloss/978-1-55860-874-0) - Andrew Sloss, Dominic Symes and Chris Wright, 2004. Classic ARM systems reference.
- [The Firmware Handbook](https://www.elsevier.com/books/the-firmware-handbook/ganssle/978-0-7506-7606-9) - Jack Ganssle, 2004. Practical firmware engineering reference.
- [Embedded Systems: Introduction to ARM Cortex-M Microcontrollers](https://users.ece.utexas.edu/~valvano/Volume1/E-Book/) - Jonathan Valvano. Free textbook on ARM Cortex-M embedded systems.
- [Baking Pi: Operating Systems Development](https://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/os/) - University of Cambridge course on building an OS for the Raspberry Pi.
- [Linux Device Drivers, 3rd Edition](https://lwn.net/Kernel/LDD3/) - Jonathan Corbet, Alessandro Rubini and Greg Kroah-Hartman, 2005. Free online book on Linux device drivers.
- [Mastering Embedded Linux Programming](https://www.packtpub.com/product/mastering-embedded-linux-programming/9781789530384) - Chris Simmonds, 2nd edition, 2017. Building embedded Linux systems.

### Radio and Wireless Security

- [Hacking Exposed Wireless](https://www.mhprofessional.com/9780071827638-usa-hacking-exposed-wireless-third-edition-group) - Joshua Wright and Johnny Cache, 3rd edition, 2015. Wireless attack techniques and tools.
- [Software-Defined Radio for Engineers](https://www.analog.com/media/en/training-seminars/design-handbooks/Software-Defined-Radio-for-Engineers-2018/SDR4Engineers.pdf) - Travis Collins, Robin Getz and Alexander Wyglinski, 2018. Free Analog Devices book on SDR.

### Automotive Security

- [The Car Hacker's Handbook: A Guide for the Penetration Tester](https://nostarch.com/carhacking) - Craig Smith, 2016. The standard introduction to automotive security testing.
- [Hacking Connected Cars: Tactics, Techniques, and Procedures](https://www.wiley.com/en-us/Hacking+Connected+Cars%3A+Tactics%2C+Techniques%2C+and+Procedures-p-9781119491767) - Alissa Knight, 2020. Testing connected vehicle systems and telematics.

### Software Security and Cryptography

- [Security Engineering](https://www.cl.cam.ac.uk/~rja14/book.html) - Ross Anderson, 3rd edition, 2020. Free online book on designing secure systems.
- [Serious Cryptography](https://nostarch.com/seriouscrypto) - Jean-Philippe Aumasson, 2nd edition, 2024. A practical introduction to modern cryptography.
- [Real-World Bug Hunting](https://nostarch.com/bughunting) - Peter Yaworski, 2019. A field guide to web and embedded web bugs.
- [Bug Bounty Bootcamp](https://nostarch.com/bug-bounty-bootcamp) - Vickie Li, 2021. Practical guide to finding and reporting vulnerabilities.
- [The Fuzzing Book](https://www.fuzzingbook.org/) - Andreas Zeller et al. Free, interactive book on software and firmware fuzzing.

## Research Papers

### Surveys and SoK Papers

- [SoK: Security Evaluation of Home-Based IoT Deployments](https://alrawi.github.io/static/papers/alrawi_sok_sp19.pdf) - Alrawi et al., IEEE S&P 2019. Systematic evaluation of home IoT security.
- [Embedded Systems Security: Threats, Vulnerabilities, and Attack Taxonomy](https://www.hit.bme.hu/~buttyan/publications/PappMB15pst.pdf) - Papp, Ma and Buttyan, 2015. Taxonomy of embedded attacks.
- [The Art, Science, and Engineering of Fuzzing: A Survey](https://arxiv.org/abs/1812.00140) - Manes et al., 2019. Comprehensive survey of fuzzing.
- [SoK: (State of) The Art of War: Offensive Techniques in Binary Analysis](https://doi.org/10.1109/SP.2016.17) - Shoshitaishvili et al., IEEE S&P 2016. Survey of offensive binary analysis techniques.

### Embedded and IoT System Security

- [SAFER: Development and Evaluation of an IoT Device Risk Assessment Framework in a Multinational Organization](https://dl.acm.org/doi/abs/10.1145/3414173) - Oser et al., 2020. IoT risk assessment in enterprise environments.
- [Detecting IoT Devices and How They Put Large Heterogeneous Networks at Security Risk](https://www.mdpi.com/1424-8220/19/19/4107) - Agarwal et al., Sensors 2019. Detecting and profiling IoT devices on large networks.
- [BenchIoT: A Security Benchmark for the Internet of Things](https://nebelwelt.net/publications/files/19DSN.pdf) - Almakhdhub et al., DSN 2019. Benchmarking IoT security.
- [Challenges in Designing Exploit Mitigations for Deeply Embedded Systems](https://ieeexplore.ieee.org/abstract/document/8806725) - Abbasi et al., IEEE S&P 2019. Why classic mitigations fail on embedded devices.
- [PeriScope: An Effective Probing and Fuzzing Framework for the Hardware-OS Boundary](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_04A-1_Song_paper.pdf) - Song et al., NDSS 2019. Fuzzing driver/OS boundary code on devices.
- [Embedded Security Testing with Peripheral Device Caching and Runtime Program State Approximation](https://www.thinkmind.org/download.php?articleid=securware_2016_2_10_30082) - Kammerstetter et al., 2016. Firmware testing with peripheral state approximation.
- [Embedded Device Vulnerability Analysis Case Study Using Trommel](https://resources.sei.cmu.edu/library/asset-view.cfm?assetid=509271) - O'Meara et al., 2017. Firmware vulnerability analysis with Trommel.
- [DICE: Automatic Emulation of DMA Input Channels for Dynamic Firmware Analysis](https://arxiv.org/abs/2007.01502) - Mera et al., IEEE S&P 2021. Emulating DMA for firmware analysis.
- [HALucinator: Firmware Re-hosting Through Abstraction Layer Emulation](https://www.usenix.org/conference/usenixsecurity20/presentation/clements) - Clements et al., USENIX Security 2020. Firmware re-hosting via HAL emulation.
- [P2IM: Scalable and Hardware-independent Firmware Testing via Automatic Peripheral Interface Modeling](https://www.usenix.org/conference/usenixsecurity20/presentation/feng) - Feng et al., USENIX Security 2020. Scalable firmware fuzzing on modeled peripherals.
- [Fuzzware: Using Precise MMIO Modeling for Effective Firmware Fuzzing](https://www.usenix.org/conference/usenixsecurity22/presentation/scharnowski) - Scharnowski et al., USENIX Security 2022. Precise MMIO models to find deep firmware bugs.
- [Avatar: A Framework to Support Dynamic Security Analysis of Embedded Systems' Firmwares](http://www.eurecom.fr/en/publication/4158/download/rs-publi-4158.pdf) - Zaddach et al., NDSS 2014. Dynamic analysis by pairing firmware with an emulator and real hardware.
- [Towards Automated Dynamic Analysis for Linux-based Embedded Firmware](https://www.dcddcc.com/docs/2016_paper_firmadyne.pdf) - Chen et al., NDSS 2016. The FIRMADYNE system for emulating Linux firmware.
- [Automated Dynamic Firmware Analysis at Scale: A Case Study on Embedded Web Interfaces](http://s3.eurecom.fr/docs/asiaccs16_costin.pdf) - Costin et al., AsiaCCS 2021. Large-scale dynamic firmware analysis.
- [A Large-Scale Analysis of the Security of Embedded Firmwares](http://www.s3.eurecom.fr/docs/usenixsec14_costin.pdf) - Costin et al., USENIX Security 2014. The first large-scale firmware security study.
- [Towards Automated Classification of Firmware Images and Identification of Embedded Devices](http://s3.eurecom.fr/docs/ifip17_costin.pdf) - Costin et al., IFIP SEC 2017. Fingerprinting firmware and devices.
- [Firmalice - Automatic Detection of Authentication Bypass Vulnerabilities in Binary Firmware](https://www.ndss-symposium.org/wp-content/uploads/2017/09/11_1_2.pdf) - Shoshitaishvili et al., NDSS 2015. Symbolic execution for firmware authentication bypasses.
- [FIE on Firmware: Finding Vulnerabilities in Embedded Systems using Symbolic Execution](https://www.usenix.org/system/files/conference/usenixsecurity13/sec13-paper_davidson.pdf) - Davidson et al., USENIX Security 2013. Symbolic execution for embedded firmware.
- [What You Corrupt Is Not What You Crash: Challenges in Fuzzing Embedded Devices](http://www.eurecom.fr/en/publication/5417/download/sec-publi-5417.pdf) - Muench et al., NDSS 2018. Why embedded fuzzing differs from desktop fuzzing.
- [Analysis of Embedded Applications by Evolutionary Fuzzing](http://ieeexplore.ieee.org/document/6903734/) - Alimi et al., 2014. Evolutionary fuzzing for embedded applications.
- [How to Break Secure Boot on FPGA SoCs through Malicious Hardware](https://eprint.iacr.org/2017/625.pdf) - Jacob et al., CHES 2017. Breaking secure boot on FPGA SoCs with malicious hardware.
- [IoT Goes Nuclear: Creating a ZigBee Chain Reaction](https://arxiv.org/abs/1607.08694) - Ronen et al., 2016. A worm that spreads through Zigbee smart lights.

### Side-Channel, Fault Injection and Hardware Attacks

- [Differential Power Analysis](https://www.paulkocher.com/doc/DifferentialPowerAnalysis.pdf) - Kocher, Jaffe and Jun, CRYPTO 1999. The founding paper on power analysis.
- [The Sorcerer's Apprentice Guide to Fault Attacks](https://eprint.iacr.org/2004/100) - Bar-El et al., 2004. Survey of fault injection attacks.
- [Optical Fault Induction Attacks](https://www.cl.cam.ac.uk/~sps32/ches02-optofault.pdf) - Skorobogatov and Anderson, CHES 2002. Using light to induce faults in chips.
- [Flipping Bits in Memory Without Accessing Them: An Experimental Study of DRAM Disturbance Errors](https://ieeexplore.ieee.org/document/6853210/) - Kim et al., ISCA 2014. The Rowhammer paper.
- [Meltdown](https://meltdownattack.com/) - Lipp et al., 2018. Reading kernel memory from user space through speculative execution.
- [Spectre](https://spectreattack.com/) - Kocher et al., 2018. Speculative execution attacks on modern processors.
- [Plundervolt](https://www.plundervolt.com/) - Murdock et al., 2020. Software-based voltage fault injection inside Intel SGX.
- [RAMBleed](https://rambleed.com/) - Kwong et al., 2019. Reading memory bits with Rowhammer.
- [Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals](https://www.ndss-symposium.org/ndss-paper/thunderclap-exploring-vulnerabilities-in-operating-system-iommu-protection-via-dma-from-untrustworthy-peripherals/) - Markettos et al., NDSS 2019. DMA attacks through Thunderbolt and PCIe despite IOMMUs.

### Wireless, Cellular and Automotive Security Papers

- [BlueBorne](https://www.armis.com/blueborne/) - Armis, 2017. Bluetooth attack surface affecting billions of devices.
- [KNOB: Key Negotiation of Bluetooth Attack](https://knobattack.com/) - Antonioli et al., USENIX Security 2019. Entropy reduction in Bluetooth key negotiation.
- [BIAS: Bluetooth Impersonation AttackS](https://francozappa.github.io/about-bias/) - Antonioli et al., IEEE S&P 2020. Impersonation attacks against Bluetooth Classic.
- [SweynTooth](https://asset-group.github.io/disclosures/sweyntooth/) - IEEE S&P 2020. Bluetooth Low Energy vulnerabilities in SoC SDKs.
- [KRACK: Key Reinstallation Attacks](https://www.krackattacks.com/) - Vanhoef and Piessens, CCS 2017. Breaking WPA2 with key reinstallation.
- [Dragonblood: A Security Analysis of WPA3's SAE Handshake](https://wpa3.mathyvanhoef.com/) - Vanhoef and Ronen, IEEE S&P 2020. WPA3 SAE handshake vulnerabilities.
- [FragAttacks: Fragmentation and Aggregation Attacks in Wi-Fi](https://www.fragattacks.com/) - Vanhoef, IEEE S&P 2021. Wi-Fi frame aggregation and fragmentation flaws.
- [Screaming Channels: When Electromagnetic Side Channels Meet Radio Transceivers](https://eurecom-s3.github.io/screaming_channels/) - Camurati et al., CCS 2018. Radio emissions leaking cryptographic secrets.
- [Experimental Security Analysis of a Modern Automobile](https://www.autosec.org/pubs/cars-oakland2010.pdf) - Koscher et al., IEEE S&P 2010. The foundational automotive security paper.
- [Comprehensive Experimental Analyses of Automotive Attack Surfaces](https://www.autosec.org/pubs/cars-usenixsec2011.pdf) - Checkoway et al., USENIX Security 2011. Remote attack surfaces of modern cars.
- [Remote Compromise of an Unaltered Passenger Vehicle](https://illmatics.com/Remote%20Car%20Hacking.pdf) - Miller and Valasek, 2015. The Jeep Cherokee remote hack paper.
- [A Practical Attack against GPRS/EDGE/UMTS/HSPA Mobile Data Communications](https://media.blackhat.com/bh-dc-11/Perez-Pico/BlackHat_DC_2011_Perez-Pico_Mobile_Attacks-wp.pdf) - Perez and Pico, Black Hat DC 2011. Rogue base stations and interception of 2G/3G mobile data.

## Real-World Hacks and Case Studies

### Ecosystem Studies and Conference Talks

- [Binary Hardening in IoT Products](https://cyber-itl.org/2019/08/26/iot-data-writeup.html) - Analysis of binary hardening across thousands of IoT firmware images.
- [IoT Security@CERN](https://doi.org/10.5281/zenodo.1035034) - Security assessment of connected devices at CERN.
- [Deadly Sins Of Development](https://youtu.be/nXyglaY9N9w) - Conference talk presenting real-world examples of badly implemented IoT security.
- [Reversing Firmware With Radare](https://www.bored-nerds.com/reversing/radare/automotive/2019/07/07/reversing-firmware-with-radare.html) - Practical firmware reversing walkthrough with radare2.
- [Dumping Firmware from a Device's SPI Flash with a Bus Pirate](https://www.iotpentest.com/2019/06/dumping-firmware-from-device-using.html) - Classic SPI flash extraction walkthrough.
- [Pwn2Own Toronto 2023 Series](https://blog.compass-security.com/2024/03/pwn2own-toronto-2023-part-1-how-it-all-started/) - Compass Security's multi-part writeup of SOHO and IoT targets.
- [Your not so "Home Office": SOHO Hacking at Pwn2Own (PDF)](https://conference.hitb.org/files/hitbsecconf2023ams/materials/D1T1%20-%20Your%20Not%20So%20Home%20Office%20-%20Soho%20Hacking%20at%20Pwn2Own%20-%20McCaulay%20Hudson%20&%20Alex%20Plaskett.pdf) - HITB talk on Pwn2Own SOHO router and NAS exploits.
- [Pwn2Own: WAN-to-LAN Exploit Showcase](https://claroty.com/team82/research/pwn2own-wan-to-lan-exploit-showcase) - Claroty Team82 on pivoting from WAN to LAN during Pwn2Own.

### Routers and Edge Devices

- [Cracking Linksys "Encryption"](http://www.devttys0.com/2014/02/cracking-linksys-crypto/) - Reversing obfuscated credentials in Linksys firmware.
- [Reversing the Huawei HG533](http://jcjc-dev.com/2016/04/08/reversing-huawei-router-1-find-uart/) - Finding UART and reversing a Huawei router.
- [Multiple Vulnerabilities Found in the D-Link DWR-932B](https://pierrekim.github.io/blog/2016-09-28-dlink-dwr-932b-lte-routers-vulnerabilities.html) - Full disclosure of backdoors and weak credentials in an LTE router.
- [Pwning the D-Link 850L Routers and Abusing the MyDlink Cloud Protocol](https://pierrekim.github.io/blog/2017-09-08-dlink-850l-mydlink-cloud-0days-vulnerabilities.html) - Router-to-cloud attack chain through the MyDlink protocol.
- [Hunting for Unauthenticated n-days in Asus Routers](https://www.shielder.com/blog/2024/01/hunting-for-~~un~~authenticated-n-days-in-asus-routers/) - Shielder's research on Asus router vulnerabilities.
- [Exploiting MikroTik RouterOS Hardware with CVE-2023-30799](https://vulncheck.com/blog/mikrotik-foisted-revisited) - VulnCheck's writeup on MikroTik RouterOS privilege escalation.
- [Rooting Xiaomi WiFi Routers](https://blog.thalium.re/posts/rooting-xiaomi-wifi-routers/) - Thalium's Xiaomi router exploitation.
- [ROPing Routers from Scratch: Tenda AC8v4](https://0reg.dev/blog/tenda-ac8-rop) - Building a ROP chain for an ARM router from scratch.
- [PwnAgent: A One-Click WAN-side RCE in Netgear RAX Routers](https://mahaloz.re/2023/02/25/pwnagent-netgear.html) - Netgear RAX WAN-side command injection.
- [Reversing, Discovering, and Exploiting a TP-Link Router Vulnerability (CVE-2024-54887)](https://infosecwriteups.com/reversing-discovering-and-exploiting-a-tp-link-router-vulnerability-cve-2024-54887-341552c4b104) - From firmware reversing to exploit for a TP-Link router.
- [Reverse Engineering the TP-Link HS110](https://www.softscheck.com/en/reverse-engineering-tp-link-hs110/) - Reversing the proprietary TP-Link smart plug protocol.

### Printers, Cameras and NAS

- [PWN Xerox Printers (...again) (PDF)](https://www.fkie.fraunhofer.de/content/dam/fkie/de/documents/xerox_phaser_6700_white_paper.pdf) - Fraunhofer FKIE on Xerox printer vulnerabilities.
- [Printing Shellz: Wormable HP Printer RCE](https://blog.f-secure.com/hp-printer-vulnerabilities) - F-Secure's research on wormable HP printer flaws.
- [Pwning a Brother Labelmaker, for Fun and Interop](https://sdomi.pl/weblog/20-pwning-a-labelmaker/) - Reversing and exploiting a Brother label printer.
- [lexmark printer haxx](https://github.com/blasty/lexmark) - Reversing and exploiting Lexmark printer firmware.
- [Pwn2Own Ireland 2024: Canon imageCLASS MF656Cdw](https://neodyme.io/en/blog/pwn2own-2024_canon_rce/) - Neodyme's RCE chain on a Canon printer.
- [TP-Link Tapo C200 Camera Unauthenticated RCE (CVE-2021-4045)](https://www.hacefresko.com/posts/tp-link-tapo-c200-unauthenticated-rce) - Full exploit chain against a popular IP camera.
- [ARLO: I'm Watching You](https://www.synacktiv.com/en/publications/arlo-im-watching-you) - Synacktiv's analysis of Arlo cameras.
- [Hacking a Tapo TC60 Camera](https://medium.com/@two06/hacking-a-tapo-tc60-camera-e6ce7ca6cad1) - Teardown and reverse engineering of a Tapo camera.
- [Rooting a Hive Camera](https://boredpentester.com/rooting-hive-ip-cameras/) - Hive smart home camera root shell.
- [Pwn2Own: Synology BC500 IP Camera](https://claroty.com/team82/research/pivoting-from-wan-to-lan-synology-bc500-ip-camera) - Claroty Team82 on pivoting from WAN to LAN.
- [A Pain in the NAS: Synology DS920+ Edition](https://claroty.com/team82/research/a-pain-in-the-nas-exploiting-cloud-connectivity-to-pwn-your-nas-synology-ds920-edition) - Cloud connectivity as a path into NAS devices.
- [Weekend Destroyer: RCE in Western Digital PR4100 NAS](https://www.flashback.sh/blog/weekend-destroyer-wd-pr4100-rce) - Flashback's NAS exploit research.
- [Dropcam Hacking (PDF)](https://www.defcon.org/images/defcon-22/dc-22-presentations/Moore-Wardle/DEFCON-22-Colby-Moore-Patrick-Wardle-Synack-DropCam-Updated.pdf) - DEF CON 22 talk on hacking Dropcam.

### Smart Home and Consumer Devices

- [Hacking the DSP-W215 Smart Plug](https://www.devttys0.com/2014/04/hacking-the-d-link-dsp-w215-smart-plug/) - D-Link smart plug command injection through firmware analysis.
- [Hacking the DSP-W215, Again](http://www.devttys0.com/2014/05/hacking-the-dspw215-again/) - A second round of D-Link smart plug flaws.
- [Hacking a Smart Home Device](https://jmswrnr.com/blog/hacking-a-smart-home-device) - Picking apart a consumer smart home device.
- [The Silent Spy Among Us: Smart Intercom Attacks](https://claroty.com/team82/research/the-silent-spy-among-us-modern-attacks-against-smart-intercoms) - Claroty Team82 on smart intercom vulnerabilities.
- [Pwnassistant: Home Assistant RCE](https://www.elttam.com/blog/pwnassistant/) - Elttam's Home Assistant exploit.
- [Hacking the Sonoff Smart Home IoT Device](https://jerinsunny.github.io/blogs/iotsecurity/2025/01/03/sonoff-firmware-extraction.html) - Firmware extraction and analysis of a Sonoff device.
- [Turning Google Smart Speakers into Wiretaps for $100k](https://downrightnifty.me/blog/2022/12/26/hacking-google-home.html) - Rooting Google Home to turn it into a bug.
- [Smart Speaker Shenanigans: Making the Sonos One Sing its Secrets (PDF)](https://conference.hitb.org/files/hitbsecconf2023ams/materials/D2T1%20-%20Smart%20Speaker%20Shenanigans%20-%20Making%20the%20SONOS%20One%20Sing%20Its%20Secrets%20-%20Peter%20Geissler.pdf) - HITB talk attacking Sonos speakers.
- [Listen Up: Sonos Over-The-Air Remote Kernel Exploitation and Covert Wiretap (PDF)](https://www.nccgroup.com/media/uzbp3ttw/bhus24_sonos_whitepaper.pdf) - Black Hat USA 2024 Sonos exploit whitepaper.
- [Streaming Zero-Fi Shells to Your Smart Speaker](https://blog.ret2.io/2025/06/11/pwn2own-soho-2024-sonos-exploit/) - ret2 Systems on Pwn2Own Sonos exploitation.
- [Let Me Cook You a Vulnerability: Exploiting the Thermomix TM5](https://www.synacktiv.com/en/publications/let-me-cook-you-a-vulnerability-exploiting-the-thermomix-tm5) - Reverse engineering a connected kitchen appliance.
- [Hacking Bluetooth to Brew Coffee from GitHub Actions](https://grack.com/blog/2022/12/01/hacking-bluetooth-to-brew-coffee-on-github-actions-part-1/) - Reversing a Bluetooth coffee machine protocol.
- [How I Hacked MiBand 3](https://medium.com/@yogeshojha/i-hacked-xiaomi-miband-3-and-here-is-how-i-did-it-43d68c272391) - Wearable security research on the Xiaomi Mi Band 3.
- [How I Hacked Smart Lights: CVE-2022-47758](https://pwning.tech/cve-2022-47758/) - Exploiting a smart light vulnerability.
- [Smart Nest Thermostat, A Smart Spy in Your Home (PDF)](https://www.blackhat.com/docs/us-14/materials/us-14-Jin-Smart-Nest-Thermostat-A-Smart-Spy-In-Your-Home-WP.pdf) - Black Hat USA 2014 research on Nest thermostat privacy and security.

### Game Consoles and Media Devices

- [Hacking the PS4](https://cturt.github.io/ps4.html) - Introduction to PS4 security architecture and attack surface.
- [mast1c0re: Exploiting the PS4 and PS5 Through a Game Save](https://mccaulay.co.uk/mast1c0re-introduction-exploiting-the-ps4-and-ps5-through-a-gamesave/) - Save-file based exploit chain on PS4 and PS5.
- [Hacking the Nintendo DSi Browser](https://farlow.dev/2023/03/02/hacking-the-nintendo-dsi-browser) - Exploiting the DSi web browser.
- [Being Overlord on the Steam Deck with 1 Byte](https://blog.quarkslab.com/being-overlord-on-the-steam-deck-with-1-byte.html) - Quarkslab's single-byte Steam Deck exploit.
- [Hacking the Xbox 360 Hypervisor](https://icode4.coffee/?p=1047) - Hypervisor exploitation on the Xbox 360.

### Mobile Devices and Baseband

- [AirBorne: AirPlay and CarPlay Zero-Click RCE](https://www.oligo.security/blog/airborne) - Oligo Security's zero-click attacks over AirPlay and CarPlay.
- [BlueFrag: Android Bluetooth Zero-Click RCE (CVE-2020-0022)](https://insinuator.net/2020/04/cve-2020-0022-an-android-8-0-9-0-bluetooth-zero-click-rce-bluefrag/) - Bluetooth zero-click RCE in Android.
- [Internet-to-Baseband RCE in Exynos Modems](https://projectzero.google/2023/03/multiple-internet-to-baseband-remote-rce.html) - Project Zero's remote baseband flaws.
- [FORCEDENTRY: NSO iMessage Zero-Click](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html) - Deep dive into a zero-click iMessage exploit.
- [BLASTPASS: PassKit Image Zero-Click](https://citizenlab.ca/2023/09/blastpass-nso-group-iphone-zero-click-zero-day-exploit-captured-in-the-wild/) - Citizen Lab on a zero-click iPhone exploit chain.
- [Stagefright: Android Media Framework RCE via MMS (PDF)](https://blackhat.com/docs/us-15/materials/us-15-Drake-Stagefright-Scary-Code-In-The-Heart-Of-Android.pdf) - The Stagefright Android media exploit.
- [Pixel 6 Bootloader Series](https://eshard.com/posts/pixel6_bootloader) - eShard's exploration of the Pixel 6 bootloader.
- [Solo: A Pixel 6 Pro Story](https://starlabs.sg/blog/2025/06-solo-a-pixel-6-pro-story-when-one-bug-is-all-you-need/) - StarLabs on exploiting a Pixel 6 Pro bug.
- [Gaining Kernel Code Execution on an MTE-Enabled Pixel 8](https://github.blog/2024-03-18-gaining-kernel-code-execution-on-an-mte-enabled-pixel-8/) - GitHub Security Lab on bypassing MTE.
- [Bypassing MTE with CVE-2025-0072](https://github.blog/security/vulnerability-research/bypassing-mte-with-cve-2025-0072/) - GitHub Security Lab on MTE bypass techniques.
- [A First Glimpse of the Starlink User Terminal](https://www.darknavy.org/blog/a_first_glimpse_of_the_starlink_user_ternimal/) - Hardware and software teardown of a Starlink dish.
- [Diving into Starlink's User Terminal Firmware](https://blog.quarkslab.com//starlink.html) - Quarkslab's Starlink firmware analysis.

### Trusted Execution Environments

- [ARM TrustZone: Pivoting to the Secure World](https://blog.thalium.re/posts/pivoting_to_the_secure_world/) - Thalium on TrustZone attack techniques.
- [TEE Reversing](https://github.com/enovella/TEE-reversing) - Tools and notes for reversing Trusted Execution Environments.
- [A Deep Dive into Samsung's TrustZone](https://blog.quarkslab.com/a-deep-dive-into-samsungs-trustzone-part-1.html) - Quarkslab's multi-part Samsung TEE analysis.
- [Researching Xiaomi's TEE](https://research.checkpoint.com/2022/researching-xiaomis-tee/) - Check Point's research into Xiaomi's Trusted Execution Environment.
- [Kinibi TEE: Trusted Application Exploitation](https://www.synacktiv.com/en/publications/kinibi-tee-trusted-application-exploitation.html) - Synacktiv on exploiting Trusted Applications in Kinibi.
- [Reversing Samsung's H-Arx Hypervisor Framework](https://dayzerosec.com/blog/2025/03/08/reversing-samsungs-h-arx-hypervisor-part-1.html) - Reversing Samsung's H-Arx hypervisor.
- [EL3vated Privileges: Glitching Google WiFi Pro from Root to EL3 (PDF)](https://raelize.com/upload/research/2025/Hw_io-USA-2025_EL3vated-Privileges-Glitching-Google-Wifi-Pro-from-Root-to-EL3_v1.0.pdf) - Raelize on glitching a router to EL3.

### Medical Devices

- [Illumina Universal Copy Service: DNA Sequencer RCE](https://cisa.gov/news-events/ics-medical-advisories/icsma-23-117-01) - CISA advisory on a remotely exploitable DNA sequencer service.
- [Baxter Life2000 Ventilator Flaws](https://cisa.gov/news-events/ics-medical-advisories/icsma-24-319-01) - CISA advisory on ventilator vulnerabilities.
- [Contec CMS8000 Patient Monitor Backdoor and RCE](https://cisa.gov/news-events/ics-medical-advisories/icsma-25-030-01) - CISA advisory on patient monitor backdoors.
- [B. Braun Infusomat Infusion Pump Dose Tampering](https://us-cert.cisa.gov/ics/advisories/icsma-21-294-01) - ICSMA advisory on infusion pump drug library tampering.
- [Medtronic Conexus Cardiac Implant Telemetry Flaw](https://cisa.gov/ics/advisories/ICSMA-19-080-01) - CISA advisory on cardiac implant telemetry.
- [MDhex: GE CARESCAPE Patient Monitoring Flaws](https://us-cert.cisa.gov/ics/advisories/icsma-20-023-01) - Advisory on GE patient monitoring vulnerabilities.
- [PwnedPiper: Swisslog Translogic Pneumatic Tube Systems](https://www.armis.com/PwnedPiper) - Armis research on hospital pneumatic tube systems.
- [JekyllBot:5: Aethon TUG Hospital Robot Takeover](https://us-cert.cisa.gov/ics/advisories/icsa-22-102-05) - CISA advisory on hospital robot vulnerabilities.
- [Access:7: PTC Axeda Remote Agent Flaws](https://www.forescout.com/blog/access-7-vulnerabilities-impact-supply-chain-component-in-medical-and-iot-device-models) - Forescout on supply-chain agent vulnerabilities in medical and IoT devices.
- [NUCLEUS:13: Nucleus TCP/IP Stack Flaws](https://www.forescout.com/research-labs/nucleus-13/) - Forescout on TCP/IP stack vulnerabilities in medical and industrial devices.
- [Natus NeuroWorks EEG Software RCE](https://blog.talosintelligence.com/vulnerability-spotlight-natus/) - Cisco Talos on EEG software vulnerabilities.

### Energy, Industrial and Critical Infrastructure

- [TLStorm: APC Smart-UPS Zero-Click RCE](https://www.armis.com/research/tlstorm/) - Armis on zero-click UPS vulnerabilities.
- [SUN:DOWN: Sungrow, Growatt and SMA Solar Flaws](https://www.forescout.com/research-labs/sun-down-a-dark-side-to-solar-energy-grids/) - Forescout on solar inverter vulnerabilities.
- [Attacking UPS Network Cards to Take Down Data Centers](https://blog.claroty.com/team82/research/attacking-ups-network-cards-to-take-down-data-centers) - Claroty Team82 on UPS network card flaws.
- [SolarView Compact Exploited Command Injection](https://www.vulncheck.com/blog/solarview-exploitation) - In-the-wild exploitation of solar monitoring devices.
- [Universal Robots PolyScope Dashboard Server RCE](https://www.universal-robots.com/articles/ur/cybersecurity/cve-2026-8153-command-injection-in-the-polyscope-5-dashboard-server/) - Command injection in collaborative robot controllers.
- [Voltronic ViewPower UPS Software Unauthenticated RCE](https://www.cisa.gov/news-events/ics-advisories/icsa-25-182-05) - CISA advisory on UPS management software.
- [CyberPower PowerPanel Hardcoded Credentials](https://cisa.gov/news-events/ics-advisories/icsa-24-123-01) - CISA advisory on hardcoded credentials in power management software.
- [Tigo Cloud Connect Advanced Hardcoded Admin Access](https://www.cisa.gov/news-events/ics-advisories/icsa-25-217-02) - CISA advisory on solar monitoring gateways.

### Automotive Incidents and Research

- [BLE Theft Auto: KARR Aftermarket Car Security Systems](https://bleauto.sysnet.ucsd.edu/) - Bluetooth-based theft attacks on aftermarket car alarms.
- [Nissan Leaf Remote Compromise to Steering Control](https://www.securityweek.com/nissan-leaf-hacked-for-remote-spying-physical-takeover/) - Remote and physical takeover of a connected Nissan Leaf.
- [Tesla Model 3 Zero-Click RCE via TPMS](https://www.zerodayinitiative.com/advisories/ZDI-25-265) - ZDI advisory on a TPMS-based Tesla exploit.
- [Truck-to-Truck Worm via Commercial ELDs (PDF)](https://www.ndss-symposium.org/wp-content/uploads/vehiclesec2024-47-paper.pdf) - NDSS VehicleSec paper on wormable fleet devices.
- [MiCODUS MV720 GPS Tracker Flaws](https://www.cisa.gov/ics/advisories/icsa-22-200-01) - CISA advisory on widely deployed GPS trackers.
- [TBONE: Zero-Click Tesla Infotainment Exploit via Drone](https://securityweek.com/tesla-car-hacked-remotely-drone-zero-click-exploit) - Drone-delivered Wi-Fi exploit against Tesla infotainment.
- [Tesla Autopilot Remote Root and Steering Control](https://keenlab.tencent.com/en/2019/03/29/Tencent-Keen-Security-Lab-Experimental-Security-Research-of-Tesla-Autopilot/) - Tencent Keen Lab's Tesla Autopilot research.
- [BMW Connected Car Remote Exploitation](https://keenlab.tencent.com/en/2018/05/22/New-CarHacking-Research-by-KeenLab-Experimental-Security-Assessment-of-BMW-Cars/) - Keen Lab's security assessment of BMW connected cars.
- [Gone in Six Seconds: Exploiting Car Alarms](https://www.pentestpartners.com/security-blog/gone-in-six-seconds-exploiting-car-alarms/) - Pen Test Partners on Viper and Pandora smart car alarm API flaws.

### Drones and Robotics

- [DJI Mavic 3 Drone Research: Firmware Analysis](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-1-firmware-analysis) - Nozomi Networks on DJI Mavic 3 firmware.
- [DJI Mavic 3 Drone Research: Vulnerability Analysis](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-2-vulnerability-analysis) - Nozomi Networks on DJI Mavic 3 vulnerabilities.
- [DJI: The ART of Obfuscation](https://blog.quarkslab.com/dji-the-art-of-obfuscation.html) - Quarkslab on obfuscation in DJI drone firmware.
- [Local Privilege Escalation on the DJI RM500 Smart Controller](https://icanhack.nl/blog/dji-rm500-privilege-escalation/) - Privilege escalation on a DJI drone controller.

### Payment Systems and ATMs

- [Introduction to ATM Penetration Testing](https://www.youtube.com/watch?v=Ff-0zXTYhuA) - Getting started with ATM security testing.
- [Pwning ATMs for Fun and Profit](https://www.youtube.com/watch?v=9cG-JL0LHYw) - Practical ATM attack techniques.
- [Jackpotting ATMs Redux - Barnaby Jack](https://www.youtube.com/watch?v=4StcW9OPpPc) - Barnaby Jack's classic ATM jackpotting talk.
- [Root Shell on Credit Card Terminal](https://stefan-gloor.ch/yomani-hack) - Stefan Gloor's research on a Yomani payment terminal.
- [Payment Village](https://paymentvillage.org/) - Community focused on payment and ATM security research.

## Training and Courses

### Courses and Workshops

- [OpenSecurityTraining2](https://p.ost2.fyi/courses) - Free, deep courses on reverse engineering, exploitation and firmware analysis.
- [Hardware Hacking 101](https://github.com/rdomanski/hardware_hacking) - Workshop from BSides Munich 2019 covering hardware hacking basics.
- [Grand Idea Studio Hardware Hacking Training](http://www.grandideastudio.com/hardware-hacking-training/) - Joe Grand's hardware hacking training.
- [Live Hardware Intro](https://advancedsecurity.training/training/live-hardware-intro/) - Introductory live hardware hacking training.
- [Introduction to Embedded Systems Software and Development Environments](https://www.coursera.org/learn/introduction-embedded-systems) - University of Colorado Boulder course on embedded systems.
- [Azeria Labs ARM Tutorials](https://azeria-labs.com/writing-arm-assembly-part-1/) - ARM assembly and exploitation tutorials.
- [Cryptopals](https://cryptopals.com) - Hands-on cryptography challenges.
- [Modern Vulnerability Research on Embedded Systems](https://breaking-bits.gitbook.io/breaking-bits/vulnerability-discovery/reverse-engineering/modern-approaches-toward-embedded-research) - Guide to modern embedded vulnerability research.

### Tutorial Series and Technical Background

- [Intro to Embedded RE Series](https://voidstarsec.com/blog/intro-to-embedded-part-1) - Voidstar Security's series on getting started with embedded reverse engineering.
- [Reverse Engineering Serial Ports](http://www.devttys0.com/2012/11/reverse-engineering-serial-ports/) - How to spot debug pads on a PCB and find UART.
- [UART Explained](https://www.mikroe.com/blog/uart-serial-communication) - In-depth explanation of the UART protocol.
- [IoT Series I-IV](https://www.artresilia.com/iot-series-i-are-people-ready-to-go/) - A four-part series on IoT security testing.
- [Hardware Hacking Cheatsheet](https://github.com/arunmagesh/hw_hacking_cheatsheet) - Cheat sheet of hardware hacking tools, interfaces and techniques.
- [THC's Favourite Tips, Tricks and Hacks](https://github.com/hackerschoice/thc-tips-tricks-hacks-cheat-sheet) - Red team and Linux tips from THC.
- [Nmap Tutorial](https://github.com/gnebbia/nmap_tutorial) - Practical Nmap usage guide.
- [Cross Cache Attack CheatSheet](https://u1f383.github.io/linux/2025/01/03/cross-cache-attack-cheatsheet.html) - Notes on cross-cache attacks.
- [OWASP IoT Top 10 Mapping Project](https://scriptingxss.gitbook.io/owasp-iot-top-10-mapping-project/) - Mapping of IoT vulnerabilities to OWASP IoT Top 10.
- [Reflecting on the OWASP IoT Top 10](https://web.archive.org/web/2020/https://embedi.org/blog/reflecting-upon-owasp-top-10-iot-vulnerabilities/) - Critical review of the OWASP IoT Top 10.
- [OWASP Firmware Security Testing Methodology](https://scriptingxss.gitbook.io/firmware-security-testing-methodology/) - Step-by-step firmware testing methodology.
- [CVE North Stars](https://cve-north-stars.github.io) - Guidance on selection and prioritization of CVEs.
- [IoT Vulnerabilities with CVE and PoC](https://github.com/z1r00/IOT_Vul) - Collection of IoT vulnerabilities with public proofs of concept.
- [Linux Privilege Escalation](https://tbhaxor.com/linux-privilege-escalation/) - Linux privilege escalation guide.

## CTFs and Labs

### Vulnerable Firmware and Devices

- [IoTGoat](https://github.com/scriptingxss/IoTGoat) - Deliberately insecure firmware based on OpenWrt.
- [DVID: Damn Vulnerable IoT Device](https://github.com/Vulcainreo/DVID) - Vulnerable IoT firmware for practice.
- [BLE CTF](https://github.com/hackgnar/ble_ctf) - Bluetooth Low Energy capture-the-flag challenges.
- [Microcorruption](https://microcorruption.com) - Embedded security CTF about a fictional lock.
- [ARM-X CTF](https://github.com/therealsaumil/armx) - ARM firmware emulation CTF framework.
- [Damn Vulnerable ARM Router (DVAR)](https://blog.exploitlab.net/2018/01/dvar-damn-vulnerable-arm-router.html) - Vulnerable ARM router firmware image.
- [Damn Vulnerable Safe](https://insinuator.net/2016/01/damn-vulnerable-safe/) - Hardware-based safe cracking challenge.
- [Sticky Fingers DV-Pi](https://web.archive.org/web/2022/https://whitedome.com.au/re4son/sticky-fingers-dv-pi/) - Vulnerable Raspberry Pi image for hardware practice.
- [Damn Vulnerable Chemical Process](https://github.com/satejnik/DVCP-TE) - ICS security training environment.
- [Damn Vulnerable SS7 Network](https://www.blackhat.com/asia-17/arsenal.html#damn-vulnerable-ss7-network) - Vulnerable SS7 network lab.
- [Hacklab VulnVoIP](https://www.vulnhub.com/entry/hacklab-vulnvoip,40/) - VoIP vulnerability lab.
- [RHme-2015](https://github.com/Riscure/RHme-2015) - First Riscure hardware CTF.
- [RHme-2016](https://github.com/Riscure/Rhme-2016) - Riscure Hack Me 2 low-level hardware CTF.
- [RHme-2017](https://github.com/Riscure/RHme-2017) - Riscure Hack Me 3 embedded hardware CTF.
- [CSAW Embedded Security Challenge 2019](https://github.com/TrustworthyComputing/csaw_esc_2019) - CSAW embedded security challenge material.
- [IoT Village CTF](https://www.iotvillage.org/) - IoT-focused CTF and village.
- [Emulate to Exploitate](https://exploitthis.ctfd.io) - Firmware emulation and exploitation challenges.
- [Wokwi](https://wokwi.com/) - Online simulator for Arduino, ESP32 and other embedded platforms.

### Continuous Learning Platforms

- [Hack The Box](https://www.hackthebox.eu/) - Online cybersecurity labs and challenges.
- [Root Me](https://www.root-me.org/) - Hacking challenges and virtual environments.
- [pwnable.kr](https://pwnable.kr/) - Binary exploitation challenges.
- [CTFtime](https://ctftime.org/) - CTF calendar and archive.
- [Webthings Gateway on Raspberry Pi](https://webthings.io/) - Lab setup for experimenting with an open IoT gateway.

## Conferences and Communities

### Conferences and Villages

- [hardwear.io](https://hardwear.io/) - Conference dedicated to hardware security, held in the Netherlands and USA.
- [IoT Village](https://www.iotvillage.org/) - DEF CON village for IoT security research and CTFs.
- [RF Hackers](https://rfhackers.com/) - RF security community and village.

### Online Communities

- [IoTSecurity101 Telegram](https://t.me/iotsecurity1011) - Telegram group for IoT security discussions.
- [IoTSecurity101 Reddit](https://www.reddit.com/r/IoTSecurity101/) - Reddit community for IoT security.
- [IoTSecurity101 Discord](https://discord.gg/EH9dxT9) - Discord server for IoT security discussion.
- [Hardware Hacking Brasil Telegram](https://t.me/hardwareHackingBrasil) - Brazilian hardware hacking Telegram group.
- [Hardware Hacking Spain Telegram](https://t.me/hardwarehackingspain) - Spanish hardware hacking Telegram group.
- [Hardware Hacking ES Discord](https://discord.gg/wkWr6Dj46D) - Spanish hardware hacking Discord server.
- [RFID Discord](https://discord.gg/Z43TrcVyPr) - RFID and NFC security Discord server.
- [ICS Discord](https://discord.com/invite/CmDDsFK) - Industrial control systems security Discord server.

## YouTube Channels, Blogs and Podcasts

### YouTube Channels

- [Flashback Team](https://www.youtube.com/c/FlashbackTeam) - Step-by-step exploitation of embedded devices.
- [StackSmashing](https://www.youtube.com/c/stacksmashing) - Reverse engineering and hardware hacking of embedded devices.
- [Joe Grand](https://www.youtube.com/@JoeGrand) - Hardware hacking adventures and teardowns.
- [LiveOverflow](https://www.youtube.com/channel/UClcE-kVhqyiHCcjYwcpfj9w) - Binary exploitation and reverse engineering videos.
- [Binary Adventure](https://www.youtube.com/channel/UCSLlgiYtOXZnYPba_W4bHqQ) - Embedded and firmware hacking videos.
- [EEVblog](https://www.youtube.com/user/EEVblog) - Electronics engineering and test equipment reviews.
- [Craig Smith](https://www.youtube.com/channel/UCxC8G4Oeed4N0-GVeDdFoSA) - Automotive security and car hacking videos.
- [IoTSecurity101](https://www.youtube.com/channel/UCe2mJv2FPRFhYJ7dvNdYR4Q) - IoT security videos and research talks.
- [Besim ALTINOK](https://www.youtube.com/channel/UCnIV7A3kDL4JXJEljpW6TRQ/playlists) - IoT pentesting playlists.
- [Ghidra Ninja](https://www.youtube.com/channel/UC3S8vxwRfqLBdIhgRlDRVzw) - Ghidra reverse engineering tutorials.
- [Cyber Gibbons](https://www.youtube.com/channel/UC_IYERSoSwdR7AA5P41mYTA) - Embedded and IoT security videos.
- [Scanline](https://www.youtube.com/channel/UCaEgw3321ct_PE4PJvdhXEQ) - Hardware security talks and demos.
- [Aaron Christophel](https://www.youtube.com/c/12002230/videos) - Firmware, flashing and smart device hacking.
- [Valerio Di Giampietro](https://www.youtube.com/c/MakeMeHack) - Hardware hacking and reverse engineering videos.
- [Gamozo Labs: Printer Hacking](https://www.youtube.com/watch?v=2LVtEoQA8Qo) - Live printer firmware hacking session.

### Blogs

- [RTL-SDR Blog](https://www.rtl-sdr.com/) - Software-defined radio news, tutorials and hardware reviews.
- [/dev/ttyS0](http://www.devttys0.com/) - Embedded device hacking and firmware reversing.
- [Exploitee.rs](https://www.exploitee.rs/) - Exploits and teardowns of consumer devices.
- [Hackaday](https://hackaday.com/) - Daily hardware hacking projects and writeups.
- [jcjc's Hack The World](https://jcjc-dev.com/) - Router and device firmware reversing.
- [Quarkslab Blog](https://blog.quarkslab.com/) - Advanced reverse engineering and security research.
- [wrong baud](https://wrongbaud.github.io/) - Firmware analysis and hardware hacking tutorials.
- [Firmware Security](https://firmwaresecurity.com/) - Firmware security news and research.
- [Pen Test Partners Security Blog](https://www.pentestpartners.com/security-blog/) - IoT and connected device security research.
- [Attify Blog](https://blog.attify.com/) - IoT security testing articles and tutorials.
- [Payatu Blog](https://payatu.com/blog) - IoT and hardware security research.
- [Black Hills InfoSec Blog](https://www.blackhillsinfosec.com/blog/) - Hardware hacking posts and tools.
- [Voidstar Security Blog](https://voidstarsec.com/blog/) - Embedded firmware security research.
- [Raelize Blog](https://raelize.com/blog/) - Glitching and fault injection research.
- [Claroty Team82 Research](https://claroty.com/team82/research) - ICS, IoT and connected device research.
- [Firmware Analysis](https://fwanalysis.blogspot.com/) - Firmware analysis writeups.
- [w00tsec](https://w00tsec.blogspot.in/) - Firmware and embedded security research.
- [Embedded Bits](https://embeddedbits.org/) - Embedded systems and firmware articles.
- [Keen Lab](https://keenlab.tencent.com/en/) - Tencent Keen Lab research on cars, IoT and mobile.
- [Courk's Blog](https://courk.cc/) - Hardware and firmware reverse engineering.
- [IoT Security Wiki](https://iotsecuritywiki.com/) - IoT security resources and articles.
- [Cybergibbons](https://cybergibbons.com/) - IoT, hardware and encryption research.
- [K3170makan](https://k3170makan.medium.com/) - Firmware and embedded exploitation writes.
- [Tclaverie](https://blog.tclaverie.eu/) - Hardware hacking and reverse engineering notes.
- [CtrlU](https://ctrlu.net/) - Hardware hacking blog.
- [IoT Pentest](https://iotpentest.com/) - IoT penetration testing articles.
- [Duo Decipher](https://duo.com/decipher/) - Security research, including IoT.
- [0x42424242](https://blog.0x42424242.in/) - Embedded and hardware security.
- [Dan the IoT Man](https://dantheiotman.com/) - IoT hacking writeups.
- [danman's blog](https://blog.danman.eu/) - Hardware and IoT research.
- [Quentin Kaiser](https://quentinkaiser.be/) - IoT and hardware security.
- [Ice9 Blog](https://blog.ice9.us/) - Hardware security research.
- [F-Secure Labs](https://labs.f-secure.com/) - Threat research, including IoT malware.
- [mgsloan](https://mgsloan.com/posts/) - Hardware and firmware posts.
- [CJHackerz](https://cjhackerz.net/) - IoT and hardware security blog.
- [Synacktiv Publications](https://www.synacktiv.com/publications.html) - Exploit writeups and security research.
- [cr4.sh](https://blog.cr4.sh/) - Embedded and kernel exploitation research.
- [ktln2](https://ktln2.org/) - Hardware and firmware hacking.
- [Naehrdine](https://naehrdine.blogspot.com/) - Hardware hacking and reverse engineering.
- [Limited Results](https://limitedresults.com/) - Research on microcontrollers, fault injection and firmware protection.
- [fail0verflow](https://fail0verflow.com/blog/) - Console and hardware exploitation research.
- [Exploit Security Blog](https://www.exploitsecurity.io/blog) - IoT and hardware penetration testing.
- [Jilles](https://jilles.com/) - Hardware hacking and reverse engineering.
- [Syss Blog](https://blog.syss.com/) - Embedded, hardware and automotive security.
- [HardBreak Wiki](https://www.hardbreak.wiki/) - Hardware security wiki.
- [8ksec](https://8ksec.io/) - Mobile and embedded security research.
- [StarLabs Blog](https://starlabs.sg/blog/) - Advanced exploitation and hardware research.
- [boschko.ca](https://boschko.ca/) - Embedded security and reverse engineering.
- [0xtriboulet](https://steve-s.gitbook.io/0xtriboulet) - Embedded exploitation and hardware hacking notes.
- [Nozomi Networks Blog](https://www.nozominetworks.com/blog/) - OT and IoT security research.

### Websites and Wikis

- [Hacking Printers Wiki](http://hacking-printers.net/wiki/index.php/Main_Page) - Everything about printer hacking.
- [Siliconpr0n](https://siliconpr0n.org/) - Wiki and archive of integrated circuit reversing.
- [Router Passwords](https://192-168-1-1ip.mobi/default-router-passwords-list/) - Default router credential database by manufacturer.
- [OWASP Embedded Application Security Project](https://owasp.org/www-project-embedded-application-security/) - Best practices and tools for embedded application security.
- [OWASP Internet of Things Project](https://owasp.org/www-project-internet-of-things/) - IoT common vulnerabilities and attack surfaces.
- [Exploitee.rs Forum](https://forum.exploitee.rs/) - Community forum for device exploitation research.

### Podcasts

- [Darknet Diaries](https://darknetdiaries.com/) - Stories from the dark side of the internet, including hardware and IoT hacks.
- [Unnamed Reverse Engineering Podcast](https://unnamedre.com/) - Interviews about reverse engineering embedded and consumer devices.
- [The Amp Hour](https://theamphour.com/) - Electronics engineering podcast with hardware hacking guests.
- [Embedded.fm](https://embedded.fm/) - Embedded systems engineering podcast.

## People to Follow

- [Joe Grand](https://twitter.com/joegrand) - Hardware hacker (Kingpin), founder of Grand Idea Studio.
- [Andrew "bunnie" Huang](https://twitter.com/bunniestudios) - Hardware hacker, author of Hacking the Xbox and The Hardware Hacker.
- [Joe FitzPatrick](https://twitter.com/securelyfitz) - Hardware security researcher and co-founder of SecuringHardware.
- [Aseem Jakhar](https://twitter.com/aseemjakhar) - Founder of Payatu and nullcon, embedded and IoT security.
- [Cybergibbons](https://twitter.com/cybergibbons) - IoT and hardware security researcher.
- [Jasper van Woudenberg](https://twitter.com/jzvw) - Co-author of The Hardware Hacking Handbook, Riscure.
- [Dave Jones](https://twitter.com/eevblog) - EEVblog creator, electronics and test equipment.
- [Jilles Groenendijk](https://twitter.com/jilles_com) - Hardware hacking and reverse engineering.
- [Colin O'Flynn](https://twitter.com/colinoflynn) - Co-author of The Hardware Hacking Handbook, ChipWhisperer creator.
- [Dmitry Nedospasov](https://twitter.com/nedos) - Hardware security researcher and trainer.
- [Josh Datko](https://twitter.com/cryptotx) - Embedded security researcher and Cryptotronix founder.
- [Aaron Guzman](https://twitter.com/scriptingxss) - IoT security author and OWASP IoT project contributor.
- [Yashin Mehaboobe](https://twitter.com/YashinMehaboobe) - IoT and embedded security researcher.
- [Arun Magesh](https://www.linkedin.com/in/marunmagesh) - Hardware security researcher and author of the Hardware Hacking Cheatsheet.
- [Mr-IoT](https://twitter.com/v33riot) - Maintainer of IoTSecurity101.
- [Quentin Kaiser](https://twitter.com/qkaiser) - IoT and hardware security researcher.
- [Ilya Shaposhnikov](https://twitter.com/drakylar) - Embedded security researcher.
- [Mark C.](https://twitter.com/LargeCardinal) - Hardware and embedded security researcher.
- [9lyph](https://twitter.com/9lyph) - Reverse engineer and hardware hacker.
- [Charlie Miller](https://twitter.com/0xcharlie) - Automotive security researcher, formerly Uber ATC.
- [Samy Kamkar](https://twitter.com/samykamkar) - Creator of RollJam, Skyjack and other hardware attacks.
- [Ian Tabor](https://twitter.com/mintynet) - Automotive security researcher and Car Hacking Village staff.
- [OpenGarages](https://twitter.com/OpenGarages) - Community initiative for vehicle security research.
- [Car Hacking Village](https://twitter.com/CarHackVillage) - Official Car Hacking Village account.

## Awesome Lists and Related Resources

- [fkie-cad/awesome-embedded-and-iot-security](https://github.com/fkie-cad/awesome-embedded-and-iot-security) - Curated list of embedded and IoT security resources.
- [V33RU/IoTSecurity101](https://github.com/V33RU/IoTSecurity101) - Large guide to IoT security and penetration testing.
- [jaredthecoder/awesome-vehicle-security](https://github.com/jaredthecoder/awesome-vehicle-security) - Curated vehicle security resources.
- [HQarroum/awesome-iot](https://github.com/HQarroum/awesome-iot) - Curated IoT resources.
- [engn33r/awesome-bluetooth-security](https://github.com/engn33r/awesome-bluetooth-security) - Bluetooth and BLE security resources.
- [iDoka/awesome-canbus](https://github.com/iDoka/awesome-canbus) - CAN bus tools, libraries and research.
- [iDoka/awesome-linbus](https://github.com/iDoka/awesome-linbus) - LIN bus tools and resources.
- [embedded-boston/awesome-embedded-systems](https://github.com/embedded-boston/awesome-embedded-systems) - Embedded systems engineering resources.
- [PreOS-Security/awesome-firmware-security](https://github.com/PreOS-Security/awesome-firmware-security) - Firmware security documentation and tools.
- [IamAlch3mist/Awesome-Embedded-Systems-Vulnerability-Research](https://github.com/IamAlch3mist/Awesome-Embedded-Systems-Vulnerability-Research) - Embedded vulnerability research.
- [tylerha97/awesome-reversing](https://github.com/tylerha97/awesome-reversing) - Reverse engineering resources.
- [secfigo/Awesome-Fuzzing](https://github.com/secfigo/Awesome-Fuzzing) - Fuzzing resources and tools.
- [edelahozuah/awesome-wifi-security](https://github.com/edelahozuah/awesome-wifi-security) - Wi-Fi security resources.
- [doegox/awesome-rfid-talks](https://github.com/doegox/awesome-rfid-talks) - RFID and NFC security talks.
- [souravbaghz/AwesomeHardwareHacking](https://github.com/souravbaghz/AwesomeHardwareHacking) - Hardware hacking resources.
- [W00t3k/Awesome-Cellular-Hacking](https://github.com/W00t3k/Awesome-Cellular-Hacking) - Cellular hacking resources.
- [Orange-Cyberdefense/awesome-industrial-protocols](https://github.com/Orange-Cyberdefense/awesome-industrial-protocols) - Industrial protocol security resources.
- [hslatman/awesome-industrial-control-system-security](https://github.com/hslatman/awesome-industrial-control-system-security) - ICS security resources.
- [0xricksanchez/paper_collection](https://github.com/0xricksanchez/paper_collection) - Collection of offensive security papers.
- [andreia-oca/awesome-embedded-fuzzing](https://github.com/andreia-oca/awesome-embedded-fuzzing) - Embedded fuzzing papers and tools.
- [MrOplus/Awesome-SDR](https://github.com/MrOplus/Awesome-SDR) - Software-defined radio resources.
- [jcldf/ultimate-hardware-hacking-gear-guide-](https://github.com/jcldf/ultimate-hardware-hacking-gear-guide-) - Community hardware hacking gear guide.

## Contributing

Contributions are welcome. To add or update a resource, open a pull request that:

- Adds one resource per pull request, or a small, focused set.
- Uses the format `- [Name](URL) - Short description.`
- Links to a working, publicly accessible page (no dead links, no affiliate or referral links).
- Places the entry alphabetically or in the most relevant existing section.
- Marks commercial products or services with `(commercial)`.
- Keeps descriptions factual and free of marketing language.

For corrections, dead links or suggestions, open an issue instead. Please keep this list focused on hardware hacking, embedded security and IoT security.

## License

This work is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/). See the [LICENSE](LICENSE) file for the full text.

## Acknowledgements

This list stands on the shoulders of several community projects and their maintainers:

- [fkie-cad/awesome-embedded-and-iot-security](https://github.com/fkie-cad/awesome-embedded-and-iot-security) - Fraunhofer FKIE, released under CC0.
- [V33RU/IoTSecurity101](https://github.com/V33RU/IoTSecurity101) - V33RU and contributors.
- [jaredthecoder/awesome-vehicle-security](https://github.com/jaredthecoder/awesome-vehicle-security) - Jared the Coder and contributors.
- [HQarroum/awesome-iot](https://github.com/HQarroum/awesome-iot) - Halim Qarroum and contributors.
- [OWASP Internet of Things Project](https://owasp.org/www-project-internet-of-things/) and [OWASP Embedded Application Security Project](https://owasp.org/www-project-embedded-application-security/).
- The many researchers, bloggers and tool authors linked throughout this list, whose public work makes it possible.

If you believe your work has been included without proper attribution or license compatibility, please open an issue and it will be corrected promptly.
