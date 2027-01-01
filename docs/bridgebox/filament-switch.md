# Filament Switch

Bambu Lab's filament switch, the Filament Track Switch, has two inlets and two outlets. Each inlet takes the units
plumbed into it and each outlet feeds one extruder, so any lane of those units can be loaded into either extruder. On a
BridgeBox chain, AFC sets the switch for every load and moves lanes between the two extruders as a print needs them.

<figure markdown="span">
  ![The filament switch: inlets IN-A and IN-B at one end, outlets OUT-A and OUT-B stacked at the other](../assets/images/bridgebox/filament-switch-2026-12-light.webp){ width="640" loading=lazy }
  ![The filament switch: inlets IN-A and IN-B at one end, outlets OUT-A and OUT-B stacked at the other](../assets/images/bridgebox/filament-switch-2026-12-dark.webp){ width="640" loading=lazy }
</figure>

This simulated walkthrough plugs in two AMS units, each with its own buffer, and sets the switch up from its prompt
(102 seconds, no sound):

<video controls preload="none" playsinline width="1920" height="1080" poster="../../assets/video/bridgebox-filament-switch-2027-01-01.webp" style="display:block;width:100%;height:auto;border-radius:.4rem" aria-label="Simulated walkthrough: installing with the filament switch turned on, plugging in two AMS units and the switch, setting the switch up from its popup in Fluidd, and moving a lane to the other toolhead">
  <source src="../../assets/video/bridgebox-filament-switch-2027-01-01-b.mp4" type="video/mp4">
  <a href="../../assets/video/bridgebox-filament-switch-2027-01-01-b.mp4">Download the filament switch video (MP4)</a>
</video>

## How it is plumbed

- The switch goes on the BridgeBox's bus with the units.
- A chain's units share its buffer, and the buffer feeds one inlet. Every unit of that chain, including one plugged in
  later, enters that inlet.
- Each outlet runs to one extruder's toolhead.
- Units of other kinds, such as a BoxTurtle, can share the switch on either inlet.

The letters are the ones printed on the switch. An inlet's units start on the extruder of the outlet with the same
letter: inlet A loads into outlet A's extruder until a lane is moved.

## Setting it up

There is nothing to write for a switch on a chain's bus.

1. **Install with the switch.** Answer **Yes** to **Filament switch** in the installer, or set `pool_switch: 1` in
   the chain's section. The chain then keeps a place for a switch, so it is used as soon as it answers.
2. **Set it up from the prompt.** When the BridgeBox finds a switch, a prompt offers to set it up. It feeds one lane
   of each unit to the switch to find its inlet, then one lane through each outlet until a toolhead sensor reads it,
   to find the extruder that outlet feeds. Each lane is reeled back afterwards. The toolheads need to be empty.
3. **Calibrate the outlet tubes.** The switch's entry in `AFC_CALIBRATION` measures the tube from each outlet to its
   toolhead. Only the difference between the two is used: it is added to a lane's path while the lane goes through the
   outlet its unit doesn't start on.

What is found is saved with the chain's state. The chain's lanes don't load until the switch is set up.

!!! tip "A toolhead with no sensor"

    An outlet that feeds a toolhead without a sensor of its own, as with `pin_tool_start: buffer`, can't be found by
    feeding. Pick its extruder with the prompt's **Set by hand** button or `AFC_BRIDGEBOX_SWITCH_OUTLET`, or set
    `switch_outlet_a` and `switch_outlet_b` in the chain's section and `RESTART`.

## Which extruder a lane loads into

- A lane loads into the extruder its unit starts on until it is moved.
- `AFC_BRIDGEBOX_SWITCH_ASSIGN LANE=<lane> EXTRUDER=<extruder>` moves a lane to the other extruder. The choice is kept
  over restarts. A lane loaded in a toolhead moves only with `UNLOAD=1`, which unloads it first.
- A lane moved while a print runs is on that extruder for the print. Once the print is over and the lane is out of its
  toolhead, it goes back to the extruder its unit starts on.
- Before every load, AFC points the lane's inlet at its extruder's outlet. An inlet that holds filament is never
  moved, so when two lanes on one inlet go to different extruders, the first is unloaded before the second loads.
- A BoxTurtle lane that loads into a toolhead without a sensor of its own has to show at its inlet. When the inlet
  still reads empty at the end of the feed, the load stops with an error and a running print pauses: the filament is
  stuck on the way, or the unit is plumbed into the other inlet.

## Printing

A print sliced in any slicer runs: each lane loads into the extruder it is on. A print file can also say which
toolhead each filament was sliced for, with one line per tool:

```
AFC_BRIDGEBOX_SWITCH_ASSIGN TOOL=T4 EXTRUDER=extruder1 UNLOAD=1
```

`TOOL` names the lane by the `T#` mapped to it now. A `T#` whose lane can't reach that extruder gets a warning, and
the print goes on from the lane's own extruder. OrcaSlicer's AFC build writes these lines for a lane it slices onto
the other toolhead.

A line can also come partway through a print, to move a lane for the layers after it. With `UNLOAD=1`, a lane loaded
in a toolhead is unloaded first, and the toolhead goes back to where the print had it. When an assign in a print is
refused, for example because the switch is out or a unit's inlet is not known yet, the print pauses and can be resumed
once that is fixed.

On the [BridgeBox display](display.md), a unit on the switch shows a **SWITCH** chip with the extruders its outlets
feed, each bay says which extruder it loads to, and **Load** on a lane that can go either way asks which extruder to
use.

## Plugging it in and taking it out

With `pool_switch: 1`, the switch can be plugged in and taken out while Klipper runs.

- A switch that answers on the bus is used at once. One that was set up before carries on with what was found for it;
  a new one opens the setup prompt.
- When it stops answering, a prompt asks whether it was taken out. The chain's lanes don't load until it answers again
  or you pick **It is out** (or run `AFC_BRIDGEBOX_SWITCH_REMOVE`).
- While it is out, each unit loads straight into the extruder it starts on.

## Other units on the switch

A unit of another kind shares the switch by its name in the chain's section:

- Name it on the inlet it enters, for example `switch_inlet_b: Turtle_1`.
- Or name it on both inlets (`switch_inlet_a: Turtle_1` and `switch_inlet_b: Turtle_1`) to have its inlet found by
  feeding one of its lanes to the switch.
- A unit that only runs whole loads can't be fed to the switch and reeled back. Name it on one inlet.

A chain can also feed both inlets with a buffer on each. Name the units behind the second buffer on the other inlet,
for example `switch_inlet_b: Bambu_AMS_HT_1`, and the chain gives them a buffer of their own.

## Options

These go in the chain's section. Each is used as written and not looked for.

```ini
[AFC_BridgeBox Chain_1]
pool_switch: 1
#switch_inlet_a: Bambu_AMS_1
#switch_inlet_b: Bambu_AMS_HT_1
#switch_outlet_a: extruder
#switch_outlet_b: extruder1
#switch_outlet_a_length: 850
#switch_outlet_b_length: 1010
```

| Option | Description |
|--------|-------------|
| `pool_switch` | `1` keeps a place for a switch, so it is plugged in and taken out with no restart. |
| `filament_switch` | `True` gives the chain its switch without waiting for the prompt. `False` stops the chain from offering or using one. |
| `switch_inlet_a`, `switch_inlet_b` | The units on each inlet, by name. A chain's name stands for all its units. |
| `switch_outlet_a`, `switch_outlet_b` | The `[AFC_extruder]` each outlet feeds. |
| `switch_outlet_a_length`, `switch_outlet_b_length` | The tube from each outlet to its toolhead, in mm. |

??? note "A switch with a section of its own"

    A switch that another kind of unit shares can have its own section instead, naming what is plumbed into each
    inlet and the extruder each outlet feeds:

    ```ini
    [AFC_BridgeBox_switch Switch_1]
    chain: Chain_1
    inlet_a: Chain_1
    inlet_b: Turtle_1
    outlet_a: extruder
    outlet_b: extruder1
    outlet_a_length: 850
    outlet_b_length: 1010
    ```

## Commands

| Command | What it does |
|---------|--------------|
| `AFC_BRIDGEBOX_SWITCH_ASSIGN LANE=<lane> EXTRUDER=<extruder> [UNLOAD=1]` | Puts a lane on one of the extruders the switch feeds. Without `EXTRUDER` the lane goes back to the extruder its unit starts on. `TOOL=<T#>` names the lane by its `T#`. |
| `AFC_BRIDGEBOX_SWITCH_SETUP [OUTLETS=1]` | Finds the inlets and the extruder each outlet feeds by feeding lanes through the switch. `OUTLETS=1` finds the outlets only. |
| `AFC_BRIDGEBOX_SWITCH_IDENTIFY UNIT=<unit>` | Finds the inlet a unit is plumbed into by feeding one of its lanes to the switch. `UNIT=all` runs every unit whose inlet is not known. |
| `AFC_BRIDGEBOX_SWITCH_CALIBRATION [LANE=<lane>]` | Measures the tube from each outlet to its toolhead and saves both lengths. |
| `AFC_BRIDGEBOX_SWITCH_OUTLET OUTLET=<A or B> EXTRUDER=<extruder>` | Sets the extruder an outlet feeds by hand. |
| `AFC_BRIDGEBOX_SWITCH_ROUTE [INLET=<A or B> OUTLET=<A or B>]` | Shows where each inlet exits and whether it holds filament, or points an empty inlet at an outlet. |
| `AFC_BRIDGEBOX_SWITCH_ADD` | Gives the chain the switch on its bus. The setup prompt follows after a restart. |
| `AFC_BRIDGEBOX_SWITCH_FORGET` | Drops the chain's switch and what was found for it. |
| `AFC_BRIDGEBOX_SWITCH_REMOVE` | Says the switch was taken out, on a chain with `pool_switch`. |

Most of these open a prompt to pick from when run without their arguments. On a printer with more than one switch, add
`SWITCH=<name>`; the switch a chain made is named after the chain.

[Next step: TPU Feed Assist](tpu-assist.md){ .md-button }
