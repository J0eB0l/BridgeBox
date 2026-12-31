# TPU Feed Assist

Bambu Lab's TPU Feed Assist Module pushes soft TPU from an external spool to one toolhead, so the filament doesn't
buckle or drag in the tube. It takes its power from the BridgeBox, and `AFC_TPU_ASSIST` does the rest: popups in
Mainsail, Fluidd or KlipperScreen ask which extruder the module is on, set that toolhead up for it and lead you through
the load. Run the command again to unload the TPU or turn the module off.

This simulated walkthrough sets it up on a Snapmaker U1's e3, from the cable to loaded TPU (70 seconds, no sound):

<video controls preload="none" playsinline width="1920" height="1080" poster="../../assets/video/tpu-assist-u1-e3-2026-12-31.webp" style="display:block;width:100%;height:auto;border-radius:.4rem" aria-label="Simulated walkthrough: plugging the TPU Feed Assist Module into the BridgeBox, turning TPU assist on for extruder e3 of a Snapmaker U1, the steps by hand at the toolhead, and loading the TPU">
  <source src="../../assets/video/tpu-assist-u1-e3-2026-12-31.mp4" type="video/mp4">
  <a href="../../assets/video/tpu-assist-u1-e3-2026-12-31.mp4">Download the TPU assist video (MP4)</a>
</video>

## Connecting it

- Plug the module's 4-pin power cable into one of the BridgeBox's two AMS ports, or into a free 6-pin port of an AMS
  with the 4-pin to 6-pin adapter that comes with the module. An AMS passes the BridgeBox's power on to it.
- Run a PTFE tube from the module's outlet to the toolhead you want to print TPU with. Put the spool on a holder in front
  of the module's inlet.
- There is no section to add. The first `[AFC_BridgeBox]` chain brings the command, on any extruder of the printer.

The module takes TPU from 85A to 95A HF.

## Turning it on

TPU assist is off until you turn it on. While no print is running, run this in the console:

```gcode
AFC_TPU_ASSIST
```

Then pick the extruder the module is on. A printer with one extruder skips this step.

<figure markdown="span">
  ![Two popups: one asks which extruder the module is connected to, the next offers to unload the toolhead and turn TPU assist on](../assets/images/bridgebox/tpu-turn-on-light.webp){ width="760" loading=lazy }
  ![Two popups: one asks which extruder the module is connected to, the next offers to unload the toolhead and turn TPU assist on](../assets/images/bridgebox/tpu-turn-on-dark.webp){ width="760" loading=lazy }
</figure>

If a lane is loaded in that toolhead, AFC unloads it first. The filament can stay in its feeder or unit. Choose **The
toolhead is already empty** if you took it out by hand.

While TPU assist is on:

- The toolhead has a lane and a `T#` of its own for the TPU. The other lanes keep their `T#`.
- Lanes that feed this toolhead otherwise don't load. Lanes on other toolheads work as before.
- Nothing but the TPU assist steps feeds or retracts the TPU outside a print.
- It stays on over a restart, with the TPU still recorded as loaded.

??? note "One extruder and no toolchanger"

    On a printer with one extruder and no toolchanger, TPU assist uses AFC's virtual bypass. The TPU has no `T#` there,
    and AFC loads no lane until TPU assist is turned off.

## Loading TPU

Turning it on opens the steps to load. Home the printer first.

<figure markdown="span">
  ![Two popups: the four steps to load TPU, then the question whether TPU came out of the nozzle](../assets/images/bridgebox/tpu-load-light.webp){ width="760" loading=lazy }
  ![Two popups: the four steps to load TPU, then the question whether TPU came out of the nozzle](../assets/images/bridgebox/tpu-load-dark.webp){ width="760" loading=lazy }
</figure>

1. Unplug the usual tube at the toolhead, pull any other filament clear of it and plug the module's tube in.
2. Press the feed button on the module. Its light stays on while it assists.
3. Push the TPU into the module's inlet. The module drives it to the toolhead's extruder.
4. Choose **Load**. The toolhead moves over the bed, heats and feeds `tool_stn` slowly to the nozzle.
5. Choose **Yes** when TPU came out, or **No, feed again** for another length.

The console then names the tool to print with, for example `TPU is loaded in e2 as T0`. Slice the TPU for that `T#`.
The lane's material is set to TPU. Its color, temperatures and Spoolman spool can be set like any other lane's.

!!! tip "Keep an eye on the spool"

    A toolhead with a filament sensor of its own tells AFC when the TPU runs out. On a toolhead without one, make sure
    the spool holds enough for the print.

## Unloading and turning it off

Run the same command again:

```gcode
AFC_TPU_ASSIST
```

The menu offers to load, unload or turn it off.

<figure markdown="span">
  ![The TPU assist menu with the buttons Load, Unload and Turn off](../assets/images/bridgebox/tpu-menu-light.webp){ width="372" loading=lazy }
  ![The TPU assist menu with the buttons Load, Unload and Turn off](../assets/images/bridgebox/tpu-menu-dark.webp){ width="372" loading=lazy }
</figure>

**Unload** takes the TPU out in this order, so that the module and the extruder never pull against each other:

<figure markdown="span">
  ![Two popups with the five steps to unload TPU](../assets/images/bridgebox/tpu-unload-light.webp){ width="760" loading=lazy }
  ![Two popups with the five steps to unload TPU](../assets/images/bridgebox/tpu-unload-dark.webp){ width="760" loading=lazy }
</figure>

**Turn off** gives the toolhead back to the lanes it had before, with their settings. If TPU is still loaded, it opens
the unload steps first. Then plug the toolhead's usual tube back in.

## Options

These are optional. They go in the first chain's section and count for the whole printer.

```ini
[AFC_BridgeBox Chain_1]
#tpu_load_position: 135, 100, 50
#tpu_load_speed: 1.5
#tpu_unload_speed: 5
#tpu_load_temp: 230
#tpu_travel_speed: 100
```

| Option | Default | Description |
|--------|---------|-------------|
| `tpu_load_position` | middle of the bed, Z 50 | The X, Y and Z a load and an unload run at. Z is only ever raised. |
| `tpu_load_speed` | `1.5` | How fast a load feeds the TPU to the nozzle, in mm/s. |
| `tpu_unload_speed` | `5` | How fast an unload backs the TPU out of the extruder, in mm/s. |
| `tpu_load_temp` | the lane's temperature, or `230` | Hotend temperature for a load and an unload, in °C. |
| `tpu_travel_speed` | `100` | How fast the toolhead moves to the load position, in mm/s. |

How far a load feeds is the extruder's `tool_stn`, and how far an unload backs out is its `tool_stn_unload`, both in its
`[AFC_extruder]` section.

## Command

The popups' buttons run the same command with an `ACTION`, so each step also works from the console or a macro.

| Command | What it does |
|---------|--------------|
| `AFC_TPU_ASSIST` | Asks for the extruder, or opens the menu while TPU assist is on. |
| `AFC_TPU_ASSIST EXTRUDER=<extruder> ACTION=ON [EMPTY=1]` | Unloads the toolhead and turns TPU assist on for it. `EMPTY=1` skips the unload. |
| `AFC_TPU_ASSIST ACTION=LOAD` | Shows the steps to load. |
| `AFC_TPU_ASSIST ACTION=FEED` | Heats and feeds the TPU to the nozzle. |
| `AFC_TPU_ASSIST ACTION=LOADED` | Records the TPU as loaded. |
| `AFC_TPU_ASSIST ACTION=UNLOAD` | Shows the steps to unload. |
| `AFC_TPU_ASSIST ACTION=RETRACT` | Heats and backs the TPU out of the extruder. |
| `AFC_TPU_ASSIST ACTION=UNLOADED` | Records the toolhead as empty. |
| `AFC_TPU_ASSIST ACTION=CANCEL` | Ends a load or unload and puts the hotend's temperature back. |
| `AFC_TPU_ASSIST ACTION=OFF` | Turns TPU assist off. |

[Next step: Firmware Updates](firmware.md){ .md-button }
