# mnblzs

[简体中文](README.md) | **English**

**Hardware Design · Motor Drive · Robotics Systems**

I work on board-level hardware for robots and embedded devices, focusing on how power, drive, sensing and communication fit together. This page collects my hardware projects, PCB designs and debug notes — the practice of taking a design from schematic capture through prototype validation.

[📂 Hardware Portfolio](https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.md) · [📄 Portfolio PDF](https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.pdf) · [🔧 Open Hardware on EasyEDA](https://oshwhub.com/donnan) · [✉️ Email](mailto:2030146103@qq.com)

## Focus Areas

| Area | Main topics |
| --- | --- |
| Robot hardware | System power, low-level control, sensor interfaces, harnesses and board-to-board connections |
| Motor drive | FOC drive hardware, three-phase power bridges, gate drivers, current sensing and encoder interfaces |
| Power and storage | Multi-rail power trees, buck-boost supplies, supercapacitor storage/protection, battery management |
| Communication and interfaces | USB signal conditioning, CAN / RS485 / UART, peripheral interfaces and system integration |
| PCB and validation | Schematic design, layout and routing, prototype bring-up, BOM and manufacturing documentation |

## PCB Gallery

| Robot power + low-level control | Solar car control board | RoboMaster main control board |
| :---: | :---: | :---: |
| <a href="https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/imgs/full/img_17.png"><img src="https://raw.githubusercontent.com/mnblzs/resume-portfolio/main/portfolio/imgs/img_17.png" width="280" alt="Robot power and low-level control PCB"></a> | <a href="https://github.com/mnblzs/solar-car-hardware"><img src="https://raw.githubusercontent.com/mnblzs/solar-car-hardware/main/images/controller-pcb.webp" width="280" alt="Solar car control board PCB"></a> | <a href="https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.md"><img src="https://raw.githubusercontent.com/mnblzs/resume-portfolio/main/portfolio/imgs/img_02.png" width="280" alt="RoboMaster main control board PCB"></a> |
| Power distribution and control interfaces | Regulation, motor drive and peripheral connections | Robot control and communication |

Click an image for the corresponding files; more photos and PCB images are in the [full portfolio](https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.md).

## Open Hardware Repositories

Complete schematics, PCBs, BOMs and documentation are organized in each repository and can be imported into EasyEDA Pro (JLCEDA Professional) for review or replication.

| Repository | Content | Key devices / interfaces |
| --- | --- | --- |
| [gh125-cable-tester](https://github.com/mnblzs/gh125-cable-tester) | GH125 harness continuity and pinout test fixture | TP4059 charging, GH125-S02/S04/S07 connector matrix, MST22D18G2 slide switch |
| [stm32f4-dev-board](https://github.com/mnblzs/stm32f4-dev-board) | 2025 season infantry robot main control board | STM32F407 (project annotation F405RGT6), ME3121 + AMS1117 supply, SN65HVD232D CAN |
| [mt6835-magnetic-encoder](https://github.com/mnblzs/mt6835-magnetic-encoder) | RM25 engineering robot joint magnetic encoder module | MT6835GT + STM32F103C8T6, MAX3051 CAN, DJI 3508 mounting pattern |
| [usb3-redriver-pi3eqx7502](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) | USB 3.0 long-cable repeater board (signal conditioning) | PI3EQX7502AI, 8-position DIP switch for EQ / DE, 2-layer 43.59 × 57.42 mm |
| [solar-car-hardware](https://github.com/mnblzs/solar-car-hardware) | 2024 solar car three-board solution | CN3305 boost charging, supercapacitor cell protection, TPS63070 + DRV8837 control board |

**Find by need**: harness repair / pinout → `gh125-cable-tester`; main control board and CAN peripherals → `stm32f4-dev-board`; joint angle feedback → `mt6835-magnetic-encoder`; USB 3.0 speed loss on long camera cables → `usb3-redriver-pi3eqx7502`; system power and storage → `solar-car-hardware`.

All five repositories share the same structure: `docs/` for reading material, `hardware/` for the EDA project and component list, plus `LICENSE`, `NOTICE` and a `SHA256SUMS` checksum file — run `sha256sum -c SHA256SUMS` after cloning to verify the design files.

### Featured: USB 3.0 ReDriver Repeater Board

Addresses signal attenuation on long USB 3.0 links. Built around the **PI3EQX7502**, it serves as a signal repeater and configuration-evaluation board so EQ / DE settings can be tuned for a specific cable and device combination.

- **Circuit design**: bidirectional USB signal path, 3.3 V supply and DIP-switch configuration circuitry.
- **Design records**: the repository includes configuration notes, link test conditions and debug records for reference against a real setup.
- **Public files**: schematic PDF / SVG, EasyEDA project, BOM, Gerbers and STEP model.

[Project page](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) · [Schematic](https://github.com/mnblzs/usb3-redriver-pi3eqx7502/blob/main/hardware/schematic.pdf) · [Hardware files](https://github.com/mnblzs/usb3-redriver-pi3eqx7502/tree/main/hardware)

### Featured: Solar Car Hardware

Early hardware work for the **2024 engineering-training new-energy car**: a three-board split between charger, supercapacitor and control boards, covering energy input, storage protection and motor drive.

| Module | Design focus |
| --- | --- |
| Charger board | CN3305-based charging circuit |
| Supercapacitor board | Series supercapacitor storage and protection circuit |
| Control board | STM32F103 minimum-system carrier, TPS63070 buck-boost supply and DRV8837 brushed motor drive |
| Peripherals | RFID, voice module, top marker lamp, status LEDs and mode-select headers |

The repository focuses on PCB design and hardware functional documentation, and provides the EasyEDA project plus board previews. Motor soft-start, speed control and peripheral functions require MCU firmware.

[Project page](https://github.com/mnblzs/solar-car-hardware) · [Design project](https://github.com/mnblzs/solar-car-hardware/tree/main/hardware) · [EasyEDA open-source page](https://oshwhub.com/donnan/gong-xun-tai-yang-neng-xiao-che-kong-zhi-di-ban)

## More Project Work

The following is documented in the portfolio with project descriptions, PCB and hardware photos.

| Project | Hardware focus |
| --- | --- |
| Dual-arm robot and mobile base | System power, low-level controller, sensor interfaces, harnesses and integration |
| Lower-limb exoskeleton hardware | Joint motor ESCs, IMU, magnetic encoders and PCB / FPC modules |
| RoboMaster infantry and engineering robots | Main control boards, power distribution, CAN communication and actuator drive |
| Line-following and IMU inertial-navigation car | Control core, expansion board, power tree and sensor interfaces |
| ODrive-based FOC driver | STM32F407, DRV8303 and three-phase full-bridge drive hardware |

[Browse the illustrated portfolio →](https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.md)　[View PDF →](https://github.com/mnblzs/resume-portfolio/blob/main/portfolio/portfolio.pdf)

## Design and Debug

Day-to-day hardware work covers solution definition, component selection, schematic and PCB design, prototype bring-up and system integration. Beyond single-board function, I also care about power distribution, interface definition, harness assembly and downstream maintenance.

- **Design tools**: EasyEDA Pro, Altium Designer, KiCad.
- **Debug tools**: oscilloscope, logic analyser, electronic load.
- **Validation**: supply rails and ripple, communication links, thermal rise and system-level behaviour.
- **Documentation**: schematics, BOM, manufacturing files and debug notes organized to project scope.

## Contact

Happy to discuss PCB design, power, motor drive and robot hardware, and to hear suggestions on the published designs.

- **Email**: [2030146103@qq.com](mailto:2030146103@qq.com)
- **QQ**: 2030146103
- **Project feedback**: please open an Issue in the relevant repository with the board revision, operating conditions and observed behaviour.

---

This profile contains two kinds of material: open-source designs and portfolio showcases. Which files are available, their permitted use and licensing are governed by each repository's documentation and LICENSE; a portfolio showcase does not imply that all design files have been released.

Some projects are early learning and practice work and still have room for improvement. Thanks to the community's open designs and their authors for the inspiration, and to everyone who sends feedback and suggestions.
