# Arduino Shield

Complete design files for a Arduino Shield PCB, built with SMD components, and created using [EasyEDA Pro](https://pro.easyeda.com/).

![Project Colors Demo](.github/imgs/repo-img.png) 

## Project Structure

```
hardware/
├── schematic/        # EasyEDA schematic (Arduino_Shield.sch.json)
├── pcb/              # EasyEDA PCB layout (Arduino_Shield.pcb.json)
├── libraries/        # Custom symbol and footprint
├── datasheets/       # Component datasheets
└── manufacturing/    # Gerbers, drill files, BOM and pick-and-place
case/                 # 3D model of the enclosure (.step)
firmware/             # Source code and compiled firmware
```

## Getting Started

1. **Import the Libraries** - In EasyEDA Pro, import the custom symbol and footprint from `hardware/libraries/` into your personal library so the mounting holes resolve correctly.
2. **Open the Project** - Create a new project, then use **File > Import** to import `hardware/schematic/Arduino_Shield.sch.json` and `hardware/pcb/Arduino_Shield.pcb.json`.
3. **Review the Design** - Inspect the schematic and PCB layout, and run the Design Rule Check (DRC) to ensure it meets your needs.
4. **Customize or Export** - Make any modifications, then use **Export > PCB Fabrication File (Gerber)**, **Export > BOM** and **Export > Pick and Place** to regenerate the manufacturing files. Pre-generated files are already available in `hardware/manufacturing/`.
5. **Order the PCB** - Zip the contents of `hardware/manufacturing/gerbers/` and submit them to your preferred PCB manufacturer (e.g. JLCPCB). For SMT assembly, also upload `BOM.xlsx` and `PickAndPlace.xlsx`.
6. **Get the Components** - Purchase the components listed in `hardware/manufacturing/BOM.xlsx` (LCSC part numbers are included where available).
7. **Assemble the Hardware** - Solder the components.

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is Distributed under the MIT License - see the [LICENSE](LICENSE) file for information.

## Support

If you are having problems, please let me know by [raising a new issue](https://github.com/ImSeanConroy/arduino-shield/issues/new/choose).