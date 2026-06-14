# Custom Handwired Split Keyboard
Engineered a fully custom split keyboard around the RP2040, designing per-key PCBs and writing all firmware from scratch.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="D1.jpg" width="100%"><br>Finished dactyl manuform with trackball</td>
        <td align="center">
        <img src="D2.jpg" width="100%"><br>Keyboard on my desk (2024)</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="D4.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Lights off</td>
    </tr>
</table>

## Overview

During summer 2023, I got really into mechanical keyboards and that quickly evolved into custom keyboards. That then escalated into ergonomic keyboards and split keyboards until I decided to make one myself as a summer project.

My search ended when I stumbled upon the dactyl manuform, a split keyboard that had a separate thumb cluster as well as a 3-dimensional staggered profile accommodating the different lengths of each finger.

Furthermore, I decided to go all in and included a rotary encoder, small OLED screens for graphics, a trackball for an ergonomic mouse, and invested in some [Amoeba Kings by DIYKeyboards](https://www.etsy.com/nz/listing/1505060775/amoeba-king-single-switch-pcb-single-key) to integrate per-key RGB.

Most parts were ordered on AliExpress, with the main case ordered from [Wylderbuilds](https://www.instagram.com/wyldbulider/) with a left side 5-key thumb cluster, and a right side trackball + 3-key thumb cluster.

## How it works

### Circuitry
- Uses a Raspberry Pi Pico (RP2040) with QMK firmware
- Each half uses its own MCU to power its half, with the split communicating between the 2 MCUs via firmware, where one acts as the master
- Each key has its own PCB via Amoeba King PCBs, soldered together in columns and rows
- A PMW3389 sensor is used for the trackball
- Rotary encoder with button input for simple rotational input whilst also acting as a key

### Assembly
- Case is 3D printed with knurled heat inserts for screws, to secure bottom plates
- Custom double-ended GX16 aviator connectors for secure and reliable connections between the split halves
- Switches of choice were Gateron Browns (60 switches), since they were cheap and I like tactiles
- Kailh PCB sockets used with the Amoeba Kings so the switches are hot-swappable
- Trackball uses roller bearings (MR63ZZ) as I have a preference for low stiction and didn't mind the directional drag as a trade-off
- Keycaps were all [1u SA PBT keycaps from Signature Plastics](https://spkeyboards.com/collections/sa-individual-keycaps/products/sp-sa-1-space)

## Build process

### Parts of importance

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="0-amoeba_king.jpg" style="width:100%; height:600px; object-fit:cover;"><br><a href="https://www.etsy.com/nz/listing/1505060775/amoeba-king-single-switch-pcb-single-key">Amoeba Kings by DIYKeyboards</a></td>
        <td align="center">
        <img src="40-pi_pico.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Raspberry Pi Pico — MCU</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="34-both_halves.jpg" width="100%"><br><a href="https://www.instagram.com/wyldbulider/">Printed case by Wylderbuilds</a>
        <br><i>Site I originally ordered the case from has since expired</i>
        </td>
    </tr>
</table>

### Initial Thoughts
This was my first big project that needed lots of soldering, which was problematic as I had barely any experience with soldering at this point in time. Trying to solder components this small with no experience onto the Amoeba Kings was a mess, and it wasn't helping that I was using my dad's old soldering kit, which ran way too hot.

Getting results like these made me think twice about the difficulty of the project:

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="36-bad_soldering.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Iron too hot causing burns</td>
        <td align="center">
        <img src="37-bad_soldering_2.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Really bad soldering</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="35-small_diodes.jpg" style="width:100%; height:600px; object-fit:cover;"><br>SMD diodes next to an NZ dollar coin</td>
    </tr>
</table>

But I kept trying, and after investing in a new soldering setup, I managed to get the hang of it.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="1-amoeba_king.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Successful soldering</td>
        <td align="center">
        <img src="38-good_soldering_iron.jpg" style="width:100%; height:600px; object-fit:cover;"><br>New soldering setup</td>
    </tr>
</table>

### Case

#### Fitting
The case was nicely printed and sturdy, but there were some tolerance problems. As I wanted hot-swappable switches, the sockets on the case were way too tight and needed a lot of force to push back out. I ended up sanding each socket to make a looser fit. The case also had some sharp edges which I decided to sand down, along with using putty to fill in the empty spaces near the OLED screens.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="2-switches_on_case.jpg" width="100%"><br>Switches on the case after sanding</td>
        <td align="center">
        <img src="3-keycaps_on_switches.jpg" width="100%"><br>Keycaps on the switches</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="4-pcbs_on_switches.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Underside with the completed Amoeba Kings</td>
    </tr>
    <tr>
        <td align="center">
        <img src="MISC1.jpg" width="100%"><br>Before sanding sharp edges</td>
        <td align="center">
        <img src="MISC2.jpg" width="100%"><br>After sanding sharp edges</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="MISC3.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Putty used to fill empty spaces near OLED displays</td>
    </tr>
</table>

#### Ergonomics
Putting the keys on the case also allowed me to test how it felt to type on, particularly the thumb cluster, which I found comfortable.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="5-side_view.jpg" style="width:100%; height:300px; object-fit:cover;"><br>3D stagger of the dactyl manuform</td>
        <td align="center">
        <img src="6-testing_ergonomics.gif" style="width:100%; height:300px; object-fit:cover;"><br>Testing ergonomics</td>
    </tr>
</table>

### Soldering

#### Rows and Columns
Each key PCB requires 4 wires across columns, and 1 wire down rows. Despite the confusing shape of each half, it's really just a big keypad (or grid) with some rows having dead keys (keys that don't work, acting as padding). The entire split keyboard is really one big keyboard that is 12 columns (6 + 6) by 6 rows.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="7-6_column_2_row.jpg" style="width:100%; height:600px; object-fit:cover;"><br>6 columns and 2 rows</td>
        <td align="center">
        <img src="8-v_data+_data-_gnd.jpg" style="width:100%; height:600px; object-fit:cover;"><br>4 wires across columns</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="9-curvature.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Solid core allows for rigidity that lets wires follow the 3-dimensional stagger</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="20-completed_matrix.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Completed matrix of right half</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="21-completed_matrix_out_of_case.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Completed matrix plugged into MCU</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="24-both_matrix.jpg" width="100%"><br>Completed split</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="41-soldering_diagram.jpg" width="100%"><br>Wiring diagram — grey squares are unused keys, and each half wires its own columns and rows to its respective MCU</td>
    </tr>
</table>

#### Split Connection
For the connecting cable, I took an old 4-core wire, some PET nylon tubing, paracord, and 2 GX16 connectors. The female ends of the GX16 connectors are fitted onto the case, using the screw to lock them tightly in place. A micro-USB to USB-C adaptor was used for the MCUs for a more universal connection.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="23-custom_connector.jpg" width="100%"><br>Connecting cable</td>
        <td align="center">
        <img src="29-GX16_connector.gif" width="100%"><br>Secure and reliable connection</td>
    </tr>
    <tr>
        <td align="center">
        <img src="22-gx16.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Female end locked tightly to the case</td>
        <td align="center">
        <img src="33-front_ports.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Front ports with the completed wiring — USB-C adaptor for the MCU</td>
    </tr>
</table>

### Testing
Below is the numerous testing and progress checks done throughout the build process.

#### RGB LEDs and Switches
To make it easier for myself, I took an approach of learning how the firmware and wiring worked for 1 key (key press and LED), before slowly moving up to more keys and more rows.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center" colspan="2">
        <img src="10-testing_per_key_rgb.gif" style="width:100%; height:600px; object-fit:cover;"><br>Per-key RGB</td>
    </tr>
    <tr>
        <td align="center">
        <img src="11-per_key_on_switches.gif" style="width:100%; height:600px; object-fit:cover;"><br>RGB through the switch</td>
        <td align="center">
        <img src="12-per_key_on_keycaps.gif" style="width:100%; height:600px; object-fit:cover;"><br>RGB through the keycaps</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="27-per_key_rgb.jpg" style="width:100%; height:600px; object-fit:cover;"><br>RGB LEDs at full brightness</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="MISC7.jpg" style="width:100%; height:600px; object-fit:cover;"><br>They are so bright!</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="13-testing_one_key_press.gif" style="width:100%; height:600px; object-fit:cover;"><br>Single key press</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="14-testing_multiple_key_presses.gif" style="width:100%; height:600px; object-fit:cover;"><br>Multiple key presses</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="25-testing_split_functionality.gif" style="width:100%; height:600px; object-fit:cover;"><br>Split functionality</td>
    </tr>
</table>

#### OLED Screens
To add more features, I included small 64x128 OLED screens that could be used to display images, animations, or even small metrics like words per minute (WPM). Using OLED screens taught me about interfacing using the I2C peripheral on the MCU.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center" colspan="2">
        <img src="15-oled_working.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Getting OLED working</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="16-oled_pikachu_surprised.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Still images — surprised Pikachu</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="17-oled_rick_roll.gif" style="width:100%; height:600px; object-fit:cover;"><br>Animations — Rick Roll</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="19-bongo_wpm.gif" style="width:100%; height:600px; object-fit:cover;"><br>WPM bongo cat</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="18-oled_on_case.jpg" style="width:100%; height:600px; object-fit:cover;"><br>OLED on the case</td>
    </tr>
</table>

#### Rotary Encoder and Trackball
The rotary encoder was used as a colour modifier, shifting hue, value, or saturation with its rotation, with its button used to change which colour property was being adjusted. The trackball was implemented so the keyboard could be used as a complete set without needing an external mouse, acting as an ergonomic mouse.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center" colspan="2">
        <img src="26-testing_rotary_encoder.gif" style="width:100%; height:600px; object-fit:cover;"><br>Rotary encoder</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="28-trackball.gif" style="width:100%; height:600px; object-fit:cover;"><br>Trackball</td>
    </tr>
</table>

### Failures

#### YC8
There were a few features I didn't manage to implement due to difficulty or bad planning, or where an attempt was made but damaged the component so badly it was unusable and I had no spares.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center" colspan="2">
        <img src="39-YC8.gif" style="width:100%; height:600px; object-fit:cover;"><br>This was the initial idea for the connectors instead of the GX16s — YC8 connectors, which use a sturdy locking and slide-release mechanism. This failed because the component was fragile and the slide-release mechanism was hard to pull, sitting too close to the bottom plate and leaving no room for a good grip.</td>
    </tr>
</table>

#### Battery
Despite all the testing and implementation of the RGB LEDs, they were not functional in the end because I hadn't accounted for the combined draw of 60 LEDs, the trackball sensor, and the OLED screens pulling way too much current from the MCU. The master side only transfers the same voltage to the other MCU via the VBUS pin on the Pi Picos, but they're still limited to the same source in terms of current. The LEDs, trackball, and OLED screens couldn't all be driven at once on the MCUs alone. A solution was to use an external battery, but the configuration didn't leave enough space for any holder. I initially tried a 3.7V lithium-ion battery, then a 3 x AA setup, but both were unsuccessful.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="MISC4.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Lithium-ion battery holder</td>
        <td align="center">
        <img src="MISC5.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Lithium-ion holder is too big</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="MISC6.jpg" style="width:100%; height:600px; object-fit:cover;"><br>3 x AA battery holder is also too big</td>
    </tr>
</table>

### Development End
The keyboard worked for 6 months before an MCU died, but in that time it only took me around 2 weeks to get comfortable with the key layout. The LEDs and OLEDs never ended up working, as I prioritised getting the trackball working, which was really comfortable to use over a standard mouse. During usage, there was a common problem where a key would stop working — this was because I hadn't hot-glued the PCBs onto the case (which would've been fine since I had hot-swappable sockets on them), leading to the PCBs lifting and losing contact.

<table style="width:100%; table-layout:fixed;">
    <tr>
        <td align="center">
        <img src="32-MCU.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Completed wiring with the MCU</td>
        <td align="center">
        <img src="31-screws.jpg" style="width:100%; height:600px; object-fit:cover;"><br>Screws to secure the bottom plate onto the case</td>
    </tr>
    <tr>
        <td align="center" colspan="2">
        <img src="30-lifted_key.gif" style="width:100%; height:600px; object-fit:cover;"><br>Lifted key</td>
    </tr>
</table>