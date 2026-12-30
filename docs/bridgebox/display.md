# Touchscreen Display

The BridgeBox display is an optional 5-inch touchscreen that shows what your units hold: each bay's color, material,
weight and state, each unit's temperature and humidity, and the dryer controls one tap away.

**It is firmware, not hardware.** It is an image you flash onto a **BTT K-Touch**. A **BTT Panda Touch** is the same
board under another name, so one left over from a Bambu printer works too.

<figure markdown="span">
  ![BridgeBox display screens](../assets/images/bridgebox/panel-light-169.webp#only-light){ width="520" loading=lazy }
  ![BridgeBox display screens](../assets/images/bridgebox/panel-dark-169.webp#only-dark){ width="520" loading=lazy }
  <figcaption>The home screen, the unit list with All AFC units ticked, an AMS HT card drying, and the popup a tapped spool opens.</figcaption>
</figure>

!!! note

    The display reads the printer through Moonraker over WiFi. It never touches the AMS bus, so unplugging it, even
    mid-print, changes nothing on the printer.

## What it shows

- **One unit at a time.** The **Unit** button in the top bar names the unit on screen. Tap it for a list of every unit
  with its bays, then tap a unit to show it.
- **Every bay.** Each tile shows the filament, how full the spool is, its print temperatures and its Spoolman spool.
  Its **T# / Runout** button sets the tool number and the infinite-runout lane, from any lane on the printer, and
  **Scan Tag** reads the spool's tag. Tap the spool itself to load, unload or eject it, or reset the lane.
- **All AFC units.** Tick **All AFC units** in the unit list and the printer's other AFC units join it: BoxTurtle,
  NightOwl, QuattroBox, EMU, HTLF, ViViD, ACE, ACE 2, OpenAMS and a toolchanger's tools. Each gets the same card, with
  its buffer when it has one.
- **Dryer Menu.** An AMS 2 Pro, AMS HT, ACE or ACE 2 card has a Dryer Menu that works like OrcaSlicer's: pick the
  filament type and it sets the temperature and time, checks the spools and starts the cycle: see [Drying](#drying).
- **Printers.** The printer button at the right of the top bar names the printer on screen and switches between
  every printer the panel has logged into: see [Printers](#printers).
- **Filament switch.** A unit on a filament switch shows the extruders it feeds, and Load asks which one: see
  [Filament switch](#filament-switch).
- **Flash AMS.** Updates an AMS unit to Bambu's firmware from the panel: see [Flash AMS](#flash-ams).

## The files

Both are in `firmwares/BridgeBox_Display/` in the AFC-Klipper-Add-On folder.

| File | Flash at | Keeps saved WiFi and printers | Use it for |
|------|----------|-------------------------------|------------|
| `bridgebox-full-0x0.bin` | `0x0` | No over USB, yes from the update page | The first flash, recovery, and bootloader changes |
| `bridgebox-update-app-0x10000.bin` | `0x10000` | Yes | Every update after that |

## First flash

This replaces the stock BTT firmware. It works from the printer's Raspberry Pi over SSH, or from any computer with
Python. These steps use esptool 5, whose commands are spelled with dashes (`flash-id`, `write-flash`).

1. **Get esptool 5.** On a Pi, put it in its own folder:

    ```bash
    python3 -m venv ~/esptool-venv
    ~/esptool-venv/bin/pip install "esptool>=5,<6"
    ```

    On Windows or a Mac, `pip install "esptool>=5,<6"` and run plain `esptool` in place of
    `~/esptool-venv/bin/esptool` below.

2. **Download the images:**

    ```bash
    mkdir -p ~/bridgebox_display && cd ~/bridgebox_display
    wget -O bridgebox-full-0x0.bin https://raw.githubusercontent.com/J0eB0l/AFC-Klipper-Add-On/BridgeBox/firmwares/BridgeBox_Display/bridgebox-full-0x0.bin
    wget -O bridgebox-update-app-0x10000.bin https://raw.githubusercontent.com/J0eB0l/AFC-Klipper-Add-On/BridgeBox/firmwares/BridgeBox_Display/bridgebox-update-app-0x10000.bin
    ```

3. **Connect the panel's USB-C and find its port.** It is a CH340 serial port, listed by
   `ls -l /dev/serial/by-id/` as `usb-1a86_USB_Serial-if00-port0`. If more than one `1a86` port is listed, unplug the
   panel, list again and take the one that went away. Never flash a port Klipper uses. On Windows it is a `COM` port,
   on a Mac `/dev/cu.wchusbserial...`.
4. **Check it is the right board.** This only reads:

    ```bash
    ~/esptool-venv/bin/esptool --chip esp32s3 -p /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0 flash-id
    ```

    Look for `Chip type: ESP32-S3` and `Detected flash size: 16MB`.

5. **Flash the full image.** `--erase-all` clears the stock firmware first:

    ```bash
    ~/esptool-venv/bin/esptool --chip esp32s3 -p /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0 -b 460800 --after watchdog-reset write-flash --erase-all 0x0 bridgebox-full-0x0.bin
    ```

    It ends with `Hash of data verified.` and the panel restarts into setup.

## Setup on the panel

The panel walks through this on its first start:

1. **Choose your network** and enter its password. Leave it blank for an open network. The panel joins the network
   to check the password before going on.
2. **Moonraker address:** the printer the BridgeBox is plugged into, for example `http://192.168.1.50`. A port typed
   on the end (`:7125`) moves to the next step, and a missing `http://` is added.
3. **Port:** `7125` unless you moved Moonraker.
4. **API key:** usually blank.

It saves, restarts and connects. The units appear by themselves once the printer reports them.

## Drying

A unit with a heater has a **Dryer Menu**: an AMS 2 Pro, an AMS HT, an ACE or an ACE 2. On an AMS HT it sits on the
card, under a ring with the dryer's state. The menu is laid out and works like OrcaSlicer's AMS drying window.

=== "Settings"

    ![The Dryer Menu of an AMS 2 Pro: the unit idle at 18 percent humidity on the left, and on the right twelve filament types with PETG picked, 65 C and 12 h, the PETG preset line, Stop and Next](../assets/images/bridgebox/display-dry-settings-169.webp){ width="520" loading=lazy }

    Pick the filament type and the temperature and time come from OrcaSlicer's drying table for that unit: the
    values Bambu's filament profiles give an AMS 2 Pro and an AMS HT, and their lower values while the unit feeds a
    print. The minus and plus buttons change either one, from 45 °C up to the unit's ceiling (65 °C on an AMS 2 Pro,
    85 °C on an AMS HT) and from 1 to 24 h. An ACE takes 40 °C up and 1 to 12 h. The menu opens on the coolest
    setting among the spools in the unit, and a filament type it doesn't know counts as PLA. **Stop** ends a running
    cycle.

=== "Spool check"

    ![The spool check: two PLA spools marked with an exclamation mark, PETG and ABS ticked, the rotate switch, and Start drying off](../assets/images/bridgebox/display-dry-check-169.webp){ width="520" loading=lazy }

    **Next** checks the spools. Each one whose heat distortion temperature is below the setting gets an exclamation
    mark, and **Start drying** stays off until those spools are taken out. On an ACE the marks are only advice.
    **Rotate spool when drying** is here too, on units that can turn their spools; it is off while a lane is loaded to
    the hub or the toolhead.

=== "Start"

    ![Starting: Checking filament location, with a progress bar](../assets/images/bridgebox/display-dry-start-169.webp){ width="520" loading=lazy }

    **Start drying** sends `AFC_BAMBU_HEATER_START` (`AFC_ACE_DRY` on an ACE) and shows OrcaSlicer's start steps until
    the unit reports that it is drying, or why it refused.

=== "Drying"

    ![An AMS HT card drying: the ring at 85 C target, Drying, humidity 6 percent, temperature 85 C, 7h 12m left, and the Dryer Menu button](../assets/images/bridgebox/display-dry-card-169.webp){ width="520" loading=lazy }

    While a unit dries, its ring shows the target temperature and fills as the cycle runs, with the humidity, the
    temperature and the time left. Without a cycle it shows the humidity.

=== "Can't dry"

    ![Unable to dry right now, due to filament in AMS outlet, with an Unload button](../assets/images/bridgebox/display-dry-unload-169.webp){ width="520" loading=lazy }

    A unit that can't dry says why: it isn't connected, another unit is already drying on the BridgeBox's supply (see
    [Power for drying](drying.md#power-for-drying)), or an AMS HT has its filament in the toolhead. That one gets
    **Unload** when nothing is printing.

## Printers

The panel keeps every printer it has logged into, up to eight. The printer button at the right of the top bar names
the one on screen, the way Mainsail or Fluidd name it: their printer name, else the printer's hostname.

=== "Switch"

    ![The Printers list: four saved printers, the one on screen marked Showing, the others with their state and print progress](../assets/images/bridgebox/display-printers-166.webp){ width="520" loading=lazy }

    Tap the printer button for the list. Each printer shows its address, its state and how far a print has got. Tap
    one to switch to it. The panel switches on the spot, with no restart, on the same WiFi.

=== "Add"

    **+ Add printer** asks for the new printer's address, port and API key, as in setup, then restarts on it. The
    printer it was showing stays in the list.

=== "Delete"

    ![A saved printer swiped left, with a red Delete button](../assets/images/bridgebox/display-printers-delete-166.webp){ width="520" loading=lazy }

    Swipe a saved printer left to show its **Delete** button, and tap it. The printer on screen can't be deleted:
    switch to another one first.

=== "Settings"

    ![The Settings sheet: Flash AMS under AMS firmware, then Change WiFi and Log out under Network and printers](../assets/images/bridgebox/display-settings-166.webp){ width="520" loading=lazy }

    **Settings > Change WiFi** moves the panel to another network and keeps the saved printers. **Settings > Log
    out** forgets the network and every saved printer, and starts setup again.

## Filament switch

On a printer with a [filament switch](filament-switch.md), the panel shows where each lane loads.

=== "Unit"

    ![An AMS 2 Pro card with a SWITCH E0/E1 chip, and each bay saying Loads to E0 or Loads to E1](../assets/images/bridgebox/display-switch-home-166.webp){ width="520" loading=lazy }

    A unit on a switch inlet carries a **SWITCH** chip naming the extruders its outlets feed, and each bay says which
    extruder its lane loads to.

=== "Load"

    ![Load T0 lane1, through the filament switch: E0, the lane is set to it, or E1, moves the lane to it](../assets/images/bridgebox/display-switch-load-166.webp){ width="520" loading=lazy }

    **Load** on such a lane asks which extruder to load it into. Picking the one it is set to loads it; picking the
    other moves the lane there first, then loads it. The question only comes up while the switch answers and is
    calibrated.

## Updating

Both ways keep the saved network and printer.

=== "From a browser"

    The panel serves its own update page; its address is on the Settings sheet (the cog in the top bar). Open that
    address, choose `bridgebox-update-app-0x10000.bin` on the **Panel** card and press **Update panel**. The panel
    shows `Updating NN%`, then restarts on the new version.

    The page also takes `bridgebox-full-0x0.bin` and still keeps the saved network and printers. Use it when a
    release changes the bootloader: the app image alone leaves the old bootloader in place. Don't switch the panel off
    while it says `Updating 100%`.

=== "From OrcaSlicer"

    The panel leaves its address and version with the printer it shows, in Moonraker's database (namespace
    `bridgebox_display`, one item per panel). OrcaSlicer's AFC build lists the panel on its Update page from there and
    updates it through the panel's own page.

=== "Over USB"

    ```bash
    ~/esptool-venv/bin/esptool --chip esp32s3 -p /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0 -b 460800 --after no-reset write-flash 0x10000 bridgebox-update-app-0x10000.bin
    ~/esptool-venv/bin/esptool --chip esp32s3 -p /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0 --after watchdog-reset erase-region 0xe000 0x2000
    ```

    The second command makes the panel start the image just written. After a browser update it may be running from
    its other slot, and without it the USB update would change nothing.

If a new version fails to start, the panel goes back to the version it was running.

## Flash AMS

The panel can update an AMS 1, AMS 2 Pro or AMS HT to Bambu's firmware, through the AMS updater on the printer. Set
that up first: [Updating the AMS units](firmware.md#updating-the-ams-units) says how.

=== "Open it"

    ![The Settings sheet, with Flash AMS under AMS firmware](../assets/images/bridgebox/display-settings-166.webp){ width="520" loading=lazy }

    Open **Settings** (the cog in the top bar) and press **Flash AMS**.

=== "Unit"

    ![The Flash AMS list: each unit with its model, its firmware and a chip](../assets/images/bridgebox/flash-ams-units.webp){ width="520" loading=lazy }

    Each unit shows its model and the firmware it runs. The chip says when Bambu has a newer version, or that the unit
    already runs the newest.

=== "Version"

    ![The versions for an AMS 2 Pro: 05.00.22.22, the newest, 05.00.22.19, and 04.00.21.87, installed, from a file beside the updater](../assets/images/bridgebox/flash-ams-versions.webp){ width="520" loading=lazy }

    The newest two from Bambu for that model, and any image you put beside the updater on the printer. The one the
    unit runs is marked Installed.

=== "Confirm"

    ![The confirm sheet: Bambu AMS 1 runs 04.00.21.87, this writes 05.00.22.22](../assets/images/bridgebox/flash-ams-confirm.webp){ width="520" loading=lazy }

    **Flash** writes it, in a few minutes. The units on that BridgeBox read offline until it is done, and Klipper
    keeps running. While a print runs, the button stays off.

=== "Done"

    ![The result: Bambu_AMS_1 now runs 05.00.22.22, was 04.00.21.87](../assets/images/bridgebox/flash-ams-done.webp){ width="520" loading=lazy }

    The sheet says how it went. Leaving it during an update is fine: an **Updating** row at the top of the list goes
    back to it.

=== "Finish"

    ![A Finish row above the units, for a unit that waits in its bootloader](../assets/images/bridgebox/flash-ams-finish.webp){ width="520" loading=lazy }

    If an update stops partway, the unit waits in its bootloader. Keep it powered, open Flash AMS again and tap the
    **Finish** row.

The panel's update page has the same on its **AMS** card: pick the unit and the version, then press **Flash AMS**.

## HelixScreen

[HelixScreen](https://github.com/prestonbrown/helixscreen), the open source touchscreen interface for Klipper, controls
BridgeBox and its advanced features through AFC. It runs on many printers' own screens, a Raspberry Pi, or a separate
device on your network, and needs nothing extra on the BridgeBox.

- **Units come and go live.** An AMS you plug in shows up with its bays, spools and dryer, and one you unplug leaves.
- **Drying.** Start and stop the dryer of an AMS 2 Pro or AMS HT, set the temperature and up to 24 hours, and turn the
  spools while they dry with **Rotate spools**. The chamber temperature and humidity show with it.
- **Each unit as its own model**, the BMCU included.
- **Filament switch.** Load on a lane that can go either way asks which toolhead to feed.
- **Scan Spool Tag** in a slot's menu reads the tag where the spool sits.

BridgeBox support is in HelixScreen 1.2 and newer. If 1.2 isn't offered yet, set **Settings > Updates > Update
Channel** to **Beta**, then tap **Check for Updates**.

## What can go wrong

| The panel shows | Meaning |
|-----------------|---------|
| `No WiFi` | It cannot join the saved network. Use **Settings > Change WiFi**. |
| `No answer at that address` | The Moonraker address or port is wrong, or the printer is off. A printer with a static address whose netmask is narrower than the network (a `/24` on a `/22` network, say) doesn't answer a panel outside that range. |
| `HTTP 401 -- API key?` | Moonraker does not trust the panel. Add the panel's network to `trusted_clients` under `[authorization]` in `moonraker.conf`, or add the printer again with Moonraker's API key (**+ Add printer**, then delete the old entry). |
| No units | Check the units show online in Mainsail or Fluidd first. |
| Nothing, or it keeps restarting, after a USB flash | Flash the full image again. |

[Next step: Klipper Commands](commands.md){ .md-button }
