# Installation

BridgeBox is installed with the AFC-Klipper-Add-On installer, the same way as any other AFC unit. The installer
writes a single `[AFC_BridgeBox]` section, and that section builds every unit, lane, hub and sensor for the AMS units
on the bus.

This simulated walkthrough installs a BridgeBox over WiFi, joins it to the network from a phone and plugs in an AMS 2 Pro
and an AMS HT (82 seconds, no sound):

<video controls preload="none" playsinline width="1920" height="1080" poster="../../assets/video/bridgebox-wifi-install-2027-01-01.webp" style="display:block;width:100%;height:auto;border-radius:.4rem" aria-label="Simulated walkthrough: running AFC's installer with the BridgeBox set to WiFi only, joining it to your WiFi from a phone, then plugging in an AMS 2 Pro and an AMS HT, with the popups and their lanes showing up in Fluidd">
  <source src="../../assets/video/bridgebox-wifi-install-2027-01-01.mp4" type="video/mp4">
  <a href="../../assets/video/bridgebox-wifi-install-2027-01-01.mp4">Download the WiFi setup video (MP4)</a>
</video>

!!! note

    All examples in this section assume that you are running the commands on the SBC that runs Klipper and the
    AFC-Klipper-Add-On.

!!! warning "Testing branch"

    Until BridgeBox is part of an AFC release, it lives on the `BridgeBox` branch of
    [J0eB0l/AFC-Klipper-Add-On](https://github.com/J0eB0l/AFC-Klipper-Add-On/tree/BridgeBox). Use that branch for the
    steps below.

## Prerequisites

- Everything on the AFC [installation prerequisites](https://www.afcproject.dev/installation/getting-started.html)
  list: Klipper, Moonraker, Mainsail or Fluidd, and Python 3.8 or newer.
- A BridgeBox wired to your AMS units and powered (see [Hardware and Wiring](hardware.md)).
- An `[AFC_extruder]` section for the extruder the AMS will feed, with a toolhead sensor.

## Step 1: Get the AFC-Klipper-Add-On

=== "Command Line"
    ```bash
    cd ~
    git clone -b BridgeBox https://github.com/J0eB0l/AFC-Klipper-Add-On.git
    cd AFC-Klipper-Add-On
    ```
=== "Explanation"

    This clones the AFC-Klipper-Add-On with BridgeBox support into your home directory and changes into it. If you
    already have AFC installed from another copy, see [Updating an existing install](#updating-an-existing-install).

## Step 2: Run the installer

From within the `AFC-Klipper-Add-On` directory, start the installer on the BridgeBox branch:

```bash
./install-afc.sh -b BridgeBox
```

!!! warning "Keep `-b BridgeBox`"

    Without it, the installer switches the copy to `main`, which has no BridgeBox support. Use it every time you run
    the installer or `./update-afc.sh`.

=== "First unit"

    From the main menu choose **I. Install New System**, then pick **BridgeBox** from the list of unit types by its
    number.

=== "Additional unit"

    If AFC is already installed with another unit, such as a BoxTurtle, choose **A. Install Additional System** and
    pick **BridgeBox**. The installer asks for a chain name and offers the first free one (`Chain_2`, `Chain_3` and so
    on).

## Step 3: BridgeBox options

The installer lists the options below, numbered. Type an option's number to change it, then **I** to install. Each
one can be changed later in the chain's file: `AFC/AFC_BridgeBox_1.cfg` for `Chain_1`, `AFC/AFC_BridgeBox_2.cfg` for
`Chain_2`, and so on.

#### `Use a toolhead sensor or ramming with the Bambu AMS buffer?`

=== "Description"
    **Sensor** if the extruder the AMS feeds has a toolhead filament sensor: the installer then asks for its pin.
    **Ramming** if it has none: the AMS buffer stands in for one.
=== "Configuration"
    Sets `pin_tool_start` in the extruder's `[AFC_extruder]` section, to the sensor's pin or to `buffer`. See
    [Extruder](configuration.md#extruder).

#### `Units on this chain`

=== "Description"
    How many AMS or AMS 2 Pro units (0 to 4) and how many AMS HT units (0 to 8) this BridgeBox will run. Count the most
    units you will ever run on it: raising the AMS count later moves every HT lane up. The defaults, 4 and 8, are the
    most a Bambu bus takes.
=== "Configuration"
    Sets `pool_ams` and `pool_ht`. See [Bays, Lanes and Hot-Swap](bays.md).

#### `Connection`

=== "Description"
    How Klipper reaches the BridgeBox:

    1. **USB.**
    2. **USB, then WiFi:** once the BridgeBox joins your WiFi from its `bb-bridge` hotspot, Klipper moves over by
       itself.
    3. **WiFi only:** join the `bb-bridge` hotspot from a phone, choose your network and enter the address the page
       shows. The installer takes it as the page writes it, bare (`192.168.1.50`) or as the page's whole
       `serial_port: tcp://...` line.
=== "Configuration"
    Sets `connection` and `serial_port`. See [USB and WiFi](connection.md).

#### `USB serial port`

=== "Description"
    `A` for **auto**, which lets AFC find the BridgeBox on USB by itself. You can also pick one of the listed ports by
    number or type a `/dev/serial/by-id/` path. Auto is recommended.
=== "Configuration"
    Sets `serial_port`. A WiFi only BridgeBox has no USB serial port.

#### `Filament switch`

=== "Description"
    **Yes** if this chain has, or will have, a filament switch on its bus. The switch is then set up from a prompt as
    soon as it answers, and can be plugged in or taken out later with no restart.
=== "Configuration"
    Sets `pool_switch: 1`. See [Filament Switch](filament-switch.md).

#### `Extruder unit will be connected to`

=== "Description"
    Shown when the printer has more than one extruder: the extruder this BridgeBox feeds, for example `extruder` or
    `extruder1`. One BridgeBox feeds one extruder.
=== "Configuration"
    Sets `extruder` in the chain's section.

!!! note "Buffer"

    The installer does not ask about a buffer for a BridgeBox. Every AMS has its own buffer, and the BridgeBox chain
    reads it for you.

## Step 4: Restart and check

Restart Klipper, then run:

```
AFC_BAMBU_UIDS
```

This lists every unit on the bus and the BridgeBox firmware version. Each unit claims a bay once AFC's PREP has run,
and its lanes appear in Mainsail or Fluidd. `AFC_BRIDGEBOX_BAYS` shows which bay each unit took.

!!! tip

    The first load on each unit measures its own filament path. There is no bowden length to set for a BridgeBox.

## Updating an existing install

If you already run AFC from the official repository and want to add BridgeBox, switch that copy to the BridgeBox
branch and run the installer again:

```bash
cd ~/AFC-Klipper-Add-On
git remote add bridgebox https://github.com/J0eB0l/AFC-Klipper-Add-On.git
git fetch bridgebox BridgeBox
git checkout -b BridgeBox bridgebox/BridgeBox
./install-afc.sh -b BridgeBox
```

Your existing units and their config files are kept. Use the additional unit menu (`A`) to add the BridgeBox.

## Manual installation

If you would rather not use the installer, copy `templates/AFC_BridgeBox_1.cfg` from the AFC-Klipper-Add-On folder to
`AFC/AFC_BridgeBox_1.cfg` in your Klipper config folder, where AFC's `[include AFC/*.cfg]` loads it. Set `extruder`,
then restart. The template is commented throughout; [Configuration](configuration.md) covers every option.

!!! warning

    Do not write `[AFC_BambuAMS]`, `[AFC_lane]`, `[AFC_hub]` or `[AFC_buffer]` sections for Bambu units yourself. The
    `[AFC_BridgeBox]` section builds them, and a hand-written section on the same lane numbers or names can stop
    Klipper from starting.

[Next step: USB and WiFi](connection.md){ .md-button }
