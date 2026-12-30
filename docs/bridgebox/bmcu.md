# BMCU

The BMCU is a community-built feeder for four spools that stands in for a Bambu AMS 1. BridgeBox runs it on the same
bus as Bambu's own units, or by itself, on any BMCU firmware.

<figure markdown="span">
  ![BMCU filament path](../assets/images/bridgebox/bmcu-light.webp){ loading=lazy }
  ![BMCU filament path](../assets/images/bridgebox/bmcu-dark.webp){ loading=lazy }
  <figcaption>Not to scale. Each lane has a feeder, an odometer and a buffer of its own. All four share the splitter
  and the toolhead sensor, if there is one.</figcaption>
</figure>

## Connecting it

!!! warning "Power off first"

    Switch off the BridgeBox's 24 V supply before you plug a BMCU in or take it out. Doing that with the power on can
    damage the BMCU. Klipper can keep running.

1. Switch off the BridgeBox's 24 V supply.
2. Plug the BMCU into the bus the way it would go on its Bambu printer.
3. Switch the supply back on.

The BMCU takes the next free AMS bay, and its lanes and `T#` show up without a restart. AFC recognizes it by itself, so
there is nothing to set in the config. See [Bays, Lanes and Hot-Swap](bays.md).

It counts as one of the four boxed units a BridgeBox runs, in any mix with AMS 1 and AMS 2 Pro units, with up to eight
AMS HT units beside them. Four BMCUs make 16 lanes.

### Its number on the bus

BMCU firmware built as `AMS_AUTO` takes its number from the BridgeBox, the way an AMS does, and so does
[AFC's firmware](#afcs-bmcu-firmware). A build named `AMS_A`, `AMS_B`, `AMS_C` or `AMS_D` keeps the number of its
letter, so give each BMCU on a BridgeBox a letter of its own.

## Loading

=== "With a toolhead sensor"

    The BMCU feeds until the sensor sees the filament. Then it presses the filament into the extruder gears, so the
    extruder has it before it turns.

=== "Without a toolhead sensor"

    Set `pin_tool_start: buffer` in the `[AFC_extruder]` the chain feeds. The lane then ends the load itself: at the
    extruder gears its buffer fills up and its odometer stops, and the feed stops there.

    With a filament sensor at the splitter, AFC also checks that the filament went past it.

### Every load is checked

Once the filament is at the gears, the extruder turns and the lane has to see the filament move with it. That proves the
gears have hold of it. If they don't, AFC backs the lane off 50 mm and feeds it again. A lane that still won't load is
pulled back, and AFC says why.

### It learns its own path

On the first load, the lane's odometer measures the run from the BMCU to the extruder. AFC keeps that figure with the
unit's ID, so it stays with the BMCU whichever bay it is on. After that, a load that runs well past it is stopped,
instead of pushing filament somewhere it shouldn't go.

## Unloading

=== "AFC's BMCU firmware"

    Each lane waits `dist_hub` mm past the BMCU's own lane switch. A new spool is fed to that point as soon as it goes
    in, and an unload stops there. Set it a little short of your splitter, and each load only runs from the splitter to
    the extruder.

    Set one lane and keep it:

    ```
    SET_HUB_DIST LANE=lane8 LENGTH=1000
    SAVE_HUB_DIST LANE=lane8
    ```

    Or set every BMCU lane on the chain at once, in the chain's section:

    ```ini
    [AFC_BridgeBox Chain_1]
    dist_hub: 1000
    ```

    It takes 120 to 5000 mm. With `dist_hub` left at its default, an unload brings the filament all the way back to the
    BMCU. With a filament sensor at the splitter, an unload also makes sure the filament has cleared it.

=== "Any other BMCU firmware"

    An unload pulls back the length the firmware was built with. Pick a build whose length is a little more than the run
    from the extruder gears to the far end of your splitter, so the lane clears the splitter for the next one. AFC
    measures the length on the first unload and keeps it.

To take a spool out, eject its lane with `LANE_UNLOAD LANE=<lane>`. The BMCU pulls the filament all the way back.

## Spools

Push the filament into a lane until the BMCU takes it. Then pick the lane's spool in Spoolman, or set its material and
color by hand. AFC counts the weight down as it prints, and the lane keeps its spool through a restart.

When a spool ends, AFC pauses the print or changes to the lane's runout lane, and it can print the filament left in the
tube first. See [When a spool runs out](spools.md#when-a-spool-runs-out).

## AFC's BMCU firmware

AFC comes with firmware for a BMCU that has two microswitches in each lane and RGB lane lights. You find it in
[`firmwares/BMCU`](https://github.com/J0eB0l/AFC-Klipper-Add-On/tree/BridgeBox/firmwares/BMCU). It adds:

- **Lanes that wait at the splitter.** `dist_hub` sets where, as [above](#unloading).
- **A gentle stop at the extruder.** The feed slows down as the lane's buffer fills and stops once it is full, so it
  doesn't grind the filament at the gears.
- **Unloads that end at a switch.** A lane that goes all the way back stops at the BMCU's own lane switch, not after a
  counted length.
- **Its number from the BridgeBox.** Every BMCU runs the same image.

Flash it with [BMCU Flasher](https://github.com/jarczakpawel/BMCU-Flasher) over the BMCU's own USB port, with the BMCU
unplugged from the BridgeBox, and calibrate its buffers afterward. The [README beside the image](https://github.com/J0eB0l/AFC-Klipper-Add-On/tree/BridgeBox/firmwares/BMCU#readme)
has each step.

The firmware is built from [BMCU-C](https://github.com/jarczakpawel/BMCU-C-PJARCZAK) by Paweł Jarczak and comes with its
source, under the GPL version 2.

`AFC_BAMBU_VERSION UNIT=<bay>` shows which firmware a BMCU runs.

## When a lane won't load or unload

| The message says | What to check |
|---|---|
| The extruder did not take the lane | The filament reaches the extruder gears and the spool turns freely. If it happens on every lane, calibrate the BMCU's buffers. |
| The BMCU's odometer never moved | The filament is stuck at the BMCU, or that lane's magnet does not turn with its wheel. |
| The pull back does not clear the splitter | Run `LANE_UNLOAD LANE=<lane>` to pull the filament all the way back, and flash firmware that pulls back farther. |

[Next step: Filament Switch](filament-switch.md){ .md-button }
