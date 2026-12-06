# BMCU

A BMCU is a community-built four-lane feeder that stands in for a Bambu AMS 1. BridgeBox runs it like an AMS: it joins
the bus, claims an AMS bay, and its lanes, `T#` and hot-swap work the same way. It works with any BMCU firmware.

## Connecting it

Plug the BMCU into the bus the way it would go on its Bambu printer. It counts as one of the four boxed units a
BridgeBox runs, beside AMS 1 and AMS 2 Pro units, and takes the next free AMS bay. See
[Bays, Lanes and Hot-Swap](bays.md).

## How AFC knows it

A BMCU answers the version query as an AMS 1 on firmware 10.00.00.00 or later, which Bambu's own AMS 1 never runs.
AFC reads that answer when the unit comes online, so there is nothing to set in the config.

## What is different

| | AMS 1 | BMCU |
|---|---|---|
| Spool tags | Reads Bambu tags | No tag reader: set the lane by hand or pick its spool in Spoolman |
| Measuring what is left | On tagged spools | No: Spoolman or the weight you set |
| Drying | No | No |

Since a BMCU can't measure a spool or read its tag, `measure_on_insert` and `auto_scan` start off on one. Setting
either in a section turns it back on.

## Loading and unloading

- **Load.** The BMCU feeds until the toolhead sensor sees the filament, then keeps pressing it into the extruder gears
  until it stops against its own buffer, so the extruder has it before it turns.
- **Unload.** On BMCU firmware that takes its pull back length from the host, AFC sends the unload length before
  each unload, a little short of it, so the filament tip stays in the lane. On firmware that pulls back a fixed step,
  AFC asks again until the whole length is back.
- **Eject** pulls the filament all the way back, so the spool can be taken out.

The BMCU's firmware is updated the BMCU's own way. The [AMS firmware updater](firmware.md#updating-the-ams-units) is
for Bambu's units.

[Next step: Filament Switch](filament-switch.md){ .md-button }
