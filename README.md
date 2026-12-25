# Robot arm controller PCB

KiCad schematics and PCB layouts for a robot arm controller based on the STM32F411VE.

## Main parts

- STM32F411VETx microcontroller
- LM2596S-5 and MP2359 step-down converters, TLV1117-33 regulator
- USB with ESD protection (USBLC6-2SC6)
- SWD / ST-Link connection
- Screw terminals and pin headers for I/O

## Files

| Path | Content |
|---|---|
| `TLD.kicad_pro` | Main project, with sheets for power, I/O, USB, oscillator, ST-Link and buttons |
| `Controller/` | Controller board: schematic and PCB |
| `LayoutRobotArm/` | Robot arm board: schematic and PCB |

## Open the project

Install KiCad 6 or later, then open a `.kicad_pro` file.

## License

See [LICENSE](LICENSE).
