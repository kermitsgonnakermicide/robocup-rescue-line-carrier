# Rescue Line carrier design

**Revision P1 · 1 December 2026 · placement and routing review**

The carrier fits within the robot’s 120 × 100 mm limit. It measures **119 × 99 mm**, uses two copper layers on a nominal 1.6 mm board, and has four 3.2 mm chassis holes. P1 routes the sensor, control and Pi-power connections. Servo supply, return and reservoir connections remain open for load sizing. The fabricator, service tier, copper weight and chassis installation are pending.

## Mechanical arrangement

The eight 2.50 mm vertical JST-XH sensor sockets form a row along one edge. The XIAO sits in two removable seven-pin female headers with its USB-C at the right edge. The XT60 sits at the left edge. The IMU and I²C mux use through-hole headers. The two-wire voltmeter connects by cable. The Pi 5, range sensors and COB LEDs mount on the robot.

![Component and underside placement](assembly-fit.png)

| Mount | Envelope or hole pattern | Installation and evidence |
|---|---|---|
| Chassis | 109 × 89 mm hole centers | Four M3 clearance holes, each 5 mm from the adjacent board edges. Check the chassis posts against the 1:1 print. |
| U4 servo buck | 54.5 × 24 mm reserved, 50.4 × 20.0 mm pad centers | Four plated solder pads on the component side. Photo-derived pitch for the long blue module. |
| U2 CJMCU-9548 | 22 × 31.2 mm reserved | Two rows of twelve holes on 2.54 mm pitch. The 2.45 × 1.05 mm transverse plated slots accommodate row-spacing uncertainty around 16.51 mm nominal. Verify both rows with the actual headers. |
| U3 7Semi ES-12149 | 27 × 21 mm | The six-pin and four-pin rows are offset. Header coordinates came directly from the vendor DXF and were matched by name to its top-view photo. |
| M1 KitsGuru KG569 | 67.8 × 38.9 × 15 mm nominal | Underside, four M3 clearance holes. The seller’s dimensioned top photo yields approximately 62 × 33 mm between spacer centers. The USB end faces the carrier edge. |
| M2 Waveshare Adapter A | 42 × 33 mm, 37 × 28 mm mounting pitch | Underside, four 2.8 mm holes for M2.5 hardware. Power goes to its green input terminal. USB and UART connect by cable. |
| M3 COB relay | 45 × 19 mm reserved | The selected board’s underside photo shows no chassis holes. Two insulating ties pass through four slots around the relay housing. Use a 4 mm insulating pad underneath the module and keep the screw terminals accessible. |

The assembly model assumes 12 mm insulating standoffs for M1 and M2. Allow approximately 27 mm below the carrier for the USB buck assembly, plus the space required by plugs, cable bends and fasteners. Trim through-hole leads and check the underside insulation and screw-head clearance on assembly. The module models show the occupied space. They approximate component heights and omit mating cables.

| Top assembly | Underside assembly |
|---|---|
| ![Top of PCB](top-3d.png) | ![Underside of PCB](underside-3d.png) |

Mechanical sources include the [7Semi drawing and pinout](https://7semi.com/learn/es-12149.html), the [7Semi board DXF](https://7semi.com/content/3d-files/dfx_step/10199.dxf), the [CJMCU module and pin labels](https://makerlab.ph/products/tca9548a-i2c-8-ch-multiplexer-module), the [KitsGuru module and drawing](https://kitsguru.com/products/5a-cc-cv-w-usb-voltmeter-led-drive-step-down-lithium-charger-power-module-case), the [Waveshare dimensions](https://www.waveshare.com/product/modules/bus-servo-adapter-a.htm), and the [relay product gallery](https://robocraze.com/products/1-channel-5v-relay-module).

### The four XL4015 pads

With the module facing up, rotate it until the input pads are on the left and the positive pads are at the top. The origin below is the center of the four-pad rectangle. Positive X runs right and positive Y runs down.

| Module pad | X (mm) | Y (mm) | Carrier net |
|---|---:|---:|---|
| IN+ | −25.2 | −10.0 | VBAT_3S |
| IN− | −25.2 | +10.0 | GND |
| OUT+ | +25.2 | −10.0 | V_SERVO |
| OUT− | +25.2 | +10.0 | GND |

The front-on vendor photo measures approximately 642 × 281 pixels across the PCB and 599 × 239 pixels between pad centers. Scaling the photo by the 54 mm length of the matching long-board reference gives about 50.4 × 20.1 mm. The footprint rounds the pitch to **50.4 × 20.0 mm**. Each carrier pad is 4.1 × 3.6 mm with a 2.4 × 1.8 mm plated slot for a short soldered lead. Pad polarity comes from the printed markings. Terminal geometry and joint current capability both need a physical check.

Robocraze also lists 30 × 20 mm, which conflicts with the photographed proportions and component scale. Print page two of the template at **100%** and verify its 50 mm scale bar. Check all four holes together. A different delivered revision needs a different footprint before ordering. [Robocraze gallery](https://robocraze.com/products/xl4015-dc-dc-step-down-adjustable-power-supply-module) · [Front-on image](https://robocraze.com/cdn/shop/products/60_80fe7f8e-999f-4054-a002-2bf86a4c1c0c.png) · [54 mm module reference](https://www.mantech.co.za/datasheets/products/XL4015E1_BG.pdf) · [Actual-size template](fit-template.pdf)

## Power distribution

| Source | Path | Design detail |
|---|---|---|
| 3S, 2200 mAh battery | J9 XT60PW-M → J10 → KG569 USB buck → Pi 5 | Board-mounted male XT60 has pad 2 positive and pad 1 negative. J10 carries the two input wires only. Set and meter the external USB output for the Pi before connecting it. |
| Battery | J9 → J12 | Two-wire voltmeter reads whenever the pack is connected. The design has a direct battery input without a carrier fuse. |
| Battery | J9 → U4 XL4015 → J11 → Waveshare → ST3215-HS | The schematic defines the path. P1 reserves all four U4 terminals, both J11 terminals and both C2 terminals from drive copper. |
| Pi 5 USB host | USB cable → XIAO → USB_VBUS | Supplies pin 3 of all sensor sockets and the 5 V relay input connector. Only the host attached at the XIAO USB-C sources this rail. The carrier shares ground with the battery. |
| XIAO regulator | XIAO_3V3 → U2, U3 and logic pull-ups | Keeps the upstream I²C domain at 3.3 V. |

The battery is approximately 12.6 V fully charged and 11.1 V nominal for conventional 3S LiPo. The XL4015 is a buck converter, so the servo rail drops as the pack loses headroom. Waveshare gives 2.4 A locked-rotor current per ST3215-HS. Measure the simultaneous peak, its duration, continuous current and minimum battery voltage during a representative run. Use these to decide if the converter, pads, wire, connector and final copper can carry the drive load. The 2 mm Pi-buck input feed and return are separate from this deferred branch. [Buck specifications](https://robocraze.com/products/xl4015-dc-dc-step-down-adjustable-power-supply-module) · [ST3215-HS specifications](https://www.waveshare.com/st3215-hs-servo-motor.htm)

Pi 5 normally limits the **combined downstream USB budget to 600 mA** when it does not detect a 5 V / 5 A supply. A recognized 5 A supply enables 1.6 A. KitsGuru does not specify a 5 A USB-PD contract for the linked module. Budget the XIAO, eight powered sensor boards, relay coil and any USB-connected servo-adapter electronics together. Mux selection switches I²C signals only. Check the Pi under load with the relay engaged and the robot peripherals active. [Raspberry Pi power documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) · [KitsGuru module](https://kitsguru.com/products/5a-cc-cv-w-usb-voltmeter-led-drive-step-down-lithium-charger-power-module-case)

C1 reserves a 220 µF / 25 V radial electrolytic across the battery. C2 reserves 470 µF / 25 V at servo power. Both are unpopulated in P1. Confirm converter transient response, capacitor ripple rating, inrush and the observed rail dip before fitting either.

## Control and harnesses

| Interface | Pin assignment | Operation |
|---|---|---|
| J1–J8 | 1 SCL, 2 SDA, 3 USB VBUS, 4 GND | J1 is CH0 through J8 at CH7. Use 5 V VIN-compatible VL53L0X breakouts. |
| U2 mux | XIAO D4 SDA, D5 SCL, D3 active-low reset | Address 0x70 with A0–A2 grounded. Configure D3 open-drain and release it for normal operation. |
| U3 IMU | Same upstream SDA/SCL and 3.3 V, ADD low | BNO055 address 0x28 stays visible during channel changes. Check heading with drive motors and relay energized because the adapter is on the reverse face nearby. |
| J13 / J14 | 1 GPIO, 2 GND | Momentary buttons use D0 / GPIO1 and D1 / GPIO2 with 10 kΩ pull-ups. Pressed reads low. |
| J15 | 1 TX, 2 RX, 3 GND | XIAO D6 / GPIO43 and D7 / GPIO44. With adapter jumper A, connect matching TX–TX and RX–RX labels per Waveshare. With jumper B, use the Pi-to-adapter USB cable. |
| J16 | 1 USB VBUS, 2 GND, 3 active-low relay IN | D8 / GPIO7 high drives Q1 and turns the relay on. The base pulldown releases it at reset. Wire the external COB driver supply through COM and NO. |
| J10 / J11 / J12 | 1 positive, 2 GND | Respectively Pi-buck input, servo-adapter power, and battery voltmeter. |

Each VL53L0X normally answers at 0x29. Enable one mux channel at a time. A bare sensor needs its specified low-voltage supply. The 5 V headers assume a breakout with a compatible input regulator and I²C voltage interface. R4/R5 and RN1/RN2 are optional pull-ups, initially unpopulated. Check the actual breakouts’ pull-ups before fitting the arrays. A different breakout can expose different I/O voltages even with the same sensor IC. When powering the XIAO from a laptop with the battery disconnected, leave the external adapter UART unplugged to avoid driving an unpowered module through its inputs. The relay contacts switch the external COB driver circuit, whose voltage, current and inrush still need verification. [7Semi IMU pinout](https://7semi.com/learn/es-12149.html) · [XIAO pinout](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) · [VL53L0X carrier example](https://www.pololu.com/product/2490) · [Waveshare cable and jumper instructions](https://docs.waveshare.com/Bus_Servo_Adapter_A/Product-Wiring-Example)

## Verification and fabrication status

KiCad 9.0.5 reports **zero ERC errors and warnings**, **zero schematic-to-PCB parity issues** and **zero DRC violations apart from seven intentionally open connections**. The seven opens comprise one battery-positive branch into U4, four ground-return connections associated with U4/J11/C2, and two links joining the three V_SERVO terminals. The layout contains no V_SERVO tracks. The sensor channels, optional pull-up pads, and Pi-buck input pair are routed. Ground pours have copper exclusions around the deferred terminals. [Electrical check](erc.txt) · [Board check](drc.txt)

P1 uses 0.30 mm signal routes, 0.55 mm logic-supply routes, 0.60 / 0.30 mm standard vias and two-layer ground copper. Two millimetres is the width of each dedicated battery-to-Pi-buck main conductor. There is no controlled-impedance USB pair on this board. USB runs in external cables. The routing uses the installed KiCad 9 board API and CLI with FreeRouting. The headless API server and routing commands in the supplied design guide are absent in this installation.

Before fabrication, check the four-pad and spacer templates, the selected fabricator’s plated-slot capability, screw and cable access, actual sensor breakout ratings, Pi 5 USB current budget, and the COB driver rating. After the servo load measurement, select the drive rail operating range and copper geometry, route supply and return together, and repeat the electrical and physical checks. The assembly views demonstrate board-level fit. Chassis, cable bend radii, thermal performance and physical module interchangeability still need hardware verification.

[Editable schematic](../rescue_line_carrier.kicad_sch) · [Editable board](../rescue_line_carrier.kicad_pcb) · [Schematic PDF](../output/pdf/rescue_line_schematic.pdf)
