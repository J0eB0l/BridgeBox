# Hardware and Wiring

<figure markdown="span">
  ![The BridgeBox in its case, with the power jack and two AMS ports on the front](../assets/images/bridgebox/case-2026-12.webp){ width="420" loading=lazy }
</figure>

## Connecting the AMS

BridgeBox connects at the same place a Bambu printer does: the four-pin socket on the AMS filament buffer. Unplug
the printer's cable from the buffer and plug the BridgeBox cable in its place.

The BridgeBox has two AMS ports. Both are on the same bus, so you can use either one, or put a buffer on each. The
limit on units is for the whole BridgeBox, not for each port.

- **Boxed units (AMS 1, AMS 2 Pro) and AMS HT:** keep the stock buffer and the stock cables between units. Connect
  the units to each other exactly as they would be on a Bambu printer. BridgeBox finds every unit on the bus by itself.
- **BMCU:** it goes on the same bus and has a buffer of its own in every lane. Switch off the BridgeBox's supply before
  you plug it in or take it out. See [BMCU](bmcu.md#connecting-it).
- **Filament switch:** it goes on the bus with the units. See [Filament Switch](filament-switch.md).
- **TPU Feed Assist Module:** it takes its power from one of the two ports, or from a free port of an AMS
  with the adapter that comes with it. See [TPU Feed Assist](tpu-assist.md).
- **AMS Lite:** it has no buffer. BridgeBox goes on the AMS Lite's own cable, in the place of the A1, and nothing else
  can share that bus. See [AMS Lite](ams-lite.md).

!!! note

    The bus between the BridgeBox and the AMS units is RS-485 at 1,228,800 baud, the same as on a Bambu printer. Klipper
    never touches the bus; it only talks to the BridgeBox.

## Power

The AMS units were powered by the Bambu printer. On a BridgeBox they are powered by the BridgeBox, which needs its own
supply.

- Use a **24 V adapter rated 2 to 4 A**. The draw stays under 1 A even with an AMS 2 Pro drying on it, and a 2 A fuse
  on the board limits it no matter which adapter you plug in.
- The barrel connector matches the AMS 2 Pro's own adapter, so a spare one fits.

!!! warning "Drying on BridgeBox power"

    One AMS 2 Pro can dry on the BridgeBox's supply. A second unit heating off the same wire would pull the supply down
    and reset every unit on the bus, so AFC will not start it while the first one is drying on bridge power. Plug an
    adapter into either unit, even mid-cycle, and the block lifts. An AMS HT always needs its own mains cord to heat.

## Connecting to Klipper

BridgeBox talks to Klipper over **USB** or **WiFi**.

=== "USB"

    Plug the BridgeBox into the Klipper host with a USB cable. With `serial_port: auto`, AFC finds it by itself; there
    is no serial port to look up.

=== "WiFi"

    BridgeBox joins your network from its own setup hotspot. You can start on USB and let it move to WiFi by itself,
    or run it on WiFi alone. See [USB and WiFi](connection.md).

BridgeBox is **not** a Klipper `[mcu]`. Never add it to an `[mcu]` section or flash Klipper onto it.

## The light on the BridgeBox

| Light | What it means |
| --- | --- |
| Green | A unit is connected and no filament is loaded to a toolhead. |
| Blue | Filament is loaded to a toolhead. The light blinks while a unit loads or unloads. |
| Red | No unit has answered since the BridgeBox started. Check the unit's power and its cable. |
| Red, blinking | The connected units have all stopped answering. |
| Purple, blinking | The BridgeBox is not on a WiFi network and no printer uses it over USB. Its [setup hotspot](connection.md#wifi) is on. |
| Yellow, blinking | A firmware update is being written. Leave the power on. |

The green and the blue are yours to choose, with `led_bridge_ready` and `led_bridge_tool_loaded` in the
[chain options](configuration.md#chain-options). `TURN_OFF_AFC_LED` turns these two off together with AFC's other LEDs,
and `TURN_ON_AFC_LED` turns them back on.

## Clearing its WiFi

To move the BridgeBox to another printer or network, run
`AFC_BRIDGEBOX_RESET_WIFI` on the printer that set it up. It wipes the BridgeBox's WiFi network and link key and
restarts it with its setup hotspot. If that printer is gone, plug the BridgeBox into the new printer over USB, which
gives it the new printer's key. See [Moving to another printer](connection.md#moving-to-another-printer-or-network).

## The enclosure

BridgeBox comes in a 3D-printed case. The STL files are included, so you can print a replacement or a case in your own
colors.

<figure markdown="span">
  ![A BridgeBox board](../assets/images/bridgebox/board-2026-12.webp){ width="420" loading=lazy }
</figure>

## Toolhead sensor

Each AMS feeds a load until the extruder's toolhead sensor (`pin_tool_start` in its `[AFC_extruder]`) sees filament,
then hands over to the extruder. The extruder a BridgeBox feeds needs either a toolhead sensor or
`pin_tool_start: buffer` with the BridgeBox buffer standing in for one. See
[Configuration](configuration.md#extruder).

[Next step: Installation](installation.md){ .md-button }
