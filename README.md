# RoboCup Rescue Line carrier

This 119 × 99 mm KiCad carrier distributes a 3S robot battery, connects eight VL53L0X range sensors to a XIAO ESP32S3, and provides mounting and wiring for one Waveshare Servo Adapter A. The Raspberry Pi 5 is the main computer and mounts separately. Revision P1 is a fit and electrical review. The servo power branch is intentionally open pending peak-current measurements.

[Design document](docs/design.md) · [Actual-size fit template](docs/fit-template.pdf) · [Schematic PDF](output/pdf/rescue_line_schematic.pdf) · [KiCad project](rescue_line_carrier.kicad_pro)

![Top and underside placement at the same scale](docs/assembly-fit.png)

Open the project with KiCad 9.0.5 or a compatible newer version. The project includes its custom symbol library, footprints and simplified module models. The standard KiCad footprint and model libraries supply the catalog parts.
